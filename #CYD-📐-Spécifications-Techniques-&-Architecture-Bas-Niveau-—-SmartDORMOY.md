# 📐 Spécifications Techniques & Architecture Bas Niveau — SmartDORMOY

## 1. Analyse RF et Choix de Topologie (Pourquoi un Relais ?)

### Problématique Physique
Dans un environnement résidentiel réel, les liaisons radio à **2,4 GHz** subissent de fortes atténuations :
* **Vitrages à faible émissivité (Low-E / Argon) :** La couche métallique microscopique réfléchit les ondes électromagnétiques (effet cage de Faraday partiel).
* **Antennes PCB intégrées :** L'écran central **CYD (ESP32-2432S028)** possède une antenne piste gravée directement derrière la dalle LCD métallique, dégradant son bilan de liaison en réception.
* **Sondes sur batterie :** Les **ESP32-C3 SuperMini** dorment 99,9 % du temps (`Deep Sleep`). Un réveil asynchrone du CYD a peu de chances de coïncider avec la fenêtre d'émission de 50 ms d'une sonde sur pile.

### Solution Retenue : Architecture *Store-and-Forward* (Relais Cuisine)
Le nœud **C3_Cuisine** (alimenté en 220V et placé derrière une fenêtre en vue directe du local piscine) agit comme **tampon mémoire et répéteur** :
1. **Écoute permanente (`OnDataRecv`)** sur le Canal 1.
2. **Mise en cache (Boîte aux lettres)** des dernières trames valides reçues de la Station Piscine (`16 octets`), de la Mezzanine (`12 octets`) et de la Chambre Enfant (`20 octets`).
3. **Rediffusion cyclique toutes les 3 000 ms** en Broadcast (`FF:FF:FF:FF:FF:FF`) à une puissance optimisée (`WIFI_POWER_8_5dBm`, évitant l'effondrement du régulateur 3.3V des cartes SuperMini).

---

## 2. Spécification des Trames Binaires (Protocole Applicatif)

Toutes les structures sont compilées avec la directive `__attribute__((packed))` afin d'interdire tout *padding* mémoire (alignement d'octets) par le compilateur GCC entre architectures Xtensa (ESP32/S3) et RISC-V (ESP32-C3).

### A. Trame Station Piscine (16 octets — Sans signature, filtrée par MAC/Taille)

| Offset | Type | Champ | Unité | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `float` (4o) | `BMP280_TempAir` | °C | Température air local technique |
| `0x04` | `float` (4o) | `BMP280_Pression` | hPa | Pression atmosphérique absolue |
| `0x08` | `float` (4o) | `DS18_TempEau` | °C | Température eau du bassin |
| `0x0C` | `float` (4o) | `DS18_TempPompe` | °C | Température carter moteur filtration |

### B. Trame Sonde Cuisine (8 octets — Signée `"CUIS"`)

| Offset | Type | Champ | Valeur / Unité | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `uint32_t` (4o) | `signature` | `0x43554953` | Code magique ASCII `"CUIS"` |
| `0x04` | `float` (4o) | `temperature` | °C | Température DS18B20 (GPIO 2) |

### C. Trame Mezzanine Relayée (12 octets — Signée `"MEZZ"`)

| Offset | Type | Champ | Valeur / Unité | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `uint32_t` (4o) | `signature` | `0x4D455A5A` | Code magique ASCII `"MEZZ"` |
| `0x04` | `float` (4o) | `temperature` | °C | Température BMP280 |
| `0x08` | `float` (4o) | `p_atmo` | hPa | Pression atmosphérique BMP280 |

### D. Trame Chambre Enfant / Loule (20 octets — Signée `"LOUL"`)

| Offset | Type | Champ | Valeur / Unité | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | `uint32_t` (4o) | `signature` | `0x4C4F554C` | Code magique ASCII `"LOUL"` |
| `0x04` | `float` (4o) | `temperature` | °C | Température BME280 |
| `0x08` | `float` (4o) | `p_atmo` | hPa | Pression atmosphérique BME280 |
| `0x0C` | `float` (4o) | `humidite` | %HR | Humidité relative |
| `0x10` | `float` (4o) | `tension_bat` | Volts | Tension cellule LiPo |

---

## 3. Gestion de la Mémoire et Persistance (CYD)

Le récepteur CYD bascule en **Deep Sleep** après **20 secondes** d'inactivité tactile (`GPIO 21 = LOW` + commande `0x10 SLPIN` sur le contrôleur ILI9341). La RAM classique (`DRAM`) étant effacée lors de la veille profonde, trois niveaux de persistance sont mis en œuvre :

1. **SRAM du Domaine RTC (`RTC_DATA_ATTR`) :** Conserve les variables rapides tant que la batterie est connectée (ex: `HELTEC_DS18_TempEau_Piscine`, `loule_donnee_valide_recue`).
2. **Mémoire Flash Non-Volatile (`Preferences` / Namespace `"maison"`) :** Sauvegarde sur disque Flash dès qu'une variation thermique $\ge 0,2\text{ °C}$ est détectée (protection contre l'usure des cycles d'écriture Flash). Permet de survivre à une coupure totale d'alimentation (`RST`).
3. **Réveil Silencieux Périodique (`ESP_SLEEP_WAKEUP_TIMER`) :** Toutes les **30 minutes**, le CYD se réveille écran éteint, écoute le bus ESP-NOW pendant **15 secondes** pour capter les trames du relais Cuisine, met à jour la NVS, puis se rendort. À **03h00**, il établit une brève connexion Wi-Fi Station pour resynchroniser son horloge interne via **SNTP** avant de rebasculer sur le Canal 1 ESP-NOW.

---

## 4. Contraintes Bas Niveau & Pièges Évités (Retour d'Expérience)

* **Verrouillage du Canal Wi-Fi :** L'appel à `esp_wifi_set_channel(1, WIFI_SECOND_CHAN_NONE)` doit impérativement être exécuté **après** `esp_now_init()`. Dans le cas contraire, l'initialisation de la pile ESP-NOW réinitialise le canal sur la dernière valeur enregistrée en NVS par le client Wi-Fi Station.
* **Compatibilité Modulation PHY :** L'activation du mode propriétaire `WIFI_PROTOCOL_LR` (*Long Range*) sur un émetteur Broadcast ESP32-C3 empêche le décodage des paquets par un récepteur ESP32 standard. L'utilisation de la couche standard `WIFI_PROTOCOL_11B | WIFI_PROTOCOL_11G | WIFI_PROTOCOL_11N` garantit une interopérabilité totale.
* **Isolation des Interruptions Radio (`OnDataRecv`) :** Le callback `OnDataRecv` s'exécute dans le contexte de la tâche Wi-Fi haute priorité. Aucune opération bloquante (`delay()`, `Serial.print()`, dessin SPI sur écran TFT) n'y est tolérée ; la fonction se limite à copier les octets (`memcpy`) et à lever un drapeau `volatile bool`.
