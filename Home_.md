**Bienvenue sur la documentation officielle de CYD_project !**

_CYD_project_ est un projet d'exploration et de développement dédié à la conception d'interfaces homme-machine (IHM) embarquées. L'objectif est de transformer un module matériel compact et abordable — le microcontrôleur ESP32-2432S028 (surnommé Cheap Yellow Display ou CYD) — en de véritables terminaux intelligents et autonomes, tels qu'une station-domicile "domotique" connectée ou encore une console de cockpit.

### Méthodologie et Architecture de Développement

Pour garantir un environnement léger, reproductible et sans latence, le projet repose sur un cahier des charges strict qui privilégie l'efficacité de la ligne de commande aux environnements de développement (IDE) traditionnels :
  * Environnement système : L'intégralité du développement s'effectue sous Linux (conteneur Penguin / Crostini sur Chromebook), démontrant qu'une machine légère suffit à piloter des systèmes embarqués complexes.
  * Approche 100 % Terminal (CLI) : Aucune interface graphique n'est utilisée pour coder ou déployer. Tout est automatisé via le terminal pour garder une maîtrise totale sur les ressources système.
 * Chaîne de compilation : Le projet s'appuie sur PlatformIO Core (CLI) pour gérer de manière déterministe les dépendances logicielles, la compilation du code et le téléversement (flash) via le port USB.
 * Protocole d'exécution déterministe : Chaque script de déploiement est conçu pour être chirurgical. Il exécute uniquement les actions demandées, affiche un bilan d'état obligatoire dans la console, tue immédiatement tout processus résiduel et rend la main à l'utilisateur sur le prompt ($). Aucun moniteur série passif n'est lancé automatiquement afin d'éviter le blocage des ports de communication

***

### Structure du Wiki

Que vous souhaitiez comprendre la genèse du projet ou étudier les protocoles de communication (comme ESP-NOW), ce wiki rassemble l'ensemble de nos recherches et architectures :
1. Le projet : Genèse, objectifs et présentation de la Centrale de Navigation Tactile.
2. Fiche Technique : Spécifications matérielles et historique des versions du micrologiciel.
3. SmartDORMOY : Présentation de l'écosystème connecté.
4. Doc. Tech SmartDORMOY : Archives de configuration et architecture réseau sous protocole ESP-NOW.
5. KIRIE_Console de cockpit : Étude et développement de la centrale tactile dédiée au pilotage.

***

> > 1. [Le projet](https://github.com/Nicognap/CYD_project/wiki/Le-projet-:-Centrale-de-Navigation-Tactile-(ESP32%E2%80%902432S028))
> > 2. [Fiche Technique](https://github.com/Nicognap/CYD_project/wiki/Fiche-Technique-&-Historique-du-Micrologiciel)
> > 3. [SmartDORMOY](https://github.com/Nicognap/CYD_project/wiki/Documentation-Technique-%E2%80%90-Station-M%C3%A9t%C3%A9o-CYD-&-ESP32%E2%80%90C3)
> > 4. [Doc. Techn SmartDORMOY](https://github.com/Nicognap/CYD_project/wiki/Doc.-Tech-%E2%80%90-Station-M%C3%A9t%C3%A9o-CYD-&-ESP32%E2%80%90C3)
> > 5. [KIRIE_Console de cockpit](https://github.com/Nicognap/CYD_project/wiki/(WIP)-Centrale-Tactile-de-Cockpit)
