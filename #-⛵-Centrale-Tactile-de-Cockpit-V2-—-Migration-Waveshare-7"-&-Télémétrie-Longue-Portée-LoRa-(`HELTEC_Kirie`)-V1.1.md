

> **Statut :** En cours d'intégration (Suite de `Centrale Tactile de Cockpit _ (WIP)`)  
> **Environnement :** Linux Crostini (ChromeOS) • 100 % Terminal CLI • PlatformIO Core (`espressif32`)

---

## 1. Genèse de l'Évolution Matérielle

La première itération basée sur le module **ESP32-2432S028 (CYD 2,8")** a validé l'ergonomie du menu à 4 quadrants (`AIS`, `DÉTECTION`, `MOTEUR`, `ACCOSTAGE`) et l'identité visuelle (*Boot-Screen AXOLOTL*). Toutefois, l'usage en conditions réelles de navigation a mis en évidence deux limites majeures :
1. **Lisibilité en cockpit :** Une diagonale de 2,8" (320×240 px) et une dalle résistive limitent le confort de lecture en plein soleil et la précision tactile en mer formée.
2. **Continuité de surveillance à terre :** Le voilier (*Kirie*) mouillé ou amarré à plus de **2 km** du domicile nécessite une liaison radio longue portée autonome, capable de remonter l'état du bord (batteries, voie d'eau, température) vers l'écosystème domotique **SmartDORMOY** sans dépendre d'un abonnement cellulaire.

### Architecture Cible (Double Couche)
* **À bord (IHM Principale) :** Passage sur une dalle capacitive haute résolution **Waveshare ESP32-S3 Touch LCD 7"** (800×480 px, pilotée sous **LVGL**).
* **Liaison Terre ↔ Mer (Passerelle LoRa 868 MHz) :** Déploiement d'un nœud **Heltec WiFi LoRa 32 V3 (`HELTEC_Kirie`)** à bord, dialoguant en LoRa longue portée (`SF11` / `+22 dBm`) avec le nœud relais existant du local piscine (**`Heltec_piscine`**), lui-même chargé de convertir et rediffuser les trames en **ESP-NOW** vers les terminaux domestiques.

---

## 2. Spécifications Matérielles

### A. Unité d'Affichage Principale : Waveshare ESP32-S3-Touch-LCD-7
* **Microcontrôleur :** Espressif ESP32-S3 (Dual-Core Xtensa LX7 @ 240 MHz, 8 Mo PSRAM Octal / 16 Mo Flash).
* **Écran & Tactile :** Dalle IPS 7,0 pouces — Résolution **800×480 pixels** (interface RGB parallèle 16-bit) + dalle tactile capacitive multipoint **GT911** (I2C).
* **Avantages Cockpit :** Contraste élevé, angles de vision larges, affichage simultané des 4 quadrants sans sous-menus profonds et fluidité graphique via accélération DMA / LVGL.

### B. Module de Télémétrie & Balise : Heltec WiFi LoRa 32 V3 (`HELTEC_Kirie`)
* **Microcontrôleur :** ESP32-S3FN8 (Dual-Core @ 240 MHz) avec écran OLED 0,96" SSD1306 (diagnostic local).
* **Émetteur-Récepteur Radio :** Semtech **SX1262** (SPI : `NSS=8`, `DIO1=14`, `RST=12`, `BUSY=13`) accordé sur la bande libre européenne **868 MHz**.
* **Alimentation & Autonomie :** Batterie LiPo tampon **3000 mAh** (connecteur JST 1,25 mm) rechargée via convertisseur DC-DC 12V → 5V sur le parc de servitude du bord.

---

## 3. Architecture Réseau Hybride (LoRa 868 MHz ↔ ESP-NOW 2,4 GHz)

Le système repose sur une topologie en relais « boîte aux lettres » permettant d'interconnecter le voilier (à +2 km) avec le réseau domestique existant sans modifier les récepteurs finaux :

```text
[ VOILIER KIRIE (+2 km) ]                  [ DOMICILE : LOCAL PISCINE ]              [ MAISON : ÉCRAN CYD ]
┌─────────────────────────┐                ┌────────────────────────────┐            ┌──────────────────────┐
│     HELTEC_Kirie        │   LoRa 868MHz  │      Heltec_piscine        │  ESP-NOW   │   Terminal Domotique │
│  (ESP32-S3 + SX1262)    │ ─────────────► │  (Passerelle LoRa/Wi-Fi)   │ ─────────► │   (Affichage Temps   │
│  • Tension Parc 12V     │  SF11 / +22dBm │  • Reçoit trame "KIRI"     │  Broadcast │    Réel + Alertes)   │
│  • Température / Hygro  │  Trame 20 oct. │  • Mesure RSSI + Relais    │  2.4 GHz   │                      │
│  • Alarme Eau de Cale   │                │  • Gère aussi Loule/Mezz.  │            │                      │
└─────────────────────────┘                └────────────────────────────┘            └──────────────────────┘
```

### Paramètres Radio LoRa (Optimisés Portée > 2 km)
* **Fréquence porteuse :** `868.0 MHz`
* **Bande passante (BW) :** `125.0 kHz`
* **Facteur d'étalement (SF) :** `11` (compromis optimal entre sensibilité de réception et temps d'occupation du canal)
* **Coding Rate (CR) :** `4/5`
* **SyncWord privé :** `0x12` (isolation vis-à-vis des réseaux publics LoRaWAN / Meshtastic)
* **Puissance d'émission :** `+22 dBm` (nécessite impérativement une antenne 868 MHz accordée vissée avant mise sous tension)

---

## 4. Protocole Binaire de Télémétrie (`struct_relais_kirie`)

Conformément aux standards de l'écosystème **SmartDORMOY** (`"LOUL"` et `"MEZZ"`), les données du voilier sont encapsulées dans une structure C++ compacte et alignée (`packed`) de **20 octets**, identifiée par la signature magique **`0x4B495249`** (`"KIRI"` en ASCII).

```cpp
// Signature magique : 0x4B495249 ("KIRI") — Taille totale : 20 octets
typedef struct __attribute__((packed)) {
    uint32_t signature;       // 4 octets : Identifiant unique de trame (0x4B495249)
    float    tension_bat_12v; // 4 octets : Tension batterie servitude / moteur (V)
    float    temperature;     // 4 octets : Température ambiante cabine / cale (°C)
    float    humidite;        // 4 octets : Taux d'humidité relative (%)
    uint8_t  alarme_cale;     // 1 octet  : État flotteur de cale (0 = Sec, 1 = Eau détectée)
    uint8_t  rssi_lora;       // 1 octet  : Atténuation signal mesurée par la passerelle (|dBm|)
    uint16_t compteur_trame;  // 2 octets : Séquenceur d'intégrité (0 à 65535)
} struct_relais_kirie;
```

---

## 5. Refonte de l'Interface Tactile sur Waveshare 7" (800×480 px)

La résolution de **800×480 pixels** permet d'abandonner le découpage étroit du 2,8" au profit d'un **tableau de bord marin haute visibilité** structuré autour d'un bandeau télémétrique permanent et de 4 tuiles interactives :

* **Bandeau Supérieur (800×60 px) :** Horloge GPS/RTC, tension batterie bord (`HELTEC_Kirie`), état de la liaison LoRa (`RSSI`) et alerte visuelle de cale.
* **Quadrant 1 — `[ 📡 RADAR AIS ]` :** Affichage vectoriel élargi du trafic maritime environnant avec calcul dynamique du **CPA** (*Closest Point of Approach*) et **TCPA**, accompagné d'alertes sonores et visuelles.
* **Quadrant 2 — `[ 🥷 SÉCURITÉ & MOUILLAGE ]` :** Supervision anti-intrusion multi-capteurs (ruban de pression, radar mmWave, PaxCounter) et alarme de dérapage d'ancre (géorepérage GPS).
* **Quadrant 3 — `[ ⚙️ PROPULSION & ÉNERGIE ]` :** Monitoring multi-sondes DS18B20 (culasse bloc moteur, échappement humide, compartiment batteries) et bilan énergétique.
* **Quadrant 4 — `[ ⚓ AIDE À L'ACCOSTAGE ]` :** Télémétrie de distance quai/catway en temps réel et contrôle de tension des amarres.

---

## 6. Déploiement & Protocole CLI (PlatformIO)

Conformément à la méthodologie **100 % Terminal (Linux Crostini)** du projet, chaque nœud dispose de son environnement déterministe sans IDE graphique :

* **Projet Émetteur Voilier :** `~/heltec_kirie24`
* **Dépendances clés (`platformio.ini`) :**
  * `jgromes/RadioLib` (pilotage bas niveau SPI du transceiver SX1262)
  * `thingpulse/ESP8266 and ESP32 OLED driver for SSD1306 displays` (monitoring local sur écran 0,96")
* **Commandes d'exécution chirurgicales :**
  ```bash
  # Compilation et flashage déterministe du nœud voilier
  cd ~/heltec_kirie24 && pio run -t upload
  ```

---

## 7. Feuille de Route (Prochaines Étapes)

- [x] Validation matérielle du binôme `Heltec V3` (ESP32-S3 + SX1262 @ 868 MHz) et création de l'environnement `~/heltec_kirie24`.
- [ ] **Intégration Passerelle (`Heltec_piscine`) :** Ajout de l'interruption matérielle `DIO1` (GPIO 14) dans `main_LoRa.cpp` pour l'écoute permanente et le relais ESP-NOW de la trame `"KIRI"`.
- [ ] **Instrumentation du Bord (`HELTEC_Kirie`) :** Câblage du pont diviseur de tension (surveillance parc 12V), du capteur flotteur de cale et des sondes thermiques.
- [ ] **Portage Graphique LVGL (Waveshare 7") :** Migration de la matrice tactile 4 quadrants vers la dalle capacitive 800×480 px et intégration du bus NMEA / capteurs de cockpit.
