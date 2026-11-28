

**Statut :** Déployé (Maison & Passerelle MeshCore) • Campagne de mesures RF en cours  
**Auteur :** NicoMouk — Master 2 Informatique Industrielle  
**Environnement :** ESP32-C3 SuperMini • Heltec WiFi LoRa 32 V3 (`MeshCore Companion BLE`) • ESP32-2432S028 (`CYD`)

---

## 1. Architecture Longue Portée via Réseau Maillé MeshCore

Afin de rapatrier la télémétrie d'un voilier (mouillage/navigation entre son port d'attache et la Côte Bleue ) jusqu'à la centrale tactile **SmartDORMOY** (~40 km), les cartes Heltec LoRa 32 V3 ont été découplées des capteurs filaires et basculées sous le firmware officiel **MeshCore Companion Bluetooth**.

### Topologie Hybride (LoRa 869.618 MHz ↔ BLE ↔ ESP-NOW 2.4 GHz)

![alt](https://github.com/Nicognap/CYD_project/blob/main/Screenshot%202026-11-27%2013.23.13.png)

```text
[ BORD VOILIER (FOS / PSL) ]           [ RÉSEAU PUBLIC MESHCORE ]           [ MAISON CHÂTEAUNEUF ]
┌──────────────────────────┐           ┌────────────────────────┐           ┌──────────────────────────┐
│ C3_cale + C3_AIS         │           │ Répéteurs Régionaux :  │           │ Heltec_Dormoy (Combles)  │
│ (Capteurs cale/intrusion)│           │ • Istres (Rassuen/Sol) │           │ (Companion BLE, 869.618) │
│           │              │           │ • Velaux / Martigues   │           └────────────┬─────────────┘
│      (ESP-NOW)           │           │ • Châteauneuf-RPT1     │                        │ (Nordic UART BLE)
│           ▼              │           └───────────┬────────────┘                        ▼
│ Heltec_Axolotl           │  LoRa 869             │  LoRa 869              ┌──────────────────────────┐
│ (Companion BLE)          │ ─────────►            └──────────────────────► │ C3_Salon (Pont BLE)      │
└──────────────────────────┘                                                │ • Client NimBLE          │
                                                                            │ • Re-broadcast ESP-NOW   │
                                                                            └────────────┬─────────────┘
                                                                                         │ (ESP-NOW Canal 1)
                                                                                         ▼
                                                                            ┌──────────────────────────┐
                                                                            │ Écran Tactile CYD        │
                                                                            │ (Trame "KIRI" 20 octets) │
                                                                            └──────────────────────────┘
```

### Paramètres Radio & Sécurité Validés
* **Profil fréquentiel :** `EU/UK (Narrow)` — **869.618 MHz**, Bande passante `62.5 kHz`, `SF 8`, `CR 8`.
* **Chiffrement :** Canal privé dédié (clé symétrique partagée uniquement entre `Heltec_Axolotl` et `Heltec_Dormoy`) + messages directs chiffrés de bout en bout.
* **Zéro câble entre les nœuds :** `C3_Salon` se connecte automatiquement en client **NimBLE** au service *Nordic UART Service* (`6E400001-...`) de `Heltec_Dormoy` située dans les combles, décode la trame ASCII `K1|Bat|Temp|Hum|Eau|Sec` et la rediffuse en **ESP-NOW** (`0x4B495249` `"ABCD"`, 20 octets) sur le Canal 1.

---

## 2. Optimisation RF : Modification d'Antenne Quart d'Onde (Tutoriel Elektor)

Les modules **ESP32-C3 SuperMini** intègrent d'origine une minuscule antenne céramique CMS dont le bilan de liaison chute rapidement derrière des murs porteurs ou en extérieur.

### Protocole Matériel Appliqué
* **Principe :** Soudure d'un brin de fil rigide de **31 mm ($\lambda / 4$ à 2,412 GHz)** directement sur l'extrémité libre de l'antenne céramique CMS d'origine (sans dessouder le composant CMS).
* **Règles de pose :** Brin maintenu droit et perpendiculaire au plan de masse du PCB, dégagé des conducteurs d'alimentation USB 5V et des nappes I2C (`SDA`/`SCL`) afin d'éviter tout désaccord d'impédance.
* **Puissance d'émission :** Maintenue à la valeur nominale stable (`8.5` à `11 dBm`), les paliers supérieurs (`19.5 dBm`) provoquant des micro-chutes de tension (*brownout*) sur certains lots de SuperMini.

---

## 3. Métrologie & Code d'Extraction RSSI Bas Niveau (`CYD`)

Pour quantifier objectivement le gain en **dBm** avant et après modification de chaque nœud, la centrale **CYD (`main_CYD_1611.cpp`)** extrait l'en-tête matériel `wifi_pkt_rx_ctrl_t` placé en mémoire juste avant la charge utile par la pile ESP-IDF :

```cpp
// Extraction de la métadonnée physique RSSI sans basculer en mode sniffer
wifi_pkt_rx_ctrl_t *rx_ctrl = (wifi_pkt_rx_ctrl_t *)(incomingData - sizeof(wifi_pkt_rx_ctrl_t));
int8_t rssiActuel = rx_ctrl->rssi;

// Filtrage strict par adresse MAC source pour exclure les paquets répétés par C3_Cuisine
if (memcmp(mac, macC3Piscine, 6) == 0) {
    rssi_Piscine = rssiActuel;
}
if (memcmp(mac, macC3Garage, 6) == 0) {
    rssi_Garage = rssiActuel;
}
```

Les valeurs temps réel sont supervisées directement sur l'écran tactile **`SCREEN_SNIFF` (Supervision capteurs)** au format `ON(Xs) -XXdBm`.

---

## 4. Campagne de Mesures Comparatives (Avant / Après Modif Elektor)

*Relevés effectués depuis le terminal CYD fixe (Salon) sur le Canal 1 (2412 MHz) :*



| Nœud Émetteur | Adresse MAC | Distance & Obstacles | RSSI Avant (Céramique CMS) | RSSI Après (Fil 31 mm Elektor) | Gain Net ($\Delta$ dBm) | Statut Liaison |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **`C3_Piscine`** | `E8:3D:C1:8C:66:74` | ~20 m + Local ext. + Murs | *Non capté en direct* | **`-91 dBm`** *(relevé 27/11)* | **>+10 dB** *(direct)* | ✅ Validé |
| **`C3_Cuisine`** | `44:BD:8D:4E:2C:9C` | ~2 m (Cloison intérieure) | **`-82 dBm`** *(relevé 27/11)* | **`-69 dBm`** *(relevé 28/11)* | **>+13 dB** *(direct)* | ✅ Validé |
| **`C3_Salon`** | `E8:3D:C1:8B:D9:F8` | ~3 m (Même pièce) | **`-79 dBm`** *(relevé 27/11)* | *À relever ce week-end* | — | En attente |
| **`C3_Garage`** | `E8:3D:C1:8B:D9:9C` | ~12 m + Dalle / Mur porteur | *Pas de relevé dispo* | *Pas de relevé dispo* | — | En attente |
| **`C3_Mezzanine`** | `44:BD:8D:4D:FC:50` | ~6 m (Plancher étage) | **`-94 dBm`** *(relevé 27/11)* | **`-88 dBm`** *(relevé 28/11)* | **>+06 dB** *(direct)* | ✅ Validé |
| **`C3_ChEnfant`** | `44:BD:8D:4E:11:C0` | ~6 m (Étage + Cloisons) | **`-89 dBm`** *(relevé 27/11)* | *À relever ce week-end* | — | En attente |
| **`C3_ChParent`** | `E8:3D:C1:8B:DA:E0` | ~10 m (Étage + Cloisons) | **`-94 dBm`** *(relevé 27/11)* | **`-72 dBm`** *(relevé 28/11)* | **>+18 dB** *(direct)* | ✅ Validé |



> **Analyse préliminaire (`C3_Piscine`) :** Avant modification, les paquets de la piscine nécessitaient obligatoirement le relais `C3_Cuisine` pour atteindre le salon. Avec le brin quart d'onde de 31 mm, le CYD capte désormais `C3_Piscine` **en direct à `-61 dBm`**, offrant une marge de liaison de **37 dB** au-dessus du seuil de sensibilité ESP-NOW (`-98 dBm`).
