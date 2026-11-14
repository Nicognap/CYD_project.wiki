
Ce module sert d'interface tactile couleur principale (Cheap Yellow Display) à bord du voilier. Il centralise la sécurité, la mécanique et l'aide à la navigation à travers un menu interactif à 4 quadrants.

### 1. Matériel
Composants principaux de l'unité centrale :
* ESP32-2432S028 (CYD) : Écran couleur LCD TFT de 2,8 pouces (Résolution 320x240 pixels), équipé d'un contrôleur graphique ILI9341 et d'une dalle tactile résistive XPT2046 intégrée.
* Module Radio Récepteur LoRa (EBYTE E220-900T22D) : Interconnecté sur les broches série étendues de l'ESP32 pour intercepter les trames des balises distantes (Météo, Moteur, Amarrage).
* Alimentation stable 5V DC / 1A : Branchée via le connecteur USB-C natif de la carte.

Câblage des Broches de l'Écran Tactile Couleur
* Pilote Graphique (TFT ILI9341) : MOSI=13, SCLK=14, CS=15, DC=2, RST=12, Rétroéclairage (BL)=21.
* Contrôleur Tactile (XPT2046) : T_CLK=25, T_CS=33, T_DIN=32, T_DO=39, T_IRQ=36.
* Avertisseur sonore (Buzzer) : GPIO 4 (utilisé pour les alertes d'intrusion et de collision de quai).

### 2. Logiciel
La compilation et l'injection du programme s'effectuent via PlatformIO Core (CLI) depuis le Terminal Linux du Chromebook afin de compiler proprement les bibliothèques d'affichage et de gestion tactile.
