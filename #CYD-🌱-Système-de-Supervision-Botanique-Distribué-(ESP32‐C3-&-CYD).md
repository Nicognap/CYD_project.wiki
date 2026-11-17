

Ce projet décrit la conception, l'architecture matérielle et logicielle d'un système de surveillance de plantes autonome, modulaire et connecté. Il repose sur des sondes étanches ultra-basse consommation dialoguant avec une console tactile centrale à domicile et un accès déporté.

---

## 📋 1. Cahier des charges & Besoins

* **Harmonisation logicielle :** Un firmware unique et générique flashé sur l'ensemble des sondes (aucun paramétrage spécifique par plante dans les capteurs).
* **Configuration locale centralisée :** Attribution des noms de plantes et des seuils d'alerte (arrosage, exposition lumineuse) directement depuis un écran tactile à domicile (**CYD**).
* **Intégration environnementale :** Exploitation d'une station météo existante pour les données atmosphériques globales (température/hygrométrie de l'air), permettant d'isoler hermétiquement les sondes.
* **Intégration mécanique :** Logement de chaque sonde dans un tube **PVC Ø32 mm** étanche (diamètre intérieur utile ~26 mm) avec accès maintenance par le haut.
* **Autonomie longue durée :** Fonctionnement sur batterie (> 1 an) via optimisation du mode *Deep Sleep* et coupure matérielle des capteurs.
* **Supervision à distance :** Consultation de l'état des plantes en temps réel hors du domicile via passerelle cloud.

---

## ⚖️ 2. Arbitrages Techniques

| Domaine | Choix retenu | Alternative écartée | Justification technique |
| :--- | :--- | :--- | :--- |
| **Protocole local** | **ESP-NOW** | Wi-Fi direct sur sondes | Temps de connexion < 50 ms (contre 2-3 s en Wi-Fi), réduisant drastiquement la consommation énergétique et préservant le réseau domestique. |
| **Batterie sonde** | **LiFePO4 14500 (3,2 V)** | Li-ion 3,7 V (4,2 V max) | Tension nominale stable de 3,2 V permettant un branchement **direct sur la broche `3.3V`** sans régulateur LDO énergivore en veille. Format 14 mm idéal pour le tube PVC 32. |
| **Capteur solaire** | **VEML7700 (I2C)** | BH1750 / Photorésistance | Plage dynamique jusqu'à **120 000 lux** (pas de saturation en plein soleil) et encombrement minimal (16 × 16 mm) pour intégration sous lentille époxy. |
| **Optique & Étanchéité** | **Fenêtre époxy coulée** | Capteur nu en extérieur | Coulée directe de résine époxy anti-UV dans le bouchon PVC percé : étanchéité IP67 garantie tout en gardant le capteur démontable à l'intérieur. |
| **Gestion d'énergie** | **Alimentation par GPIO** | Alimentation `3.3V` continue | Le `VCC` des capteurs est piloté par une broche numérique (`GPIO4`), coupant totalement leur consommation (5-8 mA) durant les phases de sommeil. |

---

## 🏗️ 3. Architecture du Système

Le système s'articule autour d'une topologie en étoile à double couche :

1. **Couche Acquisition (Nœuds Esclaves - ESP32-C3) :**
   * Réveil périodique (toutes les 30 minutes).
   * Activation des capteurs via `GPIO4`, lecture analogique (humidité sol), lecture I2C (luminosité) et lecture tension batterie.
   * Diffusion d'une trame structurée via **ESP-NOW** contenant l'adresse MAC de la sonde et les valeurs brutes.
   * Extinction des capteurs et retour en *Deep Sleep* (~50 µA).
2. **Couche Traitement & IHM Locale (Maître - CYD) :**
   * Réception permanente des trames ESP-NOW.
   * Association de l'adresse MAC au profil botanique enregistré en mémoire Flash (*LittleFS*).
   * Comparaison des mesures aux seuils définis et affichage temps réel sur l'écran tactile (*LVGL*).
3. **Couche Cloud & Déport (Passerelle Wi-Fi) :**
   * Connexion Wi-Fi du CYD vers le réseau domestique.
   * Agrégation avec les données de la station météo locale.
   * Publication vers l'interface distante (MQTT / Home Assistant, Blynk ou Bot Telegram) pour consultation IRL et notifications push.

---

## 🛒 4. Nomenclature Matérielle (BOM)

Liste dimensionnée pour **1 console centrale** et **6 sondes autonomes** :

| Catégorie | Composant | Qté | Spécifications clés | Rôle dans le système |
| :--- | :--- | :---: | :--- | :--- |
| **Console** | **ESP32-2432S028R (CYD)** | 1 | Écran 2,8" tactile, Wi-Fi/BT, lecteur microSD | Cerveau central, interface de configuration, passerelle cloud. |
| **MCU Sonde** | **ESP32-C3 SuperMini** | 6 | Dimensions 22,5 × 18 mm, faible conso Deep Sleep | Microcontrôleur générique embarqué dans chaque tube. |
| **Sonde Sol** | **Capteur capacitif v1.2/v2.0** | 6 | Sortie analogique 0-3,0 V, anti-corrosion | Mesure de la teneur en eau du substrat. |
| **Sonde Lumière** | **Module VEML7700** | 6 | Bus I2C, 0 à 120 klux, 16 × 16 mm | Mesure de l'ensoleillement derrière la fenêtre époxy. |
| **Énergie** | **Accu LiFePO4 14500** | 6 | 3,2 V nominal, 600-700 mAh (format AA) | Alimentation directe sur broche `3.3V` (> 1 an d'autonomie). |
| **Énergie** | **Chargeur LiFePO4** | 1 | Compatible charge 3,65 V max | Recharge sécurisée des accus (ne pas utiliser de chargeur 4,2 V). |
| **Connectique** | **Coupleur pile AA à fils** | 6 | Format 14500, sortie fils souples | Extraction rapide de l'accu par le bouchon supérieur. |
| **Passifs** | **Résistances 100 kΩ (1/4W)** | 12 | 2 par sonde (pont diviseur) | Mesure de la tension batterie sur entrée ADC. |
| **Mécanique** | **Tube PVC Ø32 mm + Tampons** | 6 | Tampon de visite fileté Ø32 mm | Corps étanche de la sonde et trappe de maintenance haute. |
| **Étanchéité** | **Résine époxy + Mastic** | 1 | Résine transparente anti-UV + silicone neutre | Lentille optique sur le bouchon et scellement bas de la sonde. |
| **Câblage** | **Fil silicone AWG 28** | 1 | Souple, multibrins, résistant | Câblage interne compact (proscrire les câbles Dupont). |

---

## 🔌 5. Brochage Standard d'une Sonde (Pinout ESP32-C3 SuperMini)

| Broche ESP32-C3 | Connexion cible | Fonction | Notes techniques |
| :--- | :--- | :--- | :--- |
| **`3V3`** | `+` Batterie LiFePO4 | Alimentation principale | Entrée directe 3,2 V (contourne le régulateur LDO). |
| **`GND`** | `-` Batterie + Masses capteurs | Masse commune | Relier les GND des deux capteurs et du pont diviseur. |
| **`GPIO4`** | `VCC` Sol + `VIN` VEML7700 | Alimentation commutée | Mis à `HIGH` uniquement durant la mesure (< 500 ms). |
| **`GPIO0` (ADC)** | `A0` Capteur humidité sol | Lecture analogique sol | Plage 0 - 3,0 V calibrée entre air sec et eau. |
| **`GPIO1` (ADC)** | Point milieu pont diviseur | Surveillance batterie | Deux résistances de 100 kΩ entre `3V3` et `GND`. |
| **`GPIO8` (SDA)** | `SDA` VEML7700 | Bus données I2C | Bus I2C standard de l'ESP32-C3 SuperMini. |
| **`GPIO9` (SCL)** | `SCL` VEML7700 | Bus horloge I2C | Bus I2C standard de l'ESP32-C3 SuperMini. |

---

## 🛠️ 6. Procédure d'Assemblage Mécanique

1. **Usinage bas (Sonde sol) :** Réaliser une fente longitudinale à la base du tube PVC 32. Insérer la lame du capteur capacitif en gardant sa partie électronique à l'intérieur du tube. Sceller généreusement au mastic silicone neutre ou à la colle époxy.
2. **Usinage haut (Lentille optique) :** Percer le centre du bouchon fileté (Ø 10-12 mm), poncer l'intérieur du perçage, appliquer un ruban adhésif lisse sur la face externe et couler **2 à 3 mm de résine époxy anti-UV** par l'intérieur.
3. **Empilement interne :**
   * *Niveau bas :* Électronique du capteur d'humidité tropicalisée (vernis isolant).
   * *Niveau médian :* ESP32-C3 SuperMini + coupleur batterie 14500.
   * *Niveau haut :* Module VEML7700 maintenu plaqué contre la face interne de la fenêtre époxy (prévoir une longueur de fil suffisante pour dévisser le bouchon sans arracher les soudures).

---

## 🔋 7. Bilan Énergétique & Autonomie

* **Consommation en Deep Sleep :** ~55 µA (ESP32-C3 seul, capteurs hors tension).
* **Consommation en actif :** ~95 mA pendant 0,4 s (réveil, stabilisation capteurs, mesure, tx ESP-NOW).
* **Fréquence de cycle :** 1 mesure toutes les 30 minutes (48 cycles / jour).
* **Autonomie estimée (Accu LiFePO4 650 mAh) :** **~11 à 13 mois** (incluant une marge de sécurité de 20 % liée aux variations thermiques extérieures).

---

## 🔔 8. Supervision à Distance & Notifications (Webhook Discord)

Pour consulter l'état des plantes hors du domicile sans exposer de ports sur le réseau local ni dépendre d'un serveur tiers lourd, le **CYD (`SmartDORMOY`)** utilise un **Webhook Discord**.

### Architecture du flux déporté

1. **Agrégation locale :** Le CYD centralise les trames ESP-NOW (`"PLAN"`) reçues des 6 sondes et compare chaque mesure aux seuils enregistrés en mémoire Flash (`Preferences` / NVS).
2. **Passerelle Wi-Fi :** Lors d'une synchronisation programmée (ex. réveil quotidien NTP) ou d'un déclenchement manuel tactile, le CYD active temporairement sa connexion Wi-Fi.
3. **Publication HTTPS (JSON Embed) :** Le CYD envoie une requête `HTTP POST` sécurisée (`WiFiClientSecure`) vers l'API Discord avec une carte formatée (*Embed*) :
   * **Bannière verte (`#2ECC71`) :** Tous les paramètres (humidité du sol, exposition lumineuse, batterie) sont nominaux.
   * **Bannière rouge (`#E74C3C`) :** Au moins une plante présente un taux d'humidité inférieur à son seuil critique.

### Exemple de charge utile JSON générée par le CYD

```json
{
  "username": "SmartDORMOY",
  "embeds": [
    {
      "title": "⚠️ Arrosage requis !",
      "description": "🌱 **Bilan Botanique SmartDORMOY**\n🚨 **Monstera** : Eau `22%` (seuil 35%) | Lum `1850 lx` | Bat `3.24V`\n✅ **Ficus** : Eau `48%` (seuil 30%) | Lum `2400 lx` | Bat `3.28V`",
      "color": 15158332
    }
  ]
}
```

### Sécurité & Gestion des identifiants (`secrets.h`)

Afin de ne jamais exposer le jeton du Webhook Discord ni les identifiants Wi-Fi sur le dépôt GitHub, ces constantes doivent être isolées dans un fichier `secrets.h` ignoré par Git (`.gitignore`) :

```cpp
// Fichier : include/secrets.h (NE PAS COMMITER SUR GITHUB)
#pragma once

const char* SECRET_WIFI_SSID     = "VOTRE_SSID_WIFI";
const char* SECRET_WIFI_PASS     = "VOTRE_MOT_DE_PASSE";
const char* DISCORD_WEBHOOK_URL  = "https://discord.com";
```
