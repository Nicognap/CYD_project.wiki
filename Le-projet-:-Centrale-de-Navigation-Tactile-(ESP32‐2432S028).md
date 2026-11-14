Ce module centralise les données transmises par les balises LoRa du jardin ou du moteur, et gère l'interface graphique couleur interactive (Radar AIS, Alarme Intrusion multi-capteurs) à bord du voilier

### 1 . Matériel
Composants principaux de l'unité centrale :
* [ESP32-2432S028](https://www.amazon.fr/dp/B0D2HDT5QR?ref=ppx_yo2ov_dt_b_fed_asin_title) (CYD) : Écran couleur LCD TFT de 2,8 pouces (Résolution 320x240 pixels), équipé d'un contrôleur tactile résistif ILI9341, d'un lecteur de carte MicroSD et d'un haut-parleur/buzzer intégré.
* [Module Radio Récepteur LoRa](https://www.amazon.fr/dp/B0G2BSFZF3?ref=ppx_yo2ov_dt_b_fed_asin_title) (ex: EBYTE E220-900T22D) : Connecté au port série étendu de la carte pour intercepter les paquets radio 868 MHz des balises.
* Alimentation 5V DC / 1A : Assurée par un câble USB-C direct de charge ou un régulateur 12V ➡️ 5V relié aux batteries du bord.
### 2. Broches de l'Afficheur Couleur (Configuration d'Usine Intégrée)
Contrairement aux modules OLED, l'écran couleur LCD et son rétroéclairage sont connectés d'office sur les broches SPI internes de la carte :
* Contrôleur Graphique (TFT ILI9341) : MOSI = GPIO 13, SCLK = GPIO 14, CS = GPIO 15, DC = GPIO 2, RST = GPIO 12.
* Rétroéclairage (Backlight) : GPIO 21 (doit être mis à l'état HAUT pour allumer l'écran).
* Buzzer d'Alerte Embarqué : GPIO 4 (utilisé pour les signaux sonores asynchrones d'évitement de collision).

### 3. Logiciel
La programmation de l'écran CYD s'effectue via PlatformIO Core (CLI) depuis le Terminal Linux du Chromebook pour s'assurer une compilation rapide sans crash graphique

### 4. Affichage
L'affichage exploite la totalité des 320x240 pixels en orientation horizontale (Rotation 1). L'interface graphique implémente un système de rendu intelligent : l'écran ne redessine les objets graphiques et les lignes de texte que si une donnée change, éliminant ainsi 100 % du scintillement (flicker).

