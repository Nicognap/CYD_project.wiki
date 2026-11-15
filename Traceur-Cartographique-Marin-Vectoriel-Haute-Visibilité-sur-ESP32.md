# Traceur Cartographique Marin Vectoriel Haute Visibilité sur ESP32

**Niveau :** Master 2 — Systèmes Embarqués / Électronique Marine / Géomatique  
**Architecture :** ESP32 (C++/Arduino), Python 3 (prétraitement SIG), Simulateur Wokwi  
**Interfaçage matériel :** Récepteur AIS & Multiplexeur NMEA 0183 **Quark-Elec QK-A024**

---

## 1. Contexte et Objectifs Pédagogiques

Ce projet étudie la conception d'un afficheur cartographique marin autonome, basse consommation et lisible en plein soleil, capable d'exploiter les flux NMEA 0183 / AIS diffusés en Wi-Fi TCP par un boîtier **Quark-Elec QK-A024**.

L'architecture logicielle répond à trois contraintes critiques de l'informatique embarquée :
1. **Optimisation mémoire (RAM) :** Remplacement des formats textuels (JSON/GeoJSON) par une sérialisation binaire stricte et une lecture en flux continu (*streaming*) depuis une carte microSD.
2. **Géométrie et projection :** Implémentation d'une projection équirectangulaire locale en temps réel pour convertir les coordonnées géodésiques WGS84 en coordonnées pixels.
3. **Ergonomie environnementale :** Conception d'une interface graphique à contraste inversé (*Mode Jour / Plein Soleil*) compensant l'éblouissement sur écran TFT transmissif.

---

## 2. Architecture du Système

```text
[Données SIG / OpenStreetMap] 
       │
       ▼ (Script Python PC - struct.pack)
[Fichier binaire /carte.bin] ──► [Carte microSD (Bus SPI)]
                                          │
[Quark-Elec QK-A024] ──(Wi-Fi NMEA)──► [ESP32] ──(Bus SPI)──► [Écran TFT ILI9341]
```

### Choix de conception
* **Compilation conditionnelle (`#ifdef`) :** Le firmware intègre un sélecteur permettant de basculer sans modification du code métier entre l'environnement virtuel (**Wokwi** via `Adafruit_ILI9341`) et le matériel réel (**IRL** via `TFT_eSPI` avec accélération DMA).
* **Partage du bus SPI :** L'écran TFT et le lecteur microSD partagent les lignes `MOSI`, `MISO` et `SCK`. L'initialisation force explicitement les broches *Chip Select* (`CS`) à l'état haut (`HIGH`) au démarrage pour prévenir toute contention sur le bus.

---

## 3. Spécifications Matérielles et Câblage (Pinout)

| Périphérique | Broche Module | Broche ESP32 | Fonction SPI / Contrôle |
| :--- | :--- | :--- | :--- |
| **Écran ILI9341** | `VCC` | `3V3` | Alimentation logique 3,3 V |
| **Écran ILI9341** | `GND` | `GND` | Masse commune |
| **Écran ILI9341** | `CS` | `GPIO 15` | Chip Select Écran (Actif bas) |
| **Écran ILI9341** | `RST` | `GPIO 4` | Réinitialisation matérielle |
| **Écran ILI9341** | `D/C` | `GPIO 2` | Sélection Donnée / Commande |
| **Écran ILI9341** | `MOSI` | `GPIO 23` | Bus SPI — Master Out Slave In |
| **Écran ILI9341** | `SCK` | `GPIO 18` | Bus SPI — Horloge (Clock) |
| **Lecteur SD** | `CS` | `GPIO 5` | Chip Select Carte SD (Actif bas) |
| **Lecteur SD** | `DI` (MOSI) | `GPIO 23` | Bus SPI partagé (Entrée SD) |
| **Lecteur SD** | `DO` (MISO) | `GPIO 19` | Bus SPI — Master In Slave Out |
| **Lecteur SD** | `SCK` | `GPIO 18` | Bus SPI partagé (Horloge) |

---

## 4. Structure du Protocole Binaire (`/carte.bin`)

Pour éviter la fragmentation mémoire liée au *parsing* de chaînes de caractères, les entités géographiques sont encodées en *Little-Endian* (`<`) selon la structure séquentielle suivante :

| Champ | Type C / Python | Taille | Description |
| :--- | :--- | :--- | :--- |
| `nbSegments` | `uint16_t` (`H`) | 2 octets | Nombre total de polylignes (traits de côte) |
| *Pour chaque segment :* | | | |
| `nbPoints` | `uint16_t` (`H`) | 2 octets | Nombre de sommets composant le segment |
| `lat`, `lon` | `float`, `float` (`ff`) | 8 octets / pt | Coordonnées WGS84 en degrés décimaux |
| `nbBouees` | `uint16_t` (`H`) | 2 octets | Nombre total d'aides à la navigation |
| *Pour chaque bouée :* | | | |
| `lat`, `lon` | `float`, `float` (`ff`) | 8 octets | Position de la bouée (WGS84) |
| `type` | `uint8_t` (`B`) | 1 octet | `1` = Bâbord (Rouge), `2` = Tribord (Vert) |

---

## 5. Modèle Mathématique de Projection

La projection cartographique locale centre l'affichage sur la position du navire $(\phi_0, \lambda_0)$ en orientation *North-Up* :

$$X = \frac{W}{2} + (\lambda - \lambda_0) \cdot \cos(\phi_0) \cdot Z$$

$$Y = \frac{H}{2} - (\phi - \phi_0) \cdot Z$$

* $W, H$ : Résolution de l'écran en pixels ($320 \times 240$).
* $\cos(\phi_0)$ : Facteur de correction de la convergence des méridiens selon la latitude locale.
* $Z$ : Facteur d'échelle (zoom exprimé en pixels par degré).
* L'inversion de signe sur l'axe $Y$ compense l'origine graphique située en haut à gauche de la dalle TFT.

---

## 6. Déploiement et Simulation

### Environnement Virtuel (Wokwi)
1. Importer le fichier `diagram.json` dans un projet **ESP32** sur [Wokwi](https://wokwi.com).
2. Installer les dépendances via le *Library Manager* : `Adafruit ILI9341` et `Adafruit GFX Library`.
3. Vérifier que la directive `#define MODE_SIMULATION_WOKWI` est active en tête de `sketch.ino`.
4. Lancer la simulation : le firmware génère automatiquement un jeu de données binaires de test sur la SD virtuelle avant le rendu.

### Environnement Réel (Matériel Embarqué)
1. Générer le fichier `carte.bin` de la zone de navigation via le script Python et le copier à la racine d'une carte microSD formatée en **FAT32**.
2. Commenter `#define MODE_SIMULATION_WOKWI` et décommenter `#define MODE_REEL_IRL`.
3. Configurer les broches SPI dans `User_Setup.h` de la bibliothèque `TFT_eSPI` et téléverser sur l'ESP32.


---
<img width="1408" height="768" alt="Carto_script" src="https://github.com/user-attachments/assets/8aed6b43-8f75-4f97-b231-31b1bcf4080f" />


## 7. Pistes d'Évolution (Travaux Dirigés)
* **Parsing NMEA 0183 / AIS :** Connexion TCP au port `2000` du **Quark-Elec QK-A024** (`192.168.1.1`) pour décoder les trames `$GPRMC` (position propre) et `!AIVDM` (cibles AIS environnantes).
* **Filtrage spatial (*Clipping*) :** Élimination hors-écran des segments situés en dehors de la *Bounding Box* visible pour accélérer le rafraîchissement.
* **Passage en mode *Course-Up* :** Application d'une matrice de rotation 2D autour du centre écran selon le cap fond (*COG*).
