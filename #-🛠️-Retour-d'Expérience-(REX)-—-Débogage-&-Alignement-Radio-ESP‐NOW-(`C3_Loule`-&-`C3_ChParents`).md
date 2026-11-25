

**Projet :** SmartDORMOY — Écosystème Domotique ESP-NOW & CYD (`ESP32-2432S028`)  
**Environnement :** Chromebook (ChromeOS / Conteneur Linux Penguin-Crostini) + `esptool-js` (WebSerial)  
**Date :** 25 Novembre 2026  

---

## 1. Symptômes initiaux observés sur le CYD

* **Affichage d'un âge figé (`3h` puis `MEM`) sur `screen_maison`** : Les blocs *Ch. Enfant* (`C3_Loule`) et *Ch. Parents* (`C3_ChParents`) affichaient des valeurs cohérentes (issues de la mémoire Flash NVS restaurée au démarrage), mais aucun rafraîchissement radio réel n'avait lieu.
* **Faux positif sur `Scan_M@c`** : Les adresses MAC des sondes apparaissaient en **vert**, car la condition d'affichage vérifiait le drapeau `donnee_valide_recue` (initialisé à `true` dès la lecture de la NVS au démarrage) et non la fraîcheur temporelle de la réception radio.
* **Compteurs bloqués à `Tr: 0` sur `SCREEN_SNIFF`** : Alors que les trames de `C3_Garage`, `C3_Salon`, `C3_Mezzanine` et du relais `C3_Cuisine` défilaient normalement toutes les 3 secondes, `C3_Loule` et `C3_ChParents` restaient à `0` trame reçue.

---

## 2. Analyse des causes racines (Root Cause Analysis)

### A. Omission de l'initialisation ESP-NOW (`esp_now_init` / `esp_now_add_peer`)
* **Le piège :** Lors de l'harmonisation du bloc d'initialisation Wi-Fi sur `C3_Loule`, l'appel à `esp_now_send()` était exécuté directement après la configuration du canal Wi-Fi, **sans avoir appelé `esp_now_init()` ni enregistré le pair broadcast via `esp_now_add_peer()`**.
* **L'effet trompeur :** La fonction `esp_now_send()` échouait silencieusement (code retour ignoré), tandis que la séquence de diagnostic LED bleue continuait normalement (`1 flash long de 1,0 s` car la lecture I2C du capteur `BME280` réussissait). Le comportement visuel laissait croire à une émission réussie alors qu'aucune trame radio ne quittait l'antenne.

### B. Désalignement de la couche physique Wi-Fi (`11B/11G/11N` vs `WIFI_PHY_RATE_1M_L`)
* **Le piège :** Le relais `C3_Cuisine` et le terminal `CYD` forcent explicitement le protocole standard `esp_wifi_set_protocol(WIFI_IF_STA, WIFI_PROTOCOL_11B | WIFI_PROTOCOL_11G | WIFI_PROTOCOL_11N)`. À l'inverse, les anciennes versions de `C3_Loule` et `C3_ChParents` appelaient `esp_wifi_start()` avant `esp_wifi_set_channel()` et utilisaient `esp_wifi_config_80211_tx_rate(..., WIFI_PHY_RATE_1M_L)` sans définir le protocole 802.11.
* **Conséquence :** Le relais `C3_Cuisine` ne captait jamais les salves broadcast de ces deux nœuds et ne les inscrivait pas dans son cache de rediffusion cyclique (3 secondes).

### C. Flashage WebSerial (`esptool-js`) et adressage mémoire (`0x0` vs `0x10000`)
* **Le piège :** Sous ChromeOS (Crostini), l'accès direct au port USB depuis `pio run -t upload` n'est pas routé nativement pour toutes les cartes ESP32-C3, imposant le passage par l'interface WebSerial `esptool-js` dans Chrome.
* **Erreur d'adresse :** Flasher le fichier brut `.pio/build/*/firmware.bin` à l'adresse `0x0` écrase le `bootloader.bin` (`0x0`) et la table des partitions (`0x8000`), empêchant le microcontrôleur de démarrer.
* **Solution déterministe :** Générer systématiquement un binaire fusionné (`merge_bin`) intégrant le bootloader, les partitions et le firmware pour un flashage unique à `0x0` :
  ```bash
  python3 -m esptool --chip esp32c3 merge_bin -o ~/firmware_C3_Loule_HHMM.bin \
    --flash_mode dio --flash_size 4MB \
    0x0 "\$BUILD_DIR/bootloader.bin" \
    0x8000 "\$BUILD_DIR/partitions.bin" \
    0x10000 "\$BUILD_DIR/firmware.bin"
  ```

### D. Séparation des architectures : Nœuds Batterie vs Nœuds Secteur
* **Nœuds sur batterie (`C3_Loule`, `C3_Mezzanine`) :** Cycle `Deep Sleep` de 3600 s (`1 heure`), double salve broadcast espacée de 25 ms, puissance TX à `WIFI_POWER_8_5dBm` (largement suffisante et sûre sur batterie LiPo 2000 mAh, où la consommation de veille du LDO domine largement le bilan énergétique).
* **Nœuds sur secteur 220V (`C3_Salon`, `C3_ChParents`) :** Fonctionnement continu sans `Deep Sleep` avec émission cyclique toutes les 10 secondes dans `loop()`, garantissant une disponibilité permanente pour le relais `C3_Cuisine` et le `CYD`.

---

## 3. Règles d'or & Bonnes pratiques retenues pour le cluster SmartDORMOY

1. **Vérifier les codes de retour ESP-NOW :** Toujours contrôler `esp_now_init() == ESP_OK` et le retour de `esp_now_send()` avant d'activer la LED de succès.
2. **Séquence radio standardisée sur tous les nœuds ESP32-C3 :**
   ```cpp
   WiFi.persistent(false);
   WiFi.mode(WIFI_STA);
   WiFi.disconnect(false);
   delay(50);
   esp_wifi_set_protocol(WIFI_IF_STA, WIFI_PROTOCOL_11B | WIFI_PROTOCOL_11G | WIFI_PROTOCOL_11N);
   WiFi.setTxPower(WIFI_POWER_8_5dBm);
   esp_wifi_set_promiscuous(true);
   esp_wifi_set_channel(CANAL_RADIO, WIFI_SECOND_CHAN_NONE);
   esp_wifi_set_promiscuous(false);

   if (esp_now_init() != ESP_OK) { signalerEtatLED(5, 100); allerDormir(); }
   esp_now_peer_info_t peerInfo = {};
   memcpy(peerInfo.peer_addr, broadcastAddress, 6);
   peerInfo.channel = CANAL_RADIO;
   peerInfo.encrypt = false;
   esp_now_add_peer(&peerInfo);
   ```
3. **Diagnostic fiable sur l'IHM CYD :** Ne jamais se fier uniquement au drapeau NVS (`donnee_valide_recue`) pour colorer un nœud en vert sur `Scan_M@c` ; toujours croiser avec le compteur de trames reçues depuis le réveil (`Tr > 0`) ou le timestamp réel (`millis()` / `time()`).
4. **Protocole de flashage ChromeOS :** Toujours utiliser `esptool merge_bin` avant d'ouvrir `esptool-js` afin de garantir un flashage atomique à l'adresse `0x0`.
