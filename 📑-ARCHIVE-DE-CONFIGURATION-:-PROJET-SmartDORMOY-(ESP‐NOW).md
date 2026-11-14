
Ce document rassemble la configuration matérielle, les fichiers d'environnement PlatformIO et les codes sources validés pour la liaison sans fil unidirectionnelle entre la sonde thermique et l'écran de centralisation.

## 1. CONFIGURATION MATÉRIELLE & CÂBLAGE
Émetteur : ESP32-C3 Mini
Capteur de température : DS18B20 (Sonde étanche OneWire)
Broche de données (DATA) : Connexion directe sur le GPIO 2
Résistance de rappel (Pull-up) : Résistance obligatoire de 4.7 kΩ placée entre les lignes DATA (GPIO 2) et VCC (3.3V).
Récepteur : Écran CYD (Cheap Yellow Display - ESP32-2432S028R)
Adresse MAC fixe du module Wi-Fi : F4:2D:C9:6A:58:54
Brochage de l'écran intégré : Pilote ILI9341 configuré sur bus SPI matériel partagé avec le contrôleur tactile XPT2046.

## 2. PARTIE ÉMETTEUR : ESP32-C3 MINI
Fichier de configuration : platformio.ini
ini
[env:esp32-c3-devkitm-1]
platform = espressif32
board = esp32-c3-devkitm-1
framework = arduino
monitor_speed = 115200

; Protocole natif obligatoire pour téléverser depuis l'interface JTAG/CDC du Chromebook
upload_protocol = esp-builtin

lib_deps =
    paulstoffregen/OneWire @ 2.3.8
    milesburton/DallasTemperature @ 3.9.1

build_flags = 
    -D ARDUINO_USB_MODE=1
    -D ARDUINO_USB_CDC_ON_BOOT=1

Utilisez le code avec précaution.
Code source : src/main.cpp
cpp
#include <Arduino.h>
#include <WiFi.h>
#include <esp_now.h>
#include <OneWire.h>
#include <DallasTemperature.h>

// Broche DATA du capteur DS18B20
#define ONE_WIRE_BUS 2

OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

// Adresse MAC fixe du récepteur CYD
uint8_t broadcastAddress[] = {0xF4, 0x2D, 0xC9, 0x6A, 0x58, 0x54};

typedef struct struct_message {
  float temperature;
  float humidite;
} struct_message;

struct_message myData;
esp_now_peer_info_t peerInfo;

// Signature du callback spécifique aux architectures ESP32 modernes (CDC intégrée)
void OnDataSent(const wifi_tx_info_t *tx_info, esp_now_send_status_t status) {
  Serial.print("Statut du dernier envoi : ");
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Succes" : "Echec");
}

void setup() {
  Serial.begin(115200);
  delay(1000);

  sensors.begin();
  WiFi.mode(WIFI_STA);

  if (esp_now_init() != ESP_OK) {
    Serial.println("Erreur d'initialisation ESP-NOW");
    return;
  }

  esp_now_register_send_cb(OnDataSent);
  
  memcpy(peerInfo.peer_addr, broadcastAddress, 6);
  peerInfo.channel = 0;  
  peerInfo.encrypt = false;
  
  if (esp_now_add_peer(&peerInfo) != ESP_OK){
    Serial.println("Echec de l'ajout du pair");
    return;
  }
}

void loop() {
  sensors.requestTemperatures(); 
  float tempLecture = sensors.getTempCByIndex(0);

  if(tempLecture != DEVICE_DISCONNECTED_C) {
    myData.temperature = tempLecture;
  } else {
    Serial.println("Lecture -> [Erreur] DS18B20 introuvable sur le GPIO 2 !");
    myData.temperature = 0.0;
  }
  
  myData.humidite = 0.0; // Pas de capteur d'humidité raccordé

  Serial.printf("Envoi -> Temp: %.1f C, Humidite: %.1f %%\n", myData.temperature, myData.humidite);

  esp_now_send(broadcastAddress, (uint8_t *) &myData, sizeof(myData));
  delay(5000);
}

Utilisez le code avec précaution.


Script DeepSleep sur C3Mini-DS18

#include <Arduino.h>
#include <WiFi.h>
#include <esp_now.h>
#include <OneWire.h>
#include <DallasTemperature.h>

// --- CONFIGURATION MATÉRIELLE ---
#define PIN_DS18B20  2     // Broche Data du capteur DS18B20
#define PIN_ADC_BAT  3     // Broche ADC pour la lecture batterie (via pont diviseur)
#define PIN_LED      10    // Broche de la LED Blanc Froid

// --- CONFIGURATION RÉSEAU ---
uint8_t macCYD[] = {0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF}; // À remplacer par la vraie MAC de votre CYD

typedef struct struct_c3mini {
  float temperature;
  float humidite; // Optionnel ou non utilisé ici (0.0)
} struct_c3mini;

struct_c3mini payloadC3;

// --- VARIABLES EN MÉMOIRE RTC (Survivent au Deep Sleep) ---
RTC_DATA_ATTR int etatEveil = 0;        // 0 = Demande conversion, 1 = Lecture et Envoi
RTC_DATA_ATTR int compteurCycles = 0;   // Permet de suivre le temps (ex: ignorer la nuit)
RTC_DATA_ATTR int compteurFlash25 = 0;  // Compteur pour l'envoi Wi-Fi espacé à <25%

OneWire oneWire(PIN_DS18B20);
DallasTemperature sensors(&oneWire);

// Fonction de lecture du pourcentage batterie
float lirePourcentageBatterie() {
  int rawADC = analogRead(PIN_ADC_BAT);
  // Conversion de la valeur ADC en tension réelle (à ajuster selon vos résistances de pont)
  float tensionBat = (rawADC / 4095.0) * 3.3 * 2.0; 
  
  // Mapping tension Li-ion standard (3.5V = 0% / 4.2V = 100%)
  float pourcentage = ((tensionBat - 3.5) / (4.2 - 3.5)) * 100.0;
  if (pourcentage > 100.0) pourcentage = 100.0;
  if (pourcentage < 0.0) pourcentage = 0.0;
  return pourcentage;
}

void setup() {
  pinMode(PIN_LED, OUTPUT);
  digitalWrite(PIN_LED, LOW);
  
  float batPct = lirePourcentageBatterie();

  // --- STRATÉGIE SEUIL ULTRA-BAS < 25% ---
  if (batPct < 25.0) {
    // Flash LED rapide (Toutes les 3 secondes)
    digitalWrite(PIN_LED, HIGH); delay(40); digitalWrite(PIN_LED, LOW);
    
    compteurFlash25++;
    if (compteurFlash25 >= 100) { 
      // Toutes les 100 boucles (100 * 3sec = 5 minutes), on force l'envoi de la température
      compteurFlash25 = 0;
      // Exécuter l'envoi classique ici...
    }
    
    // Sommeil ultra-court pour le prochain flash
    esp_sleep_enable_timer_wakeup(3 * 1000000ULL);
    esp_deep_sleep_start();
  }

  // --- STRATÉGIE STANDARD (DOUBLE RÉVEIL DEEP SLEEP) ---
  if (etatEveil == 0) {
    // PREMIER RÉVEIL : On lance la conversion du capteur
    sensors.begin();
    sensors.setWaitForConversion(false);
    sensors.requestTemperatures();
    
    etatEveil = 1; // Prochain réveil = phase d'envoi
    esp_sleep_enable_timer_wakeup(800 * 1000ULL); // Sommeil de 800ms (Conversion en cours)
    esp_deep_sleep_start();
  } 
  else {
    // SECOND RÉVEIL : Récupération de la donnée et transmission Wi-Fi
    sensors.begin();
    sensors.requestTemperatures();
    payloadC3.temperature = sensors.getTempCByIndex(0);
    payloadC3.humidite = batPct; // Astuce : On passe le % batterie dans le champ humidité pour le CYD !

    // GESTION DE LA LED À 50% (1 flash court au réveil toutes les 5 min)
    if (batPct <= 50.0 && batPct >= 25.0) {
      // Optionnel: Vérifier ici compteurCycles pour couper le flash la nuit
      digitalWrite(PIN_LED, HIGH); delay(30); digitalWrite(PIN_LED, LOW);
    }

    // INIT WI-FI ET ENVOI ESP-NOW (Extrêmement rapide, ~100ms)
    WiFi.mode(WIFI_STA);
    if (esp_now_init() == ESP_OK) {
      esp_now_peer_info_t peerInfo;
      memcpy(peerInfo.peer_addr, macCYD, 6);
      peerInfo.channel = 0;  
      peerInfo.encrypt = false;
      if (esp_now_add_peer(&peerInfo) == ESP_OK) {
        esp_now_send(macCYD, (uint8_t *) &payloadC3, sizeof(payloadC3));
        delay(10); // Laisse le temps au hardware de vider le buffer
      }
    }
    
    WiFi.mode(WIFI_OFF); // Extinction propre du modem Wi-Fi
    
    compteurCycles++;
    etatEveil = 0; // Réinitialisation du cycle pour le prochain réveil dans 5 min
    esp_sleep_enable_timer_wakeup(300 * 1000000ULL); // Sommeil lourd de 5 minutes
    esp_deep_sleep_start();
  }
}

void loop() {
  // Jamais exécuté grâce au Deep Sleep dans le setup
}



3. PARTIE RÉCEPTEUR : ÉCRAN CYD (SmartDORMOY)
Fichier de configuration : platformio.ini
ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200

lib_deps =
    bodmer/TFT_eSPI @ 2.5.43
    PaulStoffregen/XPT2046_Touchscreen @ 0.0.0-alpha+sha.26b691b2c8

build_flags =
    -D USER_SETUP_LOADED=1
    -D ILI9341_2_DRIVER=1
    -D TFT_MISO=12
    -D TFT_MOSI=13
    -D TFT_SCLK=14
    -D TFT_CS=15
    -D TFT_DC=2
    -D TFT_RST=-1
    -D TFT_BL=21
    -D TFT_BACKLIGHT_ON=HIGH
    -D LOAD_GLCD=1
    -D LOAD_FONT2=1
    -D LOAD_FONT4=1
    -D LOAD_FONT6=1
    -D LOAD_FONT7=1
    -D LOAD_FONT8=1
    -D LOAD_GFXFF=1
    -D SMOOTH_FONT=1

Utilisez le code avec précaution.
Code source : src/main.cpp
cpp
#include <Arduino.h>
#include <WiFi.h>
#include <SPI.h>
#include <TFT_eSPI.h>
#include <esp_now.h>

#include <XPT2046_Touchscreen.h>

TFT_eSPI tft = TFT_eSPI();

// Configuration des broches du bus SPI Tactile secondaire du CYD
#define XPT2046_IRQ  36
#define XPT2046_CS   33
#define XPT2046_MISO 39
#define XPT2046_MOSI 32
#define XPT2046_CLK  25

XPT2046_Touchscreen ts(XPT2046_CS, XPT2046_IRQ);

typedef struct struct_message {
  float temperature;
  float humidite;
} struct_message;

struct_message myData;
volatile bool newDataAvailable = false;

enum Ecran { ACCUEIL, SCAN_WIFI, METEO_DETAILS };
Ecran ecranActuel = ACCUEIL;
bool ecranInitialise = false;
unsigned long tempsDemarrage = 0;
unsigned long dernierAppuiTactile = 0;
unsigned long tempsAffichageScan = 0;

#define VERSION_NICO_MOUK "NicoMouk V1.31.10.015 (2026)"

void OnDataRecv(const esp_now_recv_info_t * recv_info, const uint8_t *incomingData, int len) {
  if (len == sizeof(struct_message)) {
    memcpy(&myData, incomingData, sizeof(struct_message));
    newDataAvailable = true;
  }
}

void dessiner_menu_accueil() {
  tft.fillScreen(TFT_BLACK);
  uint16_t color_bleu = tft.color565(0, 127, 255);
  uint16_t color_ocre = tft.color565(255, 130, 0);
  uint16_t color_cyan = tft.color565(0, 188, 212);
  uint16_t color_turquoise = tft.color565(0, 150, 136);
  uint16_t color_gris = tft.color565(117, 117, 117);
  uint16_t color_magenta = tft.color565(233, 30, 99);

  // Logo Thermomètre / Donnée émetteur
  tft.fillCircle(55, 52, 34, color_bleu);
  tft.drawCircle(55, 48, 5, TFT_WHITE);      
  tft.fillRect(53, 34, 5, 11, TFT_WHITE);     
  tft.fillCircle(55, 34, 2, TFT_WHITE);      
  tft.fillCircle(55, 48, 2, color_bleu);     
  
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(TFT_WHITE);
  if (myData.temperature != 0.0) {
    tft.drawString(String(myData.temperature, 1) + " C", 55, 68, 1);
  } else {
    tft.drawString("--- C", 55, 68, 1);
  }

  // Icône Maison centrale
  tft.drawLine(160, 15, 125, 45, color_ocre); 
  tft.drawLine(160, 15, 195, 45, color_ocre);
  tft.drawFastHLine(125, 45, 70, color_ocre);
  tft.drawRect(130, 45, 60, 40, color_ocre);
  tft.drawRect(168, 55, 18, 26, color_ocre);
  tft.fillRect(175, 58, 4, 14, color_ocre);
  tft.fillCircle(177, 74, 4, color_ocre);

  // Goutte d'eau d'humidité
  tft.drawRoundRect(231, 15, 68, 69, 12, color_cyan);
  if (myData.humidite != 0.0) {
    tft.setTextColor(TFT_WHITE);
    tft.drawString(String((int)myData.humidite) + "%", 265, 50, 2);
  } else {
    tft.fillCircle(265, 56, 12, color_cyan);
    tft.fillTriangle(253, 54, 277, 54, 265, 34, color_cyan);
    tft.fillCircle(261, 52, 3, TFT_BLACK);
  }

  // Autres icônes graphiques de l'interface d'accueil
  tft.drawRect(40, 115, 45, 65, color_turquoise);
  tft.fillRect(50, 123, 30, 52, color_turquoise);
  tft.fillRect(54, 148, 4, 4, TFT_BLACK);

  tft.drawCircle(155, 147, 16, color_gris);
  tft.drawCircle(155, 147, 8, color_gris);
  for (int angle = 0; angle < 360; angle += 45) {
    float rad = DEG_TO_RAD * angle;
    tft.fillCircle(155 + cos(rad) * 15, 147 + sin(rad) * 15, 3, color_gris);
  }

  tft.drawRect(234, 130, 62, 59, color_magenta);
  tft.drawRect(234, 121, 62, 9, color_magenta);
  tft.drawRect(235, 120, 62, 68, color_magenta);
  tft.fillCircle(291, 134, 2, color_magenta);
  tft.fillCircle(285, 134, 2, color_magenta);
  tft.fillCircle(279, 134, 2, color_magenta);
  tft.fillRect(236, 132, 9, 2, color_magenta);
  tft.drawCircle(265, 160, 16, color_magenta);
  tft.drawCircle(265, 160, 12, color_magenta);

  tft.setTextColor(TFT_WHITE);
  tft.setTextDatum(MC_DATUM);
  tft.drawString(VERSION_NICO_MOUK, 160, 215, 2);
}

void dessiner_ecran_meteo_details() {
  tft.fillScreen(TFT_BLACK);
  uint16_t color_soleil = tft.color565(255, 180, 0);
  uint16_t color_thermo = tft.color565(233, 30, 99);
  uint16_t color_goutte = tft.color565(0, 127, 255);

  int cx = 85, cy = 75, r = 32;
  tft.drawCircle(cx, cy, r, color_soleil);
  tft.drawTriangle(cx-6, cy-r-3,  cx+6, cy-r-3,  cx, cy-r-16,   color_soleil);
  tft.drawTriangle(cx-6, cy+r+3,  cx+6, cy+r+3,  cx, cy+r+16,   color_soleil);
  tft.drawTriangle(cx-r-3, cy-6,  cx-r-3, cy+6,  cx-r-16, cy,   color_soleil);
  tft.drawTriangle(cx+r+3, cy-6,  cx+r+3, cy+6,  cx+r+16, cy,   color_soleil);

  tft.setTextDatum(TC_DATUM);
  tft.setTextColor(TFT_WHITE);
  tft.drawString("Samedi 31 octobre 2026", 210, 20, 2);

  tft.drawCircle(185, 68, 8, color_thermo);
  tft.fillRect(182, 45, 7, 18, color_thermo);
  tft.fillCircle(185, 68, 4, color_thermo);
  tft.setTextDatum(ML_DATUM);
  
  String tempStr = (myData.temperature != 0.0) ? String(myData.temperature, 0) : "21";
  tft.drawString(tempStr + "`C", 215, 62, 4); 

  tft.drawCircle(185, 115, 8, color_goutte);
  tft.fillTriangle(177, 112, 193, 112, 185, 96, color_goutte);
  tft.setTextColor(color_goutte);
  tft.drawString((myData.humidite != 0.0) ? String((int)myData.humidite) + "%" : "5%", 215, 112, 4);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(TFT_WHITE);
  tft.drawString("Temps ensoleille", 160, 165, 4);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(TFT_DARKGREY);
  tft.drawString("Derniere mise a jour: 14h", 160, 225, 2);
}

void executer_scan_wifi() {
  tft.fillScreen(TFT_BLACK);
  tft.fillRect(0, 0, 320, 35, TFT_DARKCYAN);
  tft.setTextColor(TFT_WHITE);
  tft.setTextDatum(MC_DATUM);
  tft.drawString("SCANNER RESEAUX WIFI...", 160, 17, 4);
  
  int n = WiFi.scanNetworks();
  tft.fillRect(0, 40, 320, 200, TFT_BLACK);
  
  if (n > 0) {
    tft.setTextDatum(TL_DATUM);
    tft.setTextColor(TFT_GREEN);
    int maxAffichage = (n > 6) ? 6 : n;
    for (int i = 0; i < maxAffichage; ++i) {
      tft.drawString(String(i+1) + ": " + WiFi.SSID(i) + " (" + String(WiFi.RSSI(i)) + "dBm)", 20, 55 + (i * 24), 2);
    }
  } else {
    tft.setTextColor(TFT_RED);
    tft.setTextDatum(MC_DATUM);
    tft.drawString("Aucun reseau trouve", 160, 120, 2);
  }
  
  while(ts.touched()) { ts.getPoint(); delay(10); }
  tempsAffichageScan = millis(); 
}

void setup() {
  Serial.begin(115200);
  delay(200);

  WiFi.mode(WIFI_STA);
  WiFi.disconnect();
  delay(200);
  String mac = WiFi.macAddress();

  pinMode(21, OUTPUT);
  digitalWrite(21, HIGH); 

  tft.init();
  tft.setRotation(1);
  
  SPI.begin(XPT2046_CLK, XPT2046_MISO, XPT2046_MOSI, XPT2046_CS);
  
  ts.begin();
  ts.setRotation(1); 

  tft.fillScreen(TFT_WHITE);
  tft.setTextColor(TFT_BLACK, TFT_WHITE);
  tft.setTextDatum(MC_DATUM); 
  tft.drawString("SmartDORMOY", 160, 50, 4); 
  tft.drawString("M@C: " + mac, 160, 120, 2); 
  tft.drawString(VERSION_NICO_MOUK, 160, 190, 2);

  if (esp_now_init() == ESP_OK) {
    esp_now_register_recv_cb(OnDataRecv);
  }
  tempsDemarrage = millis();
}

void loop() {
  uint16_t x = 0, y = 0;
  bool appuiDetecte = false;

  if (ts.touched()) {
    TS_Point p = ts.getPoint();
    x = map(p.x, 200, 3700, 0, 320);
    y = map(p.y, 240, 3800, 0, 240);
    appuiDetecte = true;
  }

  if (ecranActuel == ACCUEIL) {
    if (!ecranInitialise && (millis() - tempsDemarrage > 3000)) {
      dessiner_menu_accueil();
      ecranInitialise = true;
    }
    if (ecranInitialise && appuiDetecte && (millis() - dernierAppuiTactile > 400)) {
      if (x < 100 && y < 105) {
        dernierAppuiTactile = millis();
        ecranActuel = METEO_DETAILS;
        ecranInitialise = false;
      }
      else if (x > 110 && x < 210 && y > 110) {
        dernierAppuiTactile = millis();
        ecranActuel = SCAN_WIFI;
        ecranInitialise = false;
      }
    }
    if (ecranInitialise && newDataAvailable) {
      newDataAvailable = false;
      dessiner_menu_accueil();
    }
  } 
  else {
    if (newDataAvailable) {
      newDataAvailable = false; 
    }
    
    if (!ecranInitialise) {
      if (ecranActuel == METEO_DETAILS) dessiner_ecran_meteo_details();
      else if (ecranActuel == SCAN_WIFI) executer_scan_wifi();
      ecranInitialise = true;
    }
    
    if (appuiDetecte && (millis() - dernierAppuiTactile > 600)) {
      if (ecranActuel != SCAN_WIFI || (millis() - tempsAffichageScan > 1000)) {
        dernierAppuiTactile = millis();
        ecranActuel = ACCUEIL;
        ecranInitialise = false;
      }
    }
  }
  delay(30);
}


================================================================================
FICHE DE VERSIONNING & SYNTAXE DES CORRECTIFS GRAPHIOUES - CYD PROJECT (2026)
Version cible : V1.01.11.005 (2026)
Framework : Arduino / PlatformIO (C++ pur via TFT_eSPI)
================================================================================

1. LOG DES CORRECTIONS GÉOMÉTRIQUES APPLIQUÉES (src/main.cpp)
--------------------------------------------------------------------------------
• [Ligne 33]  Mise à jour de la version globale :
  #define VERSION_NICO_MOUK "NicoMouk V1.01.11.005 (2026)"

• [Lignes 60/62] Rehaussement du label température Maison Orange (Menu d'accueil) :
  Passage des coordonnées de (160, 68) à (160, 36) pour loger le texte "20.9°C" 
  à l'intérieur du triangle du toit, au-dessus de la ligne de base.

• [Lignes 87/88] Recentrage et mise à la norme 80x80 de l'icône ROUAGE (Gris) :
  Changement du centre X de 155 à 160 (alignement parfait au milieu de l'écran).
  Augmentation proportionnelle des rayons de (16 et 8) à (34 et 17) pour égaler 
  le diamètre de l'icône circulaire de température (TOPLEFT).

• [Ligne 115] Écran Météo - Fixation de la date :
  tft.drawString("Samedi 31 octobre 2026", 160, 15, 2);

• [Ligne 120] Écran Météo - Refonte du Soleil Vectoriel (Suppression des 4 triangles) :
  tft.fillCircle(65, 85, 14, color_ocre); 
  tft.drawCircle(65, 85, 20, color_ocre); 
  for(int a=0; a<360; a+=45) {
      float rad = a * 0.01745329;
      tft.drawLine(65 + cos(rad)*23, 85 + sin(rad)*23, 65 + cos(rad)*33, 85 + sin(rad)*33, color_ocre);
  }

• [Ligne 186] Écran Scan Mac - Recalage du bandeau supérieur :
  Passage de la coordonnée Y de 17 à 8 pour recentrer le titre dans l'en-tête.

• [Ligne 236] Écran d'accueil éphémère - Alignement du Pied de page :
  Passage de Y=190 à Y=222 pour caler le texte de version tout en bas au centre.


2. EXPLICATION DES ÉCHECS DE SCRIPT (POUR MÉMOIRE)
--------------------------------------------------------------------------------
• Les outils automatisés (sed/replace) échouaient car le code initial présentait
  une asymétrie par rapport à la grille théorique (le rouage était codé à X=155 
  au lieu de X=160, et l'écran météo s'appelait "dessiner_ecran_meteo_details").
• La lecture de la cartographie par la commande grep -n a permis de cibler
  directement les indices physiques réels des lignes de commande.
================================================================================
cat << 'EOF' > src/main.cpp
#include <Arduino.h>
#include <WiFi.h>
#include <SPI.h>
#include <TFT_eSPI.h>
#include <esp_now.h>
#include <XPT2046_Touchscreen.h>

TFT_eSPI tft = TFT_eSPI();

// Configuration des broches du bus SPI Tactile secondaire du CYD
#define XPT2046_IRQ  36
#define XPT2046_CS   33
#define XPT2046_MISO 39
#define XPT2046_MOSI 32
#define XPT2046_CLK  25

XPT2046_Touchscreen ts(XPT2046_CS, XPT2046_IRQ);

typedef struct struct_message {
  float temperature;
  float humidite;
} struct_message;

struct_message myData;
volatile bool newDataAvailable = false;

enum Ecran { ACCUEIL, SCAN_WIFI, METEO_DETAILS };
Ecran ecranActuel = ACCUEIL;
bool ecranInitialise = false;
unsigned long tempsDemarrage = 0;
unsigned long dernierAppuiTactile = 0;
unsigned long tempsAffichageScan = 0;

#define VERSION_NICO_MOUK "NicoMouk V1.31.10.015 (2026)"

void OnDataRecv(const esp_now_recv_info_t * recv_info, const uint8_t *incomingData, int len) {
  if (len == sizeof(struct_message)) {
    memcpy(&myData, incomingData, sizeof(struct_message));
    newDataAvailable = true;
  }
}

void dessiner_menu_accueil() {
  tft.fillScreen(TFT_BLACK);
  uint16_t color_bleu = tft.color565(0, 127, 255);
  uint16_t color_ocre = tft.color565(255, 130, 0);
  uint16_t color_cyan = tft.color565(0, 188, 212);
  uint16_t color_turquoise = tft.color565(0, 150, 136);
  uint16_t color_gris = tft.color565(117, 117, 117);
  uint16_t color_magenta = tft.color565(233, 30, 99);

  // Logo Thermomètre / Donnée émetteur
  tft.fillCircle(55, 52, 34, color_bleu);
  tft.drawCircle(55, 48, 5, TFT_WHITE);      
  tft.fillRect(53, 34, 5, 11, TFT_WHITE);     
  tft.fillCircle(55, 34, 2, TFT_WHITE);      
  tft.fillCircle(55, 48, 2, color_bleu);     
  
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(TFT_WHITE);
  if (myData.temperature != 0.0) {
    tft.drawString(String(myData.temperature, 1) + " C", 55, 68, 1);
  } else {
    tft.drawString("--- C", 55, 68, 1);
  }

  // Icône Maison centrale
  tft.drawLine(160, 15, 125, 45, color_ocre); 
  tft.drawLine(160, 15, 195, 45, color_ocre);
  tft.drawFastHLine(125, 45, 70, color_ocre);
  tft.drawRect(130, 45, 60, 40, color_ocre);
  tft.drawRect(168, 55, 18, 26, color_ocre);
  tft.fillRect(175, 58, 4, 14, color_ocre);
  tft.fillCircle(177, 74, 4, color_ocre);

  // Goutte d'eau d'humidité
  tft.drawRoundRect(231, 15, 68, 69, 12, color_cyan);
  if (myData.humidite != 0.0) {
    tft.setTextColor(TFT_WHITE);
    tft.drawString(String((int)myData.humidite) + "%", 265, 50, 2);
  } else {
    tft.fillCircle(265, 56, 12, color_cyan);
    tft.fillTriangle(253, 54, 277, 54, 265, 34, color_cyan);
    tft.fillCircle(261, 52, 3, TFT_BLACK);
  }

  // Autres icônes graphiques de l'interface d'accueil
  tft.drawRect(40, 115, 45, 65, color_turquoise);
  tft.fillRect(50, 123, 30, 52, color_turquoise);
  tft.fillRect(54, 148, 4, 4, TFT_BLACK);

  tft.drawCircle(155, 147, 16, color_gris);
  tft.drawCircle(155, 147, 8, color_gris);
  for (int angle = 0; angle < 360; angle += 45) {
    float rad = DEG_TO_RAD * angle;
    tft.fillCircle(155 + cos(rad) * 15, 147 + sin(rad) * 15, 3, color_gris);
  }

  tft.drawRect(234, 130, 62, 59, color_magenta);
  tft.drawRect(234, 121, 62, 9, color_magenta);
  tft.drawRect(235, 120, 62, 68, color_magenta);
  tft.fillCircle(291, 134, 2, color_magenta);
  tft.fillCircle(285, 134, 2, color_magenta);
  tft.fillCircle(279, 134, 2, color_magenta);
  tft.fillRect(236, 132, 9, 2, color_magenta);
  tft.drawCircle(265, 160, 16, color_magenta);
  tft.drawCircle(265, 160, 12, color_magenta);

  tft.setTextColor(TFT_WHITE);
  tft.setTextDatum(MC_DATUM);
  tft.drawString(VERSION_NICO_MOUK, 160, 215, 2);
}

void dessiner_ecran_meteo_details() {
  tft.fillScreen(TFT_BLACK);
  uint16_t color_soleil = tft.color565(255, 180, 0);
  uint16_t color_thermo = tft.color565(233, 30, 99);
  uint16_t color_goutte = tft.color565(0, 127, 255);

  int cx = 85, cy = 75, r = 32;
  tft.drawCircle(cx, cy, r, color_soleil);
  tft.drawTriangle(cx-6, cy-r-3,  cx+6, cy-r-3,  cx, cy-r-16,   color_soleil);
  tft.drawTriangle(cx-6, cy+r+3,  cx+6, cy+r+3,  cx, cy+r+16,   color_soleil);
  tft.drawTriangle(cx-r-3, cy-6,  cx-r-3, cy+6,  cx-r-16, cy,   color_soleil);
  tft.drawTriangle(cx+r+3, cy-6,  cx+r+3, cy+6,  cx+r+16, cy,   color_soleil);

  tft.setTextDatum(TC_DATUM);
  tft.setTextColor(TFT_WHITE);
  tft.drawString("Samedi 31 octobre 2026", 210, 20, 2);

  tft.drawCircle(185, 68, 8, color_thermo);
  tft.fillRect(182, 45, 7, 18, color_thermo);
  tft.fillCircle(185, 68, 4, color_thermo);
  tft.setTextDatum(ML_DATUM);
  
  String tempStr = (myData.temperature != 0.0) ? String(myData.temperature, 0) : "21";
  tft.drawString(tempStr + "`C", 215, 62, 4); 

  tft.drawCircle(185, 115, 8, color_goutte);
  tft.fillTriangle(177, 112, 193, 112, 185, 96, color_goutte);
  tft.setTextColor(color_goutte);
  tft.drawString((myData.humidite != 0.0) ? String((int)myData.humidite) + "%" : "5%", 215, 112, 4);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(TFT_WHITE);
  tft.drawString("Temps ensoleille", 160, 165, 4);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(TFT_DARKGREY);
  tft.drawString("Derniere mise a jour: 14h", 160, 225, 2);
}

void executer_scan_wifi() {
  tft.fillScreen(TFT_BLACK);
  tft.fillRect(0, 0, 320, 35, TFT_DARKCYAN);
  tft.setTextColor(TFT_WHITE);
  tft.setTextDatum(MC_DATUM);
  tft.drawString("SCANNER RESEAUX WIFI...", 160, 17, 4);
  
  int n = WiFi.scanNetworks();
  tft.fillRect(0, 40, 320, 200, TFT_BLACK);
  
  if (n > 0) {
    tft.setTextDatum(TL_DATUM);
    tft.setTextColor(TFT_GREEN);
    int maxAffichage = (n > 6) ? 6 : n;
    for (int i = 0; i < maxAffichage; ++i) {
      tft.drawString(String(i+1) + ": " + WiFi.SSID(i) + " (" + String(WiFi.RSSI(i)) + "dBm)", 20, 55 + (i * 24), 2);
    }
  } else {
    tft.setTextColor(TFT_RED);
    tft.setTextDatum(MC_DATUM);
    tft.drawString("Aucun reseau trouve", 160, 120, 2);
  }
  
  while(ts.touched()) { ts.getPoint(); delay(10); }
  tempsAffichageScan = millis(); 
}

void setup() {
  Serial.begin(115200);
  delay(200);

  WiFi.mode(WIFI_STA);
  WiFi.disconnect();
  delay(200);
  String mac = WiFi.macAddress();

  pinMode(21, OUTPUT);
  digitalWrite(21, HIGH); 

  tft.init();
  tft.setRotation(1);
  
  SPI.begin(XPT2046_CLK, XPT2046_MISO, XPT2046_MOSI, XPT2046_CS);
  
  ts.begin();
  ts.setRotation(1); 

  tft.fillScreen(TFT_WHITE);
  tft.setTextColor(TFT_BLACK, TFT_WHITE);
  tft.setTextDatum(MC_DATUM); 
  tft.drawString("SmartDORMOY", 160, 50, 4); 
  tft.drawString("M@C: " + mac, 160, 120, 2); 
  tft.drawString(VERSION_NICO_MOUK, 160, 190, 2);

  if (esp_now_init() == ESP_OK) {
    esp_now_register_recv_cb(OnDataRecv);
  }
  tempsDemarrage = millis();
}

void loop() {
  uint16_t x = 0, y = 0;
  bool appuiDetecte = false;

  if (ts.touched()) {
    TS_Point p = ts.getPoint();
    x = map(p.x, 200, 3700, 0, 320);
    y = map(p.y, 240, 3800, 0, 240);
    appuiDetecte = true;
  }

  if (ecranActuel == ACCUEIL) {
    if (!ecranInitialise && (millis() - tempsDemarrage > 3000)) {
      dessiner_menu_accueil();
      ecranInitialise = true;
    }
    if (ecranInitialise && appuiDetecte && (millis() - dernierAppuiTactile > 400)) {
      if (x < 100 && y < 105) {
        dernierAppuiTactile = millis();
        ecranActuel = METEO_DETAILS;
        ecranInitialise = false;
      }
      else if (x > 110 && x < 210 && y > 110) {
        dernierAppuiTactile = millis();
        ecranActuel = SCAN_WIFI;
        ecranInitialise = false;
      }
    }
    if (ecranInitialise && newDataAvailable) {
      newDataAvailable = false;
      dessiner_menu_accueil();
    }
  } 
  else {
    if (newDataAvailable) {
      newDataAvailable = false; 
    }
    
    if (!ecranInitialise) {
      if (ecranActuel == METEO_DETAILS) dessiner_ecran_meteo_details();
      else if (ecranActuel == SCAN_WIFI) executer_scan_wifi();
      ecranInitialise = true;
    }
    
    if (appuiDetecte && (millis() - dernierAppuiTactile > 600)) {
      if (ecranActuel != SCAN_WIFI || (millis() - tempsAffichageScan > 1000)) {
        dernierAppuiTactile = millis();
        ecranActuel = ACCUEIL;
        ecranInitialise = false;
      }
    }
  }
  delay(30);
}
EOF

# Mettre à jour la copie locale de secours avec ce code propre
cp src/main.cpp ~/CYD_Console.v1.01.02.11.2026.cpp


pio run --target upload && pio device monitor -b 115200




