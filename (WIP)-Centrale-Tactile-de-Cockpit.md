
Ce module sert d'interface tactile couleur principale (Cheap Yellow Display) à bord du voilier. Il centralise la sécurité, la mécanique et l'aide à la navigation à travers un menu interactif à 4 quadrants.

### 1. Matériel
Composants principaux de l'unité centrale :
* [ESP32-2432S028](https://www.amazon.fr/dp/B0D2HDT5QR?ref=ppx_yo2ov_dt_b_fed_asin_title) (CYD) : Écran couleur LCD TFT de 2,8 pouces (Résolution 320x240 pixels), équipé d'un contrôleur graphique ILI9341 et d'une dalle tactile résistive XPT2046 intégrée.
* Module Radio Récepteur LoRa [EBYTE E220-900T22D](https://www.amazon.fr/dp/B0G2BSFZF3?ref=ppx_yo2ov_dt_b_fed_asin_title) : Interconnecté sur les broches série étendues de l'ESP32 pour intercepter les trames des balises distantes (Météo, Moteur, Amarrage).
* Alimentation stable 5V DC / 1A : Branchée via le connecteur USB-C natif de la carte.

Câblage des Broches de l'Écran Tactile Couleur
* Pilote Graphique (TFT ILI9341) : MOSI=13, SCLK=14, CS=15, DC=2, RST=12, Rétroéclairage (BL)=21.
* Contrôleur Tactile (XPT2046) : T_CLK=25, T_CS=33, T_DIN=32, T_DO=39, T_IRQ=36.
* Avertisseur sonore (Buzzer) : GPIO 4 (utilisé pour les alertes d'intrusion et de collision de quai).

### 2. Logiciel
La compilation et l'injection du programme s'effectuent via PlatformIO Core (CLI) depuis le Terminal Linux du Chromebook afin de compiler proprement les bibliothèques d'affichage et de gestion tactile.

### 3. Affichage et Navigation
L'écran est configuré en orientation horizontale (Rotation 1, résolution 320x240 pixels). L'interface utilisateur est découpée en deux phases distinctes : le démarrage système et l'aiguillage tactile.

🦎 Écran de Démarrage (Boot-Screen AXOLOTL)
À la mise sous tension de la centrale, le programme efface l'écran en noir profond et affiche une animation d'initialisation :
* Visuel central : Rendu graphique textuel ou logo vectoriel de l'AXOLOTL.
* Signature basse : Le rappel de version clignote au centre : NicoMouk V2.2 2026.
* Stroboscope : La LED de la carte flashe durant 3 secondes pour valider le chargement des pilotes de la dalle tactile, du bus I2C et de la puce LoRa.

🎛️ Le Menu Principal (Les 4 Quadrants Tactiles)
Une fois l'initialisation terminée, l'écran se divise en 4 boutons rectangulaires égaux (160x120 pixels chacun). Chaque bouton fait office d'interrupteur tactile redirigeant vers son sous-programme dédié


📦 Cartographie et comportement des redirections du Menu :
* Bouton 1 : [ 📡 AIS ] (Top-Gauche)
Rôle : Redirige vers l'affichage graphique du scope radar AIS.
Cible : Calcul trigonométrique du CPA et azimut des cargos à proximité.

* Bouton 2 : [ 🥷 DETECTION ] (Top-Droite)
Rôle : Ouvre l'interface de surveillance de sécurité du voilier.
Cible : Traitement de l'intrusion par la triple levée de doute : Ruban de pression de bordure de coffre + Radar mmWave + PaxCounter (compteur de smartphones).

B* outon 3 : [ ⚙️ MOTEUR ] (Bottom-Gauche)
Rôle : Centralise la sécurité mécanique et électrique du bloc moteur.
Cible : Affichage en temps réel des températures issues des sondes étanches DS18B20 : Température du bloc moteur + Température intérieure du coffre moteur + Température du parc de batteries.
* Bouton 4 : [ ⚓ ACCOSTAGE ] (Bottom-Droite)
Rôle : Active l'aide à la manœuvre de port et de quai.
Cible : Analyse de la distance relative aux structures par ultrasons ou laser et surveillance des contraintes de tension sur les amarres.

### 4. Déploiement et Code de Référence (Matrice Tactile)
Pour compiler et injecter ce menu à 4 quadrants depuis le Terminal Linux de ChromeOS sans ouvrir aucun IDE
