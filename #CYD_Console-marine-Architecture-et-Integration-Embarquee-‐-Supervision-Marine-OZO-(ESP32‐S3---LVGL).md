
Objectif : Remplacer l'application mobile proprietaire (OZO BATTERIES / Fardriver) par une interface homme-machine (IHM) autonome et marinisee sur ESP32-S3.

---

## 1. Specifications Materielles et Contraintes Systemes

* Carte cible : Waveshare ESP32-S3-Touch-LCD-7B
* Microcontroleur : ESP32-S3R8 (Dual-Core 32-bit LX7 @ 240 MHz, 16 Mo Flash, 8 Mo PSRAM Octal).
* Ecran et Tactile : Dalle IPS 7 pouces (1024 x 600 px), bus parallele RGB565 16-bit (pilote ST7262) et tactile capacitif I2C (GT911).
* Alimentation : Convertisseur DC-DC isole (12V/48V bord vers 5V / 3A) indispensable pour l'immunite electromagnetique (CEM) face au controleur moteur.

---

## 2. Export depuis PicoPixel et Post-Traitement UI

### 2.1. Exportation des sources LVGL
1. Dans PicoPixel, cliquez sur Export et choisissez la cible LVGL v8.3 (C code).
2. Extrayez l'archive ZIP dans le repertoire /src/ui/ de votre depot GitHub.

### 2.2. Correctifs Post-Export (Polices et Graphiques)
Ajoutez ces regles dans votre fichier lv_conf.h et dans votre fonction d'initialisation ui_custom_post_init() :

1. Activation des polices dans lv_conf.h :
```c
#define LV_FONT_MONTSERRAT_18 1
#define LV_FONT_MONTSERRAT_24 1
#define LV_FONT_MONTSERRAT_48 1
```

2. Suppression du quadrillage des graphiques (Chart 1 et Chart 2) :
```c
lv_chart_set_div_line_count(ui_Chart1, 0, 0);
lv_chart_set_div_line_count(ui_Chart2, 0, 0);
lv_chart_set_point_count(ui_Chart1, 60);
lv_chart_set_point_count(ui_Chart2, 60);
```

3. Application de la police grand format sur les compteurs :
```c
lv_obj_set_style_text_font(ui_LabelRpm,   &lv_font_montserrat_48, LV_PART_MAIN);
lv_obj_set_style_text_font(ui_LabelConso, &lv_font_montserrat_48, LV_PART_MAIN);
lv_obj_set_style_text_font(ui_LabelAuto,  &lv_font_montserrat_48, LV_PART_MAIN);
```

---

## 3. Architecture Logicielle Temps Reel (FreeRTOS Dual-Core)

Les taches sont reparties sur les deux coeurs du processeur pour eviter tout ralentissement de l'affichage RGB :

```text
+-------------------------------------------------------------------+

|                        ESP32-S3 (240 MHz)                         |
|                                                                   |
|  CORE 0 (PRO_CPU) : Pile Radio et Telemetrie                      |
|  - Task_BLE_BMS (1 Hz)  --> Client GATT NimBLE (Smart BMS JBD)    |
|  - Task_BLE_MOT (4 Hz)  --> Client GATT NimBLE (Dongle Fardriver) |
|  - Mutex                --> Structure partagee MarineTelemetry_t  |
|                                                                   |
|  CORE 1 (APP_CPU) : Rendu Graphique et Tactile                    |
|  - Task_LVGL (60 Hz)    --> Boucle lv_timer_handler() + DMA RGB   |
|  - ISR_Touch_GT911      --> Interruption tactile I2C              |
+-------------------------------------------------------------------+
```
## 4. Specification des Protocoles Bluetooth Low Energy (BLE)

### 4.1. Smart BMS OZO (Protocole JBD / Xiaoxiang)
L'application OZO BATTERIES communique via le profil GATT serie standard des BMS JBD :
* Service UUID : 0000ff00-0000-1000-8000-00805f9b34fb
* Notify (RX ESP32) : 0000ff01-0000-1000-8000-00805f9b34fb
* Write (TX ESP32) : 0000ff02-0000-1000-8000-00805f9b34fb

| Commande | Trame Hexadecimale (TX) | Donnees retournees (RX) |
| :--- | :--- | :--- |
| Infos generales | DD A5 03 00 FF FD 77 | Tension totale (10 mV), Courant signe (10 mA), SoC (%), Cycles, Temperatures. |
| Tension cellules | DD A5 04 00 FF FC 77 | Tableau uint16_t Big-Endian de la tension de chaque cellule en mV. |
| Coupure Decharge | DD 5A E1 02 00 02 FF 1B 77 | Desactive le MOSFET de decharge (securite / hivernage). |

### 4.2. Controleur Moteur Fardriver
Le module BLE du controleur Fardriver diffuse des trames binaires contenant :
* Le regime electrique (eRPM), a diviser par le nombre de paires de poles du moteur pour obtenir les tr/min (RPM).
* Les temperatures du controleur et du stator moteur (en degres C).
* Le courant bus DC permettant le calcul de la puissance active : P_inst = U_pack * I_pack.

### 4.2.1. Note Methodologique TP (Validation des Trames Fardriver)

Selon la generation du dongle Bluetooth embarque sur le controleur Fardriver (ancienne generation profil UART `0xFFE0` ou nouvelle generation `0xFF00`) et la version du micrologiciel moteur, l'alignement des octets (offsets) dans la trame binaire peut varier de 1 a 2 octets.

**Protocole de validation experimental (avant integration C++) :**
1. Utiliser un analyseur GATT BLE (ex. *nRF Connect*) a proximite du cockpit pour relever les UUIDs exacts du service et de la caracteristique en mode *Notify*.
2. Capturer une trame brute de 16 a 20 octets a l'arret (`0 RPM`), puis a regime stabilise (ex. `1500 RPM`).
3. Identifier par comparaison differentielle les octets correspondant a :
   - La vitesse electrique (`eRPM`, encodage 16-bit Big-Endian ou Little-Endian selon firmware).
   - Le courant bus DC (`0.1 A / bit`).
   - Les sondes thermiques (etage MOSFET controleur et bobinage stator moteur).
4. Ajuster les indices du tableau `data[]` dans la fonction `parse_fardriver_packet()` du fichier `src/ble_fardriver.cpp` ainsi que le parametre `motor_pole_pairs` lors de l'appel a `ble_fardriver_init()`.



### 4.3. Calcul de l'Autonomie Dynamique
La puissance est lissee par une moyenne mobile exponentielle (alpha = 0.15) :
* P_filtree[n] = alpha * P_inst[n] + (1 - alpha) * P_filtree[n-1]
* Autonomie (heures) = (Capacite_Ah * (SoC / 100) * U_pack) / P_filtree_W

---

## 5. Arborescence du Depot GitHub

```text
ozo-marine-esp32-dashboard/
|-- docs/

|   |-- architecture.md
|   |-- protocoles_ble.md
|-- hardware/

|   |-- boitier_marin_ip65.stl
|   |-- schema_alimentation.pdf
|-- src/

|   |-- main.cpp
|   |-- ble_jbd_bms.cpp
|   |-- ble_fardriver.cpp
|   |-- lv_conf.h
|   |-- ui/
|-- platformio.ini
```

---

## 6. Configuration platformio.ini

```ini
[env:waveshare_esp32_s3_7b]
platform = espressif32 @ ^6.5.0
board = esp32-s3-devkitc-1
framework = arduino
board_build.arduino.memory_type = qio_opi
board_build.flash_size = 16MB
board_build.psram_type = opi
build_flags =
    -DBOARD_HAS_PSRAM
    -DLV_CONF_INCLUDE_SIMPLE
    -Isrc
lib_deps =
    lvgl/lvgl @ ^8.3.11
    h2zero/NimBLE-Arduino @ ^1.4.1
    esp32-arduino-libs/ESP32_Display_Panel @ ^0.1.4
```
