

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
