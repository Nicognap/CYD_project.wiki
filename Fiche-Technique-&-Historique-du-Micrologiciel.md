**Nom du Projet** : SmartDormoy

**Version Archivée**: V2.03.11.010 (Fixée au 03/11/2026)

**Cible Pédagogique** : Systèmes Embarqués, IoT, Protocoles sans fil et Interfaces Graphiques Actives.

***

### 1. Fiche d'Environnement Logique & Matériel
_Matériel (Hardware)_
* Microcontrôleur principal : Carte ESP32-2432S028R (famille dite "Cheap Yellow Display" ou CYD).
* Écran : LCD TFT 2.8 pouces (Résolution 320x240 pixels), piloté par le contrôleur graphique ILI9341 (via SPI matériel).
* Contrôleur Tactile : Puce résistive XPT2046 interfacée sur son propre bus SPI logiciel/matériel partagé.
* Modules Distants Émetteurs (Provenance des Données) : 
  * Module HELTEC ESP32 équipé d'une sonde étanche DS18B20 plongée dans l'eau de la piscine; d'une seconde pour la mesue de la pompe d'aspiration et enfin d'une sonde BMP280 assurant la métrologie "extérieure"
  * Module ESP32-C3 autonome mesurant les températures intérieures (Cuisine/Chambres/Mezzanine/Salon).

_Environnement de Développement (Software)_
* Framework : Arduino Core pour ESP32 au sein de l'écosystème PlatformIO.
* Dépendances Majeures :
TFT_eSPI : Gestion optimisée du rafraîchissement de l'affichage graphique.
XPT2046_Touchscreen : Lecture brute et conversion des coordonnées de pression tactile.

### 2. Historique des Bugs & Correctifs Appliqués (Rétrospective)
Avant d'atteindre la version stable V2.03.11.010, le code a fait l'objet de plusieurs refactorisations majeures :
#### Bug d'instabilité mémoire (Allocation de buffer) :
* _Symptôme_ : Plantage ou refus de compilation sur les fonctions de formatage textuel (snprintf).
* _Cause_ : Initialisation de la variable de réception textuelle sous la forme d'un simple caractère scalaire _char buf_;.
* _Résolution_ : Transformation en tableaux statiques dimensionnés _char buf[64]_; permettant d'accueillir des chaînes de caractères complexes.

#### Défaut de Lisibilité Architectural (Normage des Variables) :
* _Symptôme_ : Difficulté à identifier l'origine physique des données transmises par les différents capteurs IoT de la maison.
* _Résolution_ : Implémentation d'une nomenclature stricte basée sur l'origine matérielle via des structures de données C++ imbriquées. La variable _myData.tempEau_ a été migrée de manière transparente vers son chemin d'accès absolu : _myData.HELTEC.DS18.TempEau_.
#### Optimisation de l'Ergonomie de Navigation (IHM) :
* _Symptôme_ : Surcharge visuelle de l'interface graphique sur le nouvel écran de filtration (_SCREEN_POMPE_).
* _Résolution_ : Suppression du bouton physique rouge "Menu" devenu obsolète. La boucle principale capture désormais tout événement de pression sur l'IHM (_ts.touched()_) pour réinitialiser le routage vers l'écran d'accueil (_ACCUEIL_).

### 3. Code Source Intégral Consolidé (V2.03.11.010)
Ce script complet intègre l'ensemble de la logique applicative, du décodage de trames ESP-NOW, des rendus géométriques simplifiés (système de filtration, interface maison multichambres, icônes météo dynamiques) et de la machine à états de navigation.

