***********************************************************
*   🏷️ Version Stable : NicoMouk V1.31.10.015 (2026)      *
***********************************************************

Statut : Écran Tactile Résistif OK | Affichage M@C OK | Communication ESP-NOW active

### 1.  Fiche Matériel (Hardware)


* Module Réception & Affichage : CYD (Cheap Yellow Display)

  * Référence exacte : [ESP32-2432S028R](https://www.amazon.fr/dp/B0D2HDT5QR?ref=ppx_yo2ov_dt_b_fed_asin_title) (Version Dalle Résistive)
  * Écran : 2.8 pouces TFT LCD, Résolution 320x240 pixels, Driver ILI9341
  * Contrôleur Tactile : Résistif, Puce XPT2046
  * Microcontrôleur : ESP32 Room 32D (Dual Core)

* Module Émetteur (Sonde)

  * Référence : [ESP32-C3 Super Mini](https://www.amazon.fr/dp/B0FKH478GK?ref=ppx_yo2ov_dt_b_fed_asin_title)
  * Capteur associé : Capteur de Température et d'Humidité ([Sonde DS18](https://www.amazon.fr/dp/B0GT3XBDXM?ref=ppx_yo2ov_dt_b_fed_asin_title) ou [Sonde BMP280](https://www.amazon.fr/dp/B0GZ3JS9PL?ref=ppx_yo2ov_dt_b_fed_asin_title)), et  [Capteur MPU6050](https://www.amazon.fr/dp/B0H1G5BCSY?ref=ppx_yo2ov_dt_b_fed_asin_title)

### 2. Configuration du Bus SPI & Brochage Spécifique (CYD)

Le problème majeur résolu sur cette version concerne le partage du bus SPI. L'écran TFT et la dalle tactile possèdent des broches physiques déportées. Le code réinitialise le bus matériel secondaire avant de lier la bibliothèque tactile.


| Fonction Tactile | Broche GPIO (ESP32) | Rôle Matériel |
| :--- | :--- | :--- |
| TOUCH_CS | GPIO 33 | Sélection du composant tactile (Chip Select)  |
| TOUCH_IRQ | GPIO 36 | Signal d'interruption (Détection de l'appui)  |
| TOUCH_MOSI | GPIO 32 | Envoi de données SPI  |
| TOUCH_MISO | GPIO 39  | Réception de données SPI  |
| TOUCH_CLK  | GPIO 25	  | Horloge du bus SPI tactile  |
| TFT_BL  | GPIO 21  | Rétroéclairage de l'écran (Backlight - Actif HIGH)  |


### 3. Configuration de l'environnement (PlatformIO)

Dépendances requises dans le fichier platformio.ini du projet CYD :
1. `ini`
1. `[env:esp32-2432S028R]`
1. `platform = espressif32`
1. `board = esp32-2432S028R`
1.  `framework = arduino`
1.  `monitor_speed = 115200`
1.  `lib_deps =`
1.  `TFT_eSPI @ 2.5.43`
1.  `PaulStoffregen/XPT2046_Touchscreen @ 0.0.0-alpha+sha.26b691b2c8`

Note : L'avertissement #warning TOUCH_CS pin not defined émis par TFT_eSPI lors de la compilation est normal et sans impact, la gestion tactile ayant été déportée sur la bibliothèque dédiée de Paul Stoffregen.

### 4. Journal des correctifs appliqués (Historique de débogage)

1. Affichage Éphémère de la M@C : Déplacement de WiFi.mode(WIFI_STA) au tout début du setup(). Sans cela, la fonction réseau de l'ESP32 renvoyait une chaîne vide ou bloquait l'affichage graphique initial.
2. Déblocage du Tactile : Remplacement de la routine de lecture SPI brute par l'usage de la bibliothèque standard XPT2046_Touchscreen. Initialisation des broches via SPI.begin(CLK, MISO, MOSI, CS) avant de lancer ts.begin().
3. Stabilité du Menu Scan Wi-Fi  
    * Ajout d'une boucle de vidage du buffer tactile (while(ts.touched())) lors de l'ouverture du scan pour éliminer l'appui résiduel de l'écran d'accueil.
    * Ajout d'un verrou temporel anti-rebond (tempsAffichageScan) d'une seconde pour empêcher le menu de se refermer instantanément à cause de la nature bloquante de WiFi.scanNetworks().
    * Isolation du rafraîchissement d'écran ESP-NOW : la réception de trames de la C3 ne réinitialise plus l'affichage si l'utilisateur navigue en dehors de l'accueil.

### 5. Scénario
* Scénarios de la pile intelligente (Gestion de la jauge et de l'USB)
  * USB branché (LED orange éteinte après quelques minutes) : La jauge de niveau et le texte du pourcentage disparaissent complètement. Un éclair clignotant seul [⚡] s'affiche au centre de la pile.
  * USB débranché (Sur batterie seule) : L'éclair disparaît instantanément. La pile affiche ses barres de niveau géométriques fixes selon la tension calculée sur le GPIO 1 (Ratio diviseur matériel exact de 4.9) :
    * Si batterie > 75 % : 4 barres s'affichent.
    * Si batterie >= 50 % : 2 barres s'affichent (mi-chemin).
    * Si batterie < 11 % : Le texte d'alerte BATT: xx% surgit à l'écran et le contour de la pile clignote pour forcer l'attention.

