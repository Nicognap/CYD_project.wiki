# 📋 REX & Suivi Technique — Nœud Botanique `C3_MusaDwarf` (Cluster SmartDORMOY)

**Projet :** SmartDORMOY (Télémétrie domotique multi-nœuds ESP-NOW)  
**Cibles matérielles :** ESP32-C3 SuperMini (Sonde plante batterie) ➔ ESP32-C3 (Relais secteur Salon) ➔ ESP32-2432S028R / CYD (Centrale tactile)  
**Protocole :** ESP-NOW (Canal 1 fixe - 2412 MHz), trame binaire signée `"MUSA"` (`0x4153554D` - 16 octets)  
**Statut global :** 🟢 Opérationnel (Télémétrie sol + IHM CYD validées | Capteur lux BH1750 prêt à souder)


---
## 🎯 Objectif
Ajouter une sonde autonome sur batterie (2000 mAh) dédiée à la surveillance d'un bananier nain (*Musa Dwarf Cavendish*) :
* Mesure capacitive de l'humidité du substrat (`GPIO 0`, alimenté à la demande via `GPIO 5`).
* Mesure de l'exposition lumineuse en lux via bus I2C (`BH1750FVI` sur `GPIO 6` / `GPIO 7`).
* Deep Sleep haute autonomie (réveil LED toutes les 15 min, mesure & émission radio toutes les 8 h).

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


