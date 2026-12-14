

# #CYD 🌱 Système de Supervision Botanique Distribué (ESP32‐C3 & CYD)

Ce projet décrit la conception, l'architecture matérielle et logicielle d'un système de surveillance de plantes autonome, modulaire et connecté, intégré au réseau domotique **SmartDORMOY**. Il repose sur des sondes ultra-basse consommation dialoguant via un relais secteur avec la console tactile centrale à domicile (**CYD**).

---

## 📋 1. Cahier des charges & Besoins

* **Architecture modulaire par plante :** Chaque sonde embarque un micrologiciel dédié identifié par une signature binaire unique de 4 octets (`"MUSA"` pour *Musa Dwarf*, `"MARA"` pour *Maranta fascinator*) intégrant le seuil d'arrosage agronomique propre à l'espèce.
* **Intégration IHM tactile locale :** Consultation dédiée sur l'écran tactile **CYD** via une icône interactive devant la tuile *Salon* (`SCREEN_MAISON`) ouvrant l'écran **`SCREEN_PLANTE`**.
* **Autonomie longue durée (> 18 mois) :** Fonctionnement sur batterie Li-Ion haute capacité (2000 mAh) avec module de charge USB-C intégré, suppression matérielle de la LED témoin d'alimentation et coupure totale de l'alimentation des capteurs entre deux relevés.
* **Relais radio résilient :** Passage par un nœud secteur intermédiaire (`C3_Salon`) assurant la mise en cache et la rediffusion périodique des trames vers le CYD (indépendant des cycles de veille de la centrale).
* **Intégration mécanique :** Logement compact étanche avec accès externe pour recharge USB-C et fenêtre optique dédiée au capteur de luminosité.

---

## ⚖️ 2. Arbitrages Techniques

| Domaine | Choix retenu | Alternative écartée | Justification technique |
| :--- | :--- | :--- | :--- |
| **Protocole local** | **ESP-NOW (Canal 1)** | Wi-Fi direct sur sondes | Temps d'émission < 50 ms (à `8.5 dBm` pour éviter tout *brownout* RF), réduisant drastiquement la consommation énergétique. |
| **Topologie réseau** | **Unicast + Relais `C3_Salon`** | Broadcast direct seul | Salve Unicast de 5 paquets (espacés de 150 ms) vers `C3_Salon` pour traverser ses fenêtres BLE, suivie d'une rediffusion Broadcast toutes les 10 s vers le CYD. |
| **Batterie & Charge** | **Li-Ion 3,7 V (2000 mAh) + TP4056** | Accu LiFePO4 14500 | Grande capacité (2000 mAh) rechargeable directement sur site via prise USB-C étanche déportée (`IN+`/`IN-`) sans ouvrir le boîtier. |
| **Capteur solaire** | **BH1750FVI (I2C)** | VEML7700 / Photorésistance | Mesure numérique directe en lux sur bus I2C (`0x23`), plage jusqu'à 65 535 lux idéale en intérieur/véranda et support natif dans le firmware. |
| **Gestion d'énergie** | **Alimentation par `GPIO 5`** | Alimentation continue | Le `VCC` des capteurs est piloté par `GPIO 5`, coupant totalement leur consommation (~5 à 8 mA) durant les phases de *Deep Sleep*. |
| **Interface CYD** | **`TFT_eSPI` natif** | LVGL lourd | Empreinte mémoire minimale, dessin pixel-art direct (`16x22` mis à l'échelle) et réactivité tactile instantanée. |

---

## 🏗️ 3. Architecture du Système

Le système s'articule autour d'une chaîne d'acquisition à trois étages :

1. **Couche Acquisition (Sondes Autonomes - ESP32-C3 SuperMini) :**
   * Réveil périodique toutes les **15 minutes** : clignotement de vie (LED bleue `GPIO 8`), mesure et émission radio toutes les **8 heures** (`32 cycles`).
   * Activation des capteurs via `GPIO 5`, lecture analogique 12-bit du substrat (`GPIO 0`), lecture I2C de l'éclairement (`BH1750` sur `GPIO 6/7`).
   * Envoi d'une trame binaire signée de **16 octets** (`"MUSA"` ou `"MARA"`) vers `C3_Salon`, extinction des capteurs et retour en *Deep Sleep* (**< 60 µA**).
2. **Couche Relais Secteur (`C3_Salon` - Bridge BLE / ESP-NOW) :**
   * Réception des trames `"MUSA"` (`0x4153554D`) et `"MARA"` (`0x4152414D`).
   * Mise en mémoire cache et rediffusion Broadcast toutes les **10 secondes** (espacées de 150 ms pour éviter toute collision avec les écritures Flash NVS du CYD).
3. **Couche Traitement & IHM Locale (Maître - CYD) :**
   * Démultiplexage prioritaire en tête de `OnDataRecv()` par signature 32-bit.
   * Sauvegarde en mémoire RTC (`RTC_DATA_ATTR`) survivant aux cycles de veille du CYD.
   * Affichage dédié sur **`SCREEN_PLANTE`** (accessible depuis l'icône plante devant le *Salon* sur `SCREEN_MAISON`) et suivi télémétrique compact sur `SCREEN_SNIFF`.

```text
[C3_MusaDwarf (Batterie)] ──(ESP-NOW Unicast "MUSA" 16o)──┐
                                                          ├──► [C3_Salon (Relais Secteur)]
[C3_Maranta   (Batterie)] ──(ESP-NOW Unicast "MARA" 16o)──┘               │
                                                        (Rediffusion Broadcast toutes les 10s)
                                                                          ▼
                                                                [CYD Centrale Tactile]
                                                            (SCREEN_MAISON ➔ SCREEN_PLANTE)
```

---

## 🛒 4. Nomenclature Matérielle (BOM)

Liste dimensionnée pour **1 console centrale** et **les sondes botaniques autonomes** :

| Catégorie | Composant | Qté | Spécifications clés | Rôle dans le système |
| :--- | :--- | :---: | :--- | :--- |
| **Console** | **ESP32-2432S028R (CYD)** | 1 | Écran 2,8" tactile (`TFT_eSPI`), Wi-Fi/BT | Centrale tactile, démultiplexage ESP-NOW, affichage `SCREEN_PLANTE`. |
| **MCU Sonde** | **ESP32-C3 SuperMini** | 1 / plante | Antenne céramique, LED PWR retirée | Microcontrôleur basse consommation embarqué dans chaque pot. |
| **Sonde Sol** | **Capteur capacitif Zyrtkeriom** | 1 / plante | Sortie analogique `A0`, anti-corrosion | Mesure de la teneur en eau du substrat (calibré `3466` / `1102`). |
| **Sonde Lumière** | **Module BH1750FVI (GY-302)** | 1 / plante | Bus I2C (`0x23`), 1 à 65 535 lux | Mesure de l'exposition lumineuse quotidienne. |
| **Énergie** | **Batterie Li-Ion 3,7 V** | 1 / plante | Capacité **2000 mAh** | Alimentation autonome haute endurance (> 18 mois). |
| **Chargeur** | **Module TP4056 (avec protection)** | 1 / plante | Entrée `IN+`/`IN-`, Batterie `B+`/`B-`, Sortie `OUT+`/`OUT-` | Gestion de charge Li-Ion et protection contre la décharge profonde. |
| **Connectique** | **Prise USB-C étanche + Inter** | 1 / plante | Châssis étanche + micro-interrupteur | Recharge externe sans démontage et coupure générale maintenance. |

---

## 🔌 5. Brochage Standard d'une Sonde (Pinout ESP32-C3 SuperMini)

| Broche ESP32-C3 | Connexion cible | Fonction | Notes techniques |
| :--- | :--- | :--- | :--- |
| **`5V`** | `OUT+` TP4056 (via interrupteur) | Alimentation principale | Entrée régulée par le LDO interne de la carte. |
| **`GND`** | `OUT-` TP4056 + Masses capteurs | Masse commune | Relier les `GND` de la sonde sol et du `BH1750FVI`. |
| **`GPIO 5`** | `VCC` Zyrtkeriom + `VCC` BH1750 | Alimentation commutée | Mis à `HIGH` uniquement durant la mesure (~300 ms). |
| **`GPIO 0` (ADC)** | `A0` Capteur humidité sol | Lecture analogique sol | Résolution 12-bit (`0..4095`), calibré entre sec (`3466`) et eau (`1102`). |
| **`GPIO 6` (SDA)** | `SDA` BH1750FVI | Bus données I2C | Bus I2C logiciel/matériel (`Wire.begin(6, 7)`). |
| **`GPIO 7` (SCL)** | `SCL` BH1750FVI | Bus horloge I2C | Cadencé à `100 kHz` (`ADDR` non connecté = `0x23`). |
| **`GPIO 8` (LED)** | LED bleue intégrée (active `LOW`) | Diagnostic visuel | 1 flash long (1 s) = réveil/ACK OK ; 3 flashs courts = relais injoignable. |

---

## 🛠️ 6. Procédure d'Assemblage & Étalonnage

1. **Préparation basse consommation (ESP32-C3) :** Dessouder ou retirer mécaniquement la LED rouge témoin d'alimentation (`PWR`) afin d'éliminer sa consommation permanente (~300 µA).
2. **Câblage d'alimentation :**
   * Souder la prise USB-C étanche sur **`IN+`** (rouge) et **`IN-`** (noir) du module **TP4056**.
   * Souder la batterie Li-Ion 2000 mAh sur **`B+`** et **`B-`**.
   * Relier **`OUT+`** (via l'interrupteur marche/arrêt) à la broche **`5V`** de l'ESP32-C3, et **`OUT-`** à **`GND`**.
3. **Tropicalisation & Montage :** Vernir l'électronique supérieure de la sonde capacitive Zyrtkeriom (en laissant la lame de mesure nue), loger l'ensemble dans un boîtier étanche en ne laissant dépasser que la lame dans le substrat et la fenêtre transparente du capteur **BH1750FVI**.
4. **Étalonnage individuel (ADC 12-bit) :**
   * Relever `VALEUR_SEC` à l'air libre (ex. `3466`) et `VALEUR_HUMIDE` en immersion dans l'eau jusqu'au repère blanc (ex. `1102`).
   * Ajuster `SEUIL_ARROSAGE` selon l'espèce (**`45 %`** pour *Musa Dwarf*, **`55 %`** pour *Maranta fascinator*).

---

## 🔋 7. Bilan Énergétique & Autonomie

* **Consommation en Deep Sleep :** **< 60 µA** (ESP32-C3 sans LED PWR, capteurs isolés par `GPIO 5` en haute impédance).
* **Consommation en actif :** ~85 mA pendant ~0,35 s (stabilisation capteurs, lecture ADC/I2C, salve radio ESP-NOW à `8.5 dBm`).
* **Fréquence de cycle :** Réveil LED toutes les 15 min ; mesure complète et émission radio toutes les **8 heures** (3 relevés / jour).
* **Autonomie estimée (Batterie Li-Ion 2000 mAh) :** **> 18 à 24 mois** par charge complète.

---

## 🔔 8. Supervision Déportée & Évolutions

* **Passerelle Wi-Fi CYD :** Lors de la synchronisation horaire quotidienne (NTP Freebox) ou sur déclenchement manuel, le **CYD (`SmartDORMOY`)** dispose des registres RTC (`musa_humidite`, `mara_humidite`, `musa_lux`, `mara_lux`) prêts à être publiés via **Webhook Discord** ou **MQTT** avec alerte visuelle rouge dès qu'un seuil d'humidité critique est franchi.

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
