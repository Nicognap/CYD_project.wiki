# 🏠 SmartDORMOY — Réseau Domotique & Télémétrie Multi-Nœuds ESP-NOW

![Architecture](https://shields.io)
![Protocole](https://shields.io)
![Framework](https://shields.io)
![Licence](https://shields.io)

**SmartDORMOY** est une architecture complète d'objets connectés (IoT) résidentiels fonctionnant **sans dépendance au cloud ni au routeur Wi-Fi domestique** pour la collecte des capteurs. Le système repose sur un réseau maillé/étoile hybride utilisant le protocole **ESP-NOW** (couche liaison de données IEEE 802.11) avec des nœuds passerelles/secteur et des sondes autonomes sur batterie en veille profonde (*Deep Sleep*).

---

## 🎯 Objectifs Pédagogiques (Niveau Master IoT / Systèmes Embarqués)

Ce projet illustre des problématiques concrètes d'ingénierie embarquée :
1. **Conception de trames binaires alignées (`__attribute__((packed))`)** avec signatures magiques sur 32 bits (`uint32_t`).
2. **Contourner l'atténuation RF des parois et vitrages isolants** par l'implémentation d'un nœud **Relais / Passerelle de fenêtre** (*Store-and-Forward*).
3. **Gestion énergétique avancée (Ultra-Low Power)** : cycle *Deep Sleep* horaire sur les nœuds batteries (`< 15 µA`) et réveil hybride (*Timer + Interruption matérielle tactile EXT0*) sur l'IHM centrale.
4. **Persistance des données multi-niveaux** : utilisation combinée de la SRAM du domaine RTC (`RTC_DATA_ATTR`) et de la mémoire Flash non-volatile (`Preferences` / NVS).
5. **Multiplexage I²C & Analyse Vibratoire** : détection d'état de machines électroménagères via double accéléromètre MPU6050 (`0x68` / `0x69`) avec machine à états et double hystérésis anti-faux positifs.

---

## 🏗 Topologie Matérielle du Réseau

Le réseau repose sur **8 nœuds ESP32** communiquant sur le Canal Wi-Fi 1 (2412 MHz), comprenant le CYD, la Passerelle Cuisine, la Station Piscine, le Nœud Buanderie/Garage, ainsi que les sondes Ch. Enfant, Mezzanine, Ch. Parents et Salon.

| Nœud | Microcontrôleur | Capteurs / Périphériques | Alimentation | Rôle dans le réseau | Adresse MAC |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CYD (IHM Centrale)** | ESP32-2432S028 (TFT 2.8" + Tactile XPT2046) | Écran LCD ILI9341 | Batterie + Deep Sleep (20s) | Récepteur central, stockage NVS, synchro NTP quotidienne (03h00), affichage 8 écrans | `F4:2D:C9:6A:58:54` |
| **Passerelle Cuisine** | ESP32-C3 SuperMini | DS18B20 (GPIO 2) + LED (GPIO 8) | Secteur 220V (Actif 24/7) | Sonde Cuisine + **Relais permanent** (Piscine, Loule, Mezzanine, Parents, Salon, Garage) vers le CYD | `44:BD:8D:4E:2C:9C` |
| **Local Piscine** | ESP32-C3 SuperMini | BMP280 (Air/Press.) + 2x DS18B20 (Eau/Pompe) | Secteur (Local piscine, 20m ext.) | Émetteur autonome haute puissance `8.5 dBm` (`"PISC"` / 20o)vers la passerelle Cuisine | `E8:3D:C1:8C:66:74` |
| **Nœud Buanderie / Garage** | ESP32-C3 SuperMini | 2x MPU6050 (`0x68` MAL, `0x69` SL) + Fin de course (GPIO 3) | Secteur 5V (Actif 24/7) | Télémétrie cycles lave-linge / sèche-linge et verrouillage porte (`"BUAN"` / 11o) vers la passerelle Cuisine | `E8:3D:C1:8B:D9:9C` |
| **Sonde Ch. Enfant** | ESP32-C3 SuperMini | BME280 (Temp, Hum, Press) + Pont diviseur VBat | Batterie LiPo (Deep Sleep 1h) | Émetteur autonome basse consommation (`"LOUL"` / 20o) | `44:BD:8D:4E:11:C0` |
| **Sonde Mezzanine** | ESP32-C3 SuperMini | BMP280 (Temp, Press) + Pont diviseur VBat | Batterie LiPo (Deep Sleep 1h) | Émetteur autonome basse consommation (`"MEZZ"` / 16o) | `44:BD:8D:4D:FC:50` |
| **Sonde Ch. Parents** | ESP32-C3 SuperMini | BME280 (Temp, Hum, Press) + Pont diviseur VBat | Secteur 5V (Temporaire) / LiPo 2000 mAh | Émetteur autonome haute puissance `19.5 dBm` (`"PARE"` / 20o) | `E8:3D:C1:8B:DA:E0` |
| **Sonde Salon** | ESP32-C3 SuperMini | BMP280 (Temp, Press) + Pont diviseur VBat | Secteur 5V (Temporaire) / LiPo 2000 mAh | Émetteur autonome haute puissance `19.5 dBm` (`"SALO"` / 20o) | `E8:3D:C1:8B:D9:F8` |

---

## 🛠️ Guide de Réalisation & Déploiement

### 1. Prérequis Logiciels
* **VS Code** avec l'extension **PlatformIO IDE** (ou CLI `pio`).
* Outil de flashage WebSerial (ex: *Spacehuhn ESPTool* ou `esptool.py`) pour les cartes ESP32-C3 en USB natif (CDC).

### 2. Structure du Dépôt
```text
SmartDORMOY/
├── CYD_Recepteur_IHM/      # Code complet de l'écran tactile (main.cpp, screens.cpp, config.h)
├── C3_Cuisine_Relais/      # Firmware de la sonde Cuisine et du relais central
├── C3_Garage/              # Firmware Buanderie & Garage (2x MPU6050 I2C + Fin de course)
├── C3_Loule_Emetteur/      # Firmware autonome BME280 + mesure batterie
├── C3_Mezzanine_Emetteur/  # Firmware autonome BMP280
├── C3_Parents/             # Firmware autonome Chambre Parents (19.5 dBm)
├── C3_Salon/               # Firmware autonome Salon (19.5 dBm)
├── Heltec_Piscine/         # Firmware de la station extérieure (local technique)
└── docs/                   # Documentation technique détaillée
```

### 3. Câblage Matériel

#### A. Nœud Passerelle Cuisine (`ESP32-C3 SuperMini`)
* **DS18B20 Data** $\rightarrow$ `GPIO 2` (avec résistance de tirage *Pull-Up* de $4.7\text{ k}\Omega$ vers `3.3V`).
* **DS18B20 VCC / GND** $\rightarrow$ `3.3V` / `GND`.
* **LED de diagnostic** $\rightarrow$ Intégrée sur `GPIO 8` (logique inversée : `LOW` = allumée).

#### B. Sonde Autonome Chambre Enfant (`ESP32-C3 SuperMini`)
* **Bus I2C (BME280)** $\rightarrow$ `SDA = GPIO 8` (ou broche dédiée selon PCB), `SCL = GPIO 9`.
* **Mesure Batterie (ADC)** $\rightarrow$ Pont diviseur $100\text{ k}\Omega / 100\text{ k}\Omega$ sur entrée analogique.

#### C. Écran Central CYD (`ESP32-2432S028`)
* **Rétroéclairage TFT** $\rightarrow$ `GPIO 21`.
* **Interruption Tactile (Réveil Deep Sleep)** $\rightarrow$ `GPIO 36` (`XPT2046_IRQ`, actif à l'état bas `0`).

#### D. Nœud Buanderie / Garage (`ESP32-C3 SuperMini`)
* **Bus I2C partagé ($50\text{ kHz}$)** $\rightarrow$ `SDA = GPIO 8` *(ne pas piloter la LED interne)*, `SCL = GPIO 9`, `VCC = 3.3V`, `GND = GND`.
  * **MPU6050 #1 — Lave-linge (MAL)** : Adresse **`0x68`** (`AD0` reliée à `GND`).
  * **MPU6050 #2 — Sèche-linge (SL)** : Adresse **`0x69`** (`AD0` reliée à `+3.3V`).
* **Fin de course porte de garage** $\rightarrow$ `SIGNAL` sur `GPIO 3` (actif à l'état bas `LOW` = porte verrouillée), `VCC = 3.3V`.
* **Seuils & Machine à états (`C3_Garage`)** :
  * Démarrage (`STATE_RUNNING = 1`) : vibration lissée $> 450$ pendant $30\text{ s}$.
  * Fin de cycle (`STATE_FINISHED = 2`) : vibration lissée $< 250$ pendant $5\text{ min}$ (anti-trempage), retour `STATE_IDLE = 0` après $15\text{ min}$.

### 4. Procédure de Compilation et Flashage (ESP32-C3)
Pour générer un binaire fusionné complet horodaté flashable à l'adresse `0x0` :
```bash
pio run
pio pkg exec -p tool-esptoolpy -- esptool.py --chip esp32c3 merge_bin -o firmware_complet.bin \
  --flash_mode dio --flash_freq 80m --flash_size 4MB \
  0x0 .pio/build/lolin_c3_mini/bootloader.bin \
  0x8000 .pio/build/lolin_c3_mini/partitions.bin \
  0x10000 .pio/build/lolin_c3_mini/firmware.bin
```

### 5. Étalonnage Thermique (`config.h`)
Chaque capteur présentant une dérive thermique propre (notamment due à l'auto-échauffement du régulateur LDO 3.3V sur les cartes C3 SuperMini), l'étalonnage est centralisé côté récepteur dans `config.h` après comparaison sur un point de référence unique :
```cpp
#define OFFSET_TEMP_HELTEC      -1.2f
#define OFFSET_TEMP_CUISINE     -0.5f
#define OFFSET_TEMP_MEZZANINE   -5.8f
#define OFFSET_TEMP_CHENFANT    -0.5f
```
