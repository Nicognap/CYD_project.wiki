

**Projet :** SmartDORMOY (Télémétrie domotique multi-nœuds ESP-NOW)  
**Cibles matérielles :** ESP32-C3 SuperMini (Sonde plante batterie) ➔ ESP32-C3 (Relais secteur Salon) ➔ ESP32-2432S028R / CYD (Centrale tactile)  
**Protocole :** ESP-NOW (Canal 1 fixe - 2412 MHz), trame binaire signée `"MUSA"` (`0x4153554D` - 16 octets)

---

## 🎯 Objectif
Ajouter une sonde autonome sur batterie (2000 mAh) dédiée à la surveillance d'un bananier nain (*Musa Dwarf Cavendish*) :
* Mesure capacitive de l'humidité du substrat (`GPIO 0`, alimenté à la demande via `GPIO 5`).
* Mesure de l'exposition lumineuse en lux via bus I2C (`BH1750FVI` sur `GPIO 6` / `GPIO 7`).
* Deep Sleep haute autonomie (réveil LED toutes les 15 min, mesure & émission radio toutes les 8 h).

---

## 🛠️ Les 6 Couacs Rencontrés & Solutions Appliquées

### 1. Saturation mémoire et timeouts USB sous ChromeOS (Crostini)
* **Symptôme :** Fermeture brutale du terminal Linux lors de la compilation (`pio run`) et échec de téléversement série vers le CYD (`A serial exception error occurred: Write timeout`).
* **Cause :** La compilation multi-cœurs par défaut sature la RAM du conteneur Linux Crostini, et la passerelle USB-série ChromeOS coupe les transferts binaires volumineux vers le pont CH340.
* **Solution :**
  1. Forcer la compilation mono-cœur (`pio run -j 1`).
  2. Fusionner le bootloader, la table des partitions et le firmware via `esptool.py merge_bin` pour flasher un binaire unique à l'adresse **`0x0`** directement depuis le navigateur via **WebSerial ESPTool**.

### 2. Chute de tension radio (Brownout) sur ESP32-C3 SuperMini
* **Symptôme :** La puce exécute le programme et fait clignoter sa LED bleue, mais aucun paquet radio n'est reçu par les nœuds voisins.
* **Cause :** Sur certaines révisions d'ESP32-C3 SuperMini avec antenne céramique SMD, la puissance d'émission maximale (`WIFI_POWER_19_5dBm`) et l'absence de `WiFi.disconnect(false)` avant le verrouillage du canal empêchent la trame ESP-NOW de partir proprement.
* **Solution :** Alignement strict sur la configuration radio validée des nœuds secteur (`WIFI_POWER_8_5dBm`, `WiFi.disconnect(false)`, et déclaration explicite des protocoles `11B | 11G | 11N` avant verrouillage sur le canal 1).

### 3. Collision de taille de trame (16 octets) dans le démultiplexeur du CYD
* **Symptôme :** `C3_Salon` reçoit et relaie bien la trame `"MUSA"`, mais le compteur `Tr:` reste bloqué à `0` sur l'écran du CYD.
* **Cause :** Trois trames du cluster partagent une longueur exacte de **16 octets** (`Piscine` non signée, `Mezzanine` signée `"MEZZ"`, et `MusaDwarf` signée `"MUSA"`). Le filtre `else if (len == 16)` de la Mezzanine interceptait le paquet avant qu'il n'atteigne le filtre `"MUSA"` situé plus bas dans `OnDataRecv()`.
* **Solution :** Placer le filtre `"MUSA"` (`len == 16 && entete == 0x4153554D`) **en priorité absolue en tête de `OnDataRecv()`** avec une sortie immédiate (`return;`), et exclure explicitement `0x4153554D` du filtre Piscine.

### 4. Accusés de réception (ACK) en mode Broadcast vs Unicast
* **Symptôme :** La LED de diagnostic signalait un échec d'envoi (`3 flashs`) lors du passage en Broadcast (`FF:FF:FF:FF:FF:FF`).
* **Cause :** La couche matérielle 802.11 / ESP-NOW ne génère jamais d'ACK matériel pour une adresse de diffusion Broadcast (`FF:FF:FF:FF:FF:FF`), contrairement à un envoi Unicast ciblé vers l'adresse MAC de `C3_Salon`.
* **Solution :** Cibler `C3_Salon` en Unicast avec salve de 5 paquets espacés de 150 ms (pour traverser les fenêtres de scan BLE de `C3_Salon`), puis laisser `C3_Salon` rediffuser la trame mise en cache en Broadcast toutes les 10 secondes vers le CYD.

### 5. Optimisation de la consommation en Deep Sleep
* **Action matérielle :** Suppression physique de la LED rouge témoin d'alimentation (`PWR`) sur l'ESP32-C3 SuperMini et coupure de l'alimentation `VCC` des capteurs via `GPIO 5` entre deux mesures.
* **Gain :** Réduction du courant de veille de ~350 µA à **< 60 µA**, portant l'autonomie théorique sur batterie 2000 mAh à plus de 18 mois.

### 6. Étalonnage matériel de la sonde capacitive (Zyrtkeriom)
* **Problème :** Les valeurs théoriques par défaut (`3050` / `1320`) donnaient `0 %` à l'air libre.
* **Étalonnage réel relevé via ADC 12-bit :**
  * **Air libre (`VALEUR_SEC`) :** `3466`
  * **Immersion eau (`VALEUR_HUMIDE`) :** `1102`
  * **Seuil d'alerte arrosage (*Musa Dwarf*) :** `45 %`

---

## ✅ Architecture Finale Validée
```text
[C3_MusaDwarf (Batterie)] ──(ESP-NOW Unicast Ch.1, 16o "MUSA")──► [C3_Salon (Relais Secteur)]
                                                                          │
                                                    (Rediffusion Broadcast toutes les 10s)
                                                                          ▼
                                                                [CYD Centrale Tactile]
```
# 📋 REX & Suivi Technique — Nœud Botanique `C3_MusaDwarf` (Cluster SmartDORMOY)

**Projet :** SmartDORMOY (Télémétrie domotique multi-nœuds ESP-NOW)  
**Cibles matérielles :** ESP32-C3 SuperMini (Sonde plante batterie) ➔ ESP32-C3 (Relais secteur Salon) ➔ ESP32-2432S028R / CYD (Centrale tactile)  
**Protocole :** ESP-NOW (Canal 1 fixe - 2412 MHz), trame binaire signée `"MUSA"` (`0x4153554D` - 16 octets)  
**Statut global :** 🟢 Opérationnel (Télémétrie sol + IHM CYD validées | Capteur lux BH1750 prêt à souder)

---

## 📊 État d'Avancement du Sous-Projet Botanique

| Module / Fonctionnalité | Matériel / Cible | État | Détails & Paramètres |
| :--- | :--- | :---: | :--- |
| **Mesure Humidité Sol** | Sonde capacitive Zyrtkeriom (`GPIO 0`) | ✅ Validé | Calibré : Sec = `3466`, Eau = `1102`, Seuil = `45 %` |
| **Gestion Énergie & Veille** | TP4056 + Li-Ion 2000 mAh (`GPIO 5`) | ✅ Validé | LED PWR retirée, VCC capteurs coupé (< 60 µA) |
| **Liaison Radio ESP-NOW** | `C3_MusaDwarf` ➔ `C3_Salon` (`8B:D9:F8`) | ✅ Validé | Unicast Ch.1, salve 5x150 ms, Tx `8.5 dBm` |
| **Relais Secteur Salon** | `C3_Salon` (Bridge BLE + ESP-NOW) | ✅ Validé | Cache `"MUSA"` 16o rediffusé toutes les 10 s |
| **IHM Centrale Tactile** | CYD (`SCREEN_MAISON` + `SCREEN_PLANTE`) | ✅ Validé | Icône plante devant Salon + écran dédié |
| **Mesure Luminosité** | Capteur I2C `BH1750FVI` (`GPIO 6/7`) | ⏳ En attente | Code intégré, en attente réception capteur |
| **Extension 2ᵉ Plante** | `C3_Maranta` (*Maranta fascinator*) | ⏳ Planifié | Emplacement réservé dans `SCREEN_PLANTE` |

---

## 🎯 Objectif
Ajouter une sonde autonome sur batterie (2000 mAh) dédiée à la surveillance d'un bananier nain (*Musa Dwarf Cavendish*) :
* Mesure capacitive de l'humidité du substrat (`GPIO 0`, alimenté à la demande via `GPIO 5`).
* Mesure de l'exposition lumineuse en lux via bus I2C (`BH1750FVI` sur `GPIO 6` / `GPIO 7`).
* Deep Sleep haute autonomie (réveil LED toutes les 15 min, mesure & émission radio toutes les 8 h).

---

## 🔌 Architecture Matérielle & Schémas de Câblage

### 1. Synoptique d'Alimentation & Bus Capteurs (`C3_MusaDwarf`)

```text
┌───────────────────────────┐
│  Prise USB-C Étanche      │
│  (Recharge externe)       │
└──────┬─────────────┬──────┘
    Fil Rouge (+)  Fil Noir (-)
       │             │
       ▼             ▼
┌─────────────────────────────────────────┐       ┌──────────────────────────────┐
│            MODULE TP4056                │       │   Batterie Li-Ion 3.7V       │
│  IN+                        B+ ◄────────┼───────┤   (+) 2000 mAh               │
│  IN-                        B- ◄────────┼───────┤   (-)                        │
│                                         │       └──────────────────────────────┘
│  OUT+ ──► [Interrupteur ON/OFF] ──┐     │
│  OUT- ────────────────────────┐   │     │
└───────────────────────────────┼───┼─────┘
                                │   │
                                ▼   ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          ESP32-C3 SUPERMINI                                     │
│                         GND      5V                                             │
│                                                                                 │
│   [GPIO 5] (VCC Piloté) ────┬─────────────────────────────────┐                 │
│   [GND]    (Masse commune) ─┼───┬─────────────────────────────┼───┐             │
│   [GPIO 0] (ADC Analogique)─┼───┼─────────────────────┐       │   │             │
│   [GPIO 6] (Bus I2C SDA) ───┼───┼─────────────┐       │       │   │             │
│   [GPIO 7] (Bus I2C SCL) ───┼───┼─────┐       │       │       │   │             │
└─────────────────────────────┼───┼─────┼───────┼───────┼───────┼───┼─────────────┘
                              │   │     │       │       │       │   │
                              ▼   ▼     ▼       ▼       ▼       ▼   ▼
                         ┌───────────────────────────┐ ┌─────────────────────────┐
                         │   CAPTEUR LUMIÈRE I2C     │ │   CAPTEUR SOL CAPACITIF │
                         │       BH1750FVI           │ │       Zyrtkeriom        │
                         │  VCC  GND   SCL     SDA   │ │   A0      VCC     GND   │
                         │  (ADDR non connecté=0x23) │ │ (AUOT)    (+)     (-)   │
                         └───────────────────────────┘ └─────────────────────────┘
```

### 2. Tableau Récapitulatif des Connexions (Brochage Exact)

* **Alimentation & Charge :** Raccordement de l'USB-C étanche (`IN+`/`IN-`) et de la batterie Li-Ion (`B+`/`B-`) au module TP4056, puis de la sortie `OUT+` (via interrupteur) et `OUT-` vers l'ESP32-C3 SuperMini (`5V`/`GND`).
* **Capteurs et Bus :** Commutation de l'alimentation des capteurs via `GPIO 5`, lecture analogique de l'humidité sur `GPIO 0`, et communication I2C du capteur de luminosité BH1750FVI sur `GPIO 6` (SDA) et `GPIO 7` (SCL).

---

## 📦 Format de la Trame Binaire `"MUSA"` (16 Octets)

La structure de données transmise via ESP-NOW se compose de 16 octets packités (`__attribute__((packed))`) incluant la signature `0x4153554D` ("MUSA"), le pourcentage d'humidité, le seuil d'alerte, la valeur brute ADC, la luminosité en lux et la tension de la batterie. *(Pour consulter le code source exact de la structure `struct_trame_musa`, veuillez vous référer à la documentation technique initiale).*

---

## 🛠️ Synthèse des Couacs Rencontrés & Solutions

1. **Saturation mémoire et timeouts USB sous ChromeOS :** Résolu en compilant en mono-cœur (`pio run -j 1`) et en flashant les binaires via WebSerial ESPTool (en mode fusionné `0x0` pour les ESP32-C3 ou par partitions séparées pour le CYD).
2. **Chute de tension radio (Brownout) :** Contourné en alignant la puissance d'émission (`8.5 dBm`), en conservant `WiFi.disconnect(false)` et en fixant explicitement les protocoles `11B | 11G | 11N` sur le canal 1.
3. **Collision de taille de trame (16 octets) :** Corrigé en plaçant le filtre prioritaire de l'en-tête `"MUSA"` en tête de la fonction de réception `OnDataRecv()` avec retour immédiat.
4. **Accusés de réception (ACK) Broadcast vs Unicast :** Résolu en ciblant `C3_Salon` en Unicast avec une salve de 5 paquets (espacés de 150 ms), relayés ensuite en mode Broadcast.
5. **Optimisation Deep Sleep :** Réduction de la consommation sous la barre des 60 µA grâce au dessoudage de la LED PWR et à la coupure du `VCC` des capteurs via `GPIO 5`.
6. **Étalonnage sonde capacitive :** Repérage des valeurs réelles via ADC 12-bit (Air libre à `3466`, Eau à `1102`, Seuil d'alerte à `45 %`).
7. **Ergonomie IHM CYD :** Ajout d'une icône dédiée et création de l'écran `SCREEN_PLANTE` accessible depuis `SCREEN_MAISON`.

---

## ✅ Architecture Finale Validée

```text
[C3_MusaDwarf (Batterie)] ──(ESP-NOW Unicast Ch.1, 16o "MUSA")──► [C3_Salon (Relais Secteur)]
                                                                          │
                                                    (Rediffusion Broadcast toutes les 10s)
                                                                          ▼
                                                                [CYD Centrale Tactile]
                                                                (SCREEN_MAISON ➔ SCREEN_PLANTE)
```
