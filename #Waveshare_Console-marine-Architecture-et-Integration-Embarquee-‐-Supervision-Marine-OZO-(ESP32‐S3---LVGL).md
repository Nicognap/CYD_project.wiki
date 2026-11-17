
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

### 4.4. Gestion de la Memoire PSRAM et Contraintes Temps Reel (DMA RGB vs Radio BLE)

L'interfacage simultane d'une dalle haute resolution (`1024 x 600` en RGB565 16-bit) et d'une double connexion client Bluetooth Low Energy (BLE) sollicite fortement l'architecture memoire de l'ESP32-S3.

#### 1. Allocation du Framebuffer en PSRAM Octal (OPI)
* **Empreinte memoire :** Une image complete en `1024 x 600` pixels (2 octets/pixel) represente **1,2 Mo**, soit bien plus que les 512 Ko de SRAM interne du microcontroleur.
* **Strategie d'allocation :** Le tampon de rendu LVGL (`disp_draw_buf`, dimensionne a 1/10e d'ecran soit `1024 x 60` pixels = 120 Ko) ainsi que le framebuffer complet du controleur LCD sont explicitement alloues dans la **PSRAM externe de 8 Mo** via le drapeau `MALLOC_CAP_SPIRAM`.
* **Bus Octal SPI (OPI) :** L'activation du mode `opi` dans `platformio.ini` permet un transfert sur 8 lignes de donnees paralleles a 80 MHz, garantissant une bande passante suffisante pour le rafraichissement continu de la dalle sans saturer le bus.

#### 2. Arbitrage Bus Memoire et Prevention du Tearing (Effet de Dechirement)
* **Acces DMA continu :** Le peripherique LCD_CAM de l'ESP32-S3 lit la PSRAM en continu via acces direct memoire (DMA) pour alimenter les signaux de synchronisation horizontale et verticale (`HSYNC`, `VSYNC`, `PCLK`) de la dalle ST7262.
* **Conflits d'acces (Bus Contention) :** Si la pile radio BLE (Core 0) ou le processeur graphique LVGL (Core 1) effectuent des ecritures massives simultanees en PSRAM, le controleur DMA peut subir une famine de bande passante (*DMA underrun*), provoquant un decalage horizontal momentane de l'image.
* **Regles de conception appliquees :**
  - **Isolation de la pile BLE en SRAM interne :** Les buffers de la pile `NimBLE` et les piles d'execution (*stacks*) des taches FreeRTOS sont maintenus en SRAM interne (`MALLOC_CAP_INTERNAL`) pour eviter toute latence lors des interruptions radio critiques.
  - **Decouplage par Mutex :** Les donnees télémétriques sont copiees dans une structure legere protegee par semaphore (`g_data_mutex`) afin que la tache graphique (`Task_LVGL_UI`) ne reste jamais bloquee en attente d'une trame radio.
  - **Frequence de rafraichissement maitrisee :** L'actualisation des widgets LVGL est cadencée a **4 Hz** (250 ms), ce qui limite les re-calculs de pixels en PSRAM tout en offrant une lecture parfaitement fluide pour l'oeil humain en navigation.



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



## 7. Schema de Cablage d'Alimentation et Protection CEM

En propulsion electrique marine, le variateur de puissance (Fardriver) decoupe le courant continu du parc batterie a haute frequence (10 a 20 kHz, plusieurs centaines d'amperes). Ce hachage genere de fortes perturbations electromagnetiques (CEM) conduites et rayonnees, ainsi que des rebonds de masse pouvant perturber le controleur tactile capacitif (`GT911`) ou provoquer un redemarrage de l'ESP32-S3.

### 7.1. Synoptique de Cablage et Isolation Galvanique

```text
[ Parc Batterie Bord ]     [ Protections ]        [ Convertisseur Isole ]       [ Poste de Pilotage ]
 (12V Aux ou 48V/72V)

  (+) ----[ Fusible 3A ]----[ Diode TVS ]----+
                                             |    +---------------------+
                                           [Self] |  DC-DC Isole 15W    |       +-------------------+

                                             |    |  Entree : 9-72V DC  |------>| +5V (Bornier VIN) |
                                           [Cond] |  Sortie : 5V / 3A   |       |                   |

                                             |    |  Isolation : 1.5 kV |------>| GND               |
  (-) ---------------------------------------+    +---------------------+       |                   |

                                                                                | Waveshare 7"      |
                                                  +---------------------+       | ESP32-S3-Touch-7B |

                                                  | Buzzer Piezo 5V     |<------| GPIO / IO_EXP     |
                                                  | (Alarme IP65)       |       +-------------------+
                                                  +---------------------+
```

### 7.2. Dimensionnement des Etages de Protection

1. **Protection contre les surtensions et transitoires (Etages Entree) :**
   - **Fusible rapide (3 A) :** Place au plus pres du depart tableau electrique pour proteger le faisceau contre tout court-circuit.
   - **Diode TVS bidirectionnelle (ex. SMBJ58CA pour reseau 48V ou SMBJ15CA pour 12V) :** Ecrete instantanement les pics de tension inductifs lors de la coupure brutale du moteur ou du relais principal du BMS.

2. **Filtrage Mode Differentiel (Filtre LC) :**
   - Une inductance de mode commun (ou self ferrite `100 uH / 3A`) couplee a un condensateur faible ESR (`470 uF / 100V` + `100 nF` ceramique) en entree du convertisseur bloque la remontee des harmoniques de decoupage du controleur moteur.

3. **Isolation Galvanique (Point Critique Tactile Capacitif) :**
   - **Regle absolue :** Ne jamais utiliser un regulateur abaisseur non isole (type LM2596 ou module Buck standard) reliant directement la masse puissance du variateur au GND de l'ecran.
   - **Solution :** Utiliser un convertisseur **DC-DC isole** (ex. gamme *Mean Well DDR-15G-5* ou *Traco Power TEN 15-4811WI*). La separation physique des masses (primaires / secondaires) elimine les courants de mode commun responsables des "faux appuis" sur la dalle tactile capacitive (`GT911`) en milieu humide.

4. **Cablage et Blindage dans le Cockpit :**
   - **Paire torsadee :** Torsader ensemble les fils `+5V` et `GND` entre la sortie du convertisseur DC-DC et le bornier de la carte Waveshare (environ 1 tour tous les 2 cm) pour annuler la surface de boucle inductive.
   - **Pilotage du Buzzer d'alarme :** L'ESP32-S3 fonctionnant en logique `3.3V`, piloter le buzzer `5V` via un transistor MOSFET canal N (ex. `2N7002` ou `BSS138`) avec une diode de roue libre (`1N4148`) en parallele, ou via l'expandeur d'entrees/sorties `CH422G` integre sur la carte Waveshare.
