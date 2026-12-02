# Ciscoo45 — Chauffage Home Assistant

[English](README.md) | **Français** · [Changelog v1.50](CHANGELOG-fr.md)

**Version du projet : v1.50** — Gestion du chauffage électrique par pièce pour Home Assistant : régulation TPI, programmation semaine/week-end, présence, Boost, protection hors-gel avec pilotage optionnel par l'humidité, EDF Tempo et effacement réseau EcoWatt RTE.

Le projet utilise des **blueprints spécialisés**, des fichiers YAML organisés par domaine et des cartes de tableau de bord réutilisables. L'installation est manuelle : les exemples Melleray sont à adapter aux pièces, sondes, appareils et occupants de votre logement.

Cette version réunit les évolutions depuis la v1.30, jusqu'à la généralisation des cartes factorisées de MELL-020. **v1.50** est la version publique du projet ; les références **MELL-xxx** identifient les livraisons de travail et chaque blueprint conserve sa propre version.

[Voir les captures du Dashboard](#dashboard)

## Fonctionnalités

### Chauffage et programmation

- Régulation **TPI** : calcul d'un pourcentage de chauffe à partir des températures intérieure/extérieure et des coefficients de la pièce, puis commande du chauffage sur un cycle.
- Modes **Arrêt, Présence, Absence, Manuel et Hors-gel** ; programmations distinctes semaine/week-end via Scheduler, avec gestion des vacances, jours fériés et télétravail.
- Programmations ponctuelles et accès aux horaires depuis les cartes.
- Relais classiques ou inversés, fil pilote, plusieurs radiateurs commandés ensemble et radiateurs radio **Delta Dore X2D**, selon les équipements configurés.
- Détection des portes/fenêtres ouvertes et suspension de chauffe après le délai prévu, puis reprise après fermeture.
- Gestion **Absence Auto** à l'échelle du logement ou selon l'occupant principal d'une pièce, avec possibilités de forçage de présence.

Les coefficients TPI sont à régler selon la pièce ; ils sont distincts de la puissance nominale en watts utilisée pour les estimations de consommation.

### Hors-gel et humidité

Le mode Hors-gel dispose désormais d'une **température minimale réglable de 6 à 18 °C**. Son option « Pilotage selon humidité » relève la consigne si nécessaire, à partir de la température et de l'humidité relative mesurées.

| Réglage | Fonctionnement |
| --- | --- |
| Température mini | Plancher de la consigne Hors-gel, réglable par pièce |
| Pilotage selon humidité | Option indépendante, activable par pièce |
| Humidité max | De 40 à 80 %, cible initiale de 55 %, par pas de 5 points |
| Ne pas dépasser | Plafond de température réglable de 8 à 20 °C |
| Consigne calculée | Arrondi au dixième supérieur ; application toutes les 30 minutes |
| Fraîcheur des données | Température : 12 h ; humidité : 24 h |

La carte affiche l'humidité actuelle et les réglages uniquement lorsqu'ils sont utiles. La couleur de la cible distingue la correction active, l'atteinte du plafond et le repli en l'absence de données exploitables.

Le calcul s'appuie sur la relation température/humidité relative de Magnus. Les réglages manuels de température gardent un pas de 0,5 °C ; le résultat calculé a une résolution de 0,1 °C, sans prétendre à une précision physique de mesure équivalente. Les changements de réglage et les défauts de validité sont traités sans attendre la prochaine demi-heure.

Les corrections Tempo et EcoWatt peuvent abaisser **le plafond autorisé**, sans passer sous la température minimale Hors-gel. Exemple : plafond 18 °C, minimum 12 °C, Tempo −2 °C et EcoWatt −1 °C → plafond effectif 15 °C. Une consigne d'humidité de 14,4 °C reste à 14,4 °C ; une demande de 17 °C est limitée à 15 °C, sans seconde soustraction de la réduction.

Le calcul utilise les valeurs et horodatages disponibles dans HA. Il ne force pas le réveil d'une sonde Zigbee sur pile. Une valeur inchangée dans l'historique ne prouve pas à elle seule une absence de communication radio. Chauffer peut réduire l'humidité **relative**, mais ne retire pas l'eau de l'air ; la cible peut rester hors d'atteinte au plafond autorisé.

### Boost et priorités

Le **Boost** impose temporairement sa consigne, avec durée et comportement de fin configurables. Il peut être lancé depuis le tableau de bord ou un bouton physique. Les notifications permettent de l'arrêter ou de le prolonger. L'action « Arrêter » et le contrôle de l'épisode concerné ont été corrigés ; une action provenant d'un ancien Boost ne doit pas agir sur un nouveau Boost.

**Le Boost est prioritaire sur les réductions Tempo, Absence Auto et EcoWatt.** À sa fin, les corrections encore applicables reprennent. Les protections existantes liées aux ouvertures et à l'arrêt général restent applicables : le Boost ne les contourne pas.

### EDF Tempo

- Affichage des couleurs du jour et du lendemain, de la période HC/HP et des tarifs fournis par [API Couleur Tempo](https://www.api-couleur-tempo.fr/).
- Contrôle général et par pièce, avec réductions configurables en **heures pleines** pour les jours Blanc et Rouge.
- Vérification toutes les **30 minutes** ; validation de la date de la couleur du lendemain pour afficher « Inconnu » après minuit tant que la nouvelle information n'est pas disponible.
- Notifications du prochain jour dès que sa couleur est connue, avec activation et préférences **par personne** : toutes les couleurs, Blanc et Rouge, ou Rouge uniquement.
- Choix entre tous les appareils de cette personne et ses appareils uniquement lorsqu'elle est présente dans le logement.
- Réglages regroupés dans des tiroirs, avec choix exclusifs et commandes générales/individuelles.

### Effacement réseau EcoWatt RTE

L'intégration **MyEcoWatt by RTE** fournit les signaux utilisés par le projet. EcoWatt concerne la tension sur le réseau national ; il est distinct de la couleur tarifaire EDF Tempo.

| Signal | Comportement |
| --- | --- |
| Vert | Incitation à consommer pendant une période favorable ; aucune réduction |
| Aucun signal | Fonctionnement normal, sans réduction EcoWatt |
| Orange | Réduction réglable ; valeurs initiales : −1 °C, limite de 1 h |
| Rouge | Réduction réglable ; valeurs initiales : −2 °C, limite de 2 h |

Le blueprint EcoWatt est séparé. Il applique sa correction après Tempo, avec une activation générale et par pièce, des réductions par pas de **0,5 °C** et une limite de durée optionnelle pour chaque couleur. Un passage **Orange → Rouge** ouvre la période Rouge ; un Boost ne remet pas les durées d'effacement à zéro.

Le tableau de bord présente le signal en cours, les prochaines plages dans un tiroir, ainsi que les valeurs reçues et effectives. Un sélecteur permet de tester **Auto, Vert, Aucun signal, Orange ou Rouge**, avec ou sans notifications. Sans notifications de test, le suivi des notifications du vrai signal reste actif. Le test utilise la même chaîne que le vrai signal et **agit réellement sur les consignes**. Revenir à Auto à la fin de l'essai.

Les notifications EcoWatt sont configurables par personne et par couleur. Leur retrait est demandé à la fin du signal ; le bouton « Effacer la notification » acquitte l'épisode. Les icônes des pièces reflètent les activations générales et locales : lorsque la correction EcoWatt est désactivée, l'affichage revient à Tempo.

### Notifications et ouvertures

Un mécanisme commun gère les destinataires et l'envoi vers les téléphones/tablettes **Android, iPhone et iPad**, avec des options de transport adaptées à chaque plateforme.

- Boost, suspension de chauffe liée à une ouverture et indisponibilité des sources de température extérieure : ciblage des appareils des personnes présentes.
- Tempo et EcoWatt : préférences de couleurs et de présence propres à chaque utilisateur.
- Protection contre les actions de Boost périmées, limitation de la durée de validité des messages et nettoyage des anciennes notifications lorsque possible.
- Une seule alerte par ouverture physique, même si elle concerne plusieurs chauffages. La notification mobile est envoyée après au moins une minute d'ouverture et confirmation de la suspension dans les états suivis par HA ; son retrait est demandé à la fermeture ou à l'arrêt des chauffages associés.
- Bulles d'ouverture visibles dès l'ouverture si au moins un chauffage associé est dans un **mode autre qu'Arrêt**, même lorsque son relais est à OFF pendant le cycle TPI : pièce, type d'ouvrant et durée, actualisée toutes les 10 secondes. Fond adapté au thème, contour orange puis rouge après une minute, avec nuances porte/fenêtre.

Le suivi global fournit aussi le compteur `sensor.chauffage_ouvertures`. L'accueil livré affiche les **bulles détaillées par ouverture** ; une bulle unique affichant leur nombre n'est pas encore présente dans cet export.

Le choix « Appareils présents » filtre selon la **présence de la personne**, puis vise les téléphones et tablettes enregistrés dans son groupe. Il ne géolocalise pas chaque appareil séparément.

Les notifications Tempo sont ordinaires ; les notifications de Boost, d'ouverture et EcoWatt utilisent un suivi avec retrait lorsque leur situation se termine. La persistance et le retrait silencieux ne sont pas identiques sous Android et iOS : le système mobile et sa connectivité peuvent retarder une livraison ou un effacement.

### Température extérieure consolidée

La source utilisée suit cet ordre de secours : **ressenti OpenWeatherMap → ressenti Météo-France → sonde extérieure locale → valeur fixe de secours (0 °C dans la configuration fournie)**. Le diagnostic indique la source sélectionnée et les notifications signalent les indisponibilités concernées. Il est possible d'adapter la configuration pour privilégier une sonde locale correctement placée.

### Consommation, puissance et coûts

- Estimation des kWh des radiateurs à partir de leur puissance nominale et de l'état de commande, avec suivi journalier HC, HP et total.
- Estimation du coût variable en euros avec les tarifs Tempo applicables au moment de la consommation, sans revaloriser rétroactivement toute la journée au dernier tarif.
- Ligne « Chauffage puissance instantanée » calculée comme **Σ(puissance nominale × demande TPI / 100)**. Un radiateur de 1 000 W à 15 % contribue pour 150 W ; une pièce en Arrêt contribue pour 0 W.
- Historique accessible en cliquant sur les watts et conservation des compteurs existants.

La ligne de puissance représente une **puissance moyenne demandée sur le cycle TPI**, pas une mesure électrique instantanée. Les kWh et coûts suivent séparément les états de commande des radiateurs. Le Linky mesure l'ensemble du logement ; il ne mesure pas individuellement ces radiateurs. Ces chiffres restent des estimations, sans abonnement, et peuvent être partiels après installation ou indisponibilité d'une source. Les nouveaux compteurs ne recalculent pas l'historique antérieur.

### Tableaux de bord

Trois présentations sont disponibles : **Simple**, **Avancée**, et **Chauffage Prog / Debug**. Depuis le tableau des températures, l'icône du radiateur ouvre une fenêtre de la pièce ; on peut changer de présentation ou passer à la pièce précédente/suivante. Un appui long donne accès à la page complète correspondante.

Les courbes de diagnostic 24 h et 6 h affichent la **consigne finale**, après corrections, avec les mesures et la demande de chauffe. Les cartes conservent les programmations, batteries et commandes propres aux équipements installés.

La factorisation via **Decluttering Card** est généralisée : 17 modèles partagés couvrent les variantes Simple, Avancée et Prog, leurs composants et les fenêtres. Sur l'export Melleray, le YAML passe de 86 207 à 28 821 lignes ; sa taille en octets diminue d'environ 72 %. Cela facilite la maintenance ; aucun gain de vitesse de rendu n'a été mesuré, car les cartes sont toujours développées et affichées dans le navigateur.

## Dashboard

Captures de l’installation Melleray, du tableau de bord général aux réglages détaillés. Les valeurs affichées illustrent cette installation. Cliquez sur une image pour l’ouvrir en taille originale.

### 1. Dashboard principal

[![Dashboard principal](Images/Dashboard%20principal%20complet.png)](Images/Dashboard%20principal%20complet.png)

*Vue d’ensemble du logement : températures et humidités par pièce, présence des occupants, météo, EDF Tempo, EcoWatt RTE, suivi Linky et synthèse des consommations de chauffage.*

### 2. Carte simple

[![Carte simple](Images/Carte%20simple.png)](Images/Carte%20simple.png)

*Fenêtre de commande de la pièce Bureau : choix du mode, température mesurée, consigne, demande de chauffe, état des ouvertures, Tempo et Boost. Les boutons et flèches permettent de changer de vue ou de pièce.*

### 3. Carte avancée

[![Carte avancée](Images/Carte%20avanc%C3%A9.png)](Images/Carte%20avanc%C3%A9.png)

*La vue avancée ajoute les états de présence et de chauffage, la consommation du jour, la batterie de la sonde, les programmations et une courbe de température.*

### 4. Dérogation Boost

[![Dérogation Boost](Images/D%C3%A9rogation%20Boost.png)](Images/D%C3%A9rogation%20Boost.png)

*Réglage de la température, de la durée et du comportement en fin de Boost depuis le tiroir de la pièce. Le Boost est désactivé sur cette capture.*

### 5. Corrections Tempo et EcoWatt RTE

[![Corrections Tempo et EcoWatt RTE](Images/Auto-Tempo%20Auto-EcoWatt%20RTE.png)](Images/Auto-Tempo%20Auto-EcoWatt%20RTE.png)

*Deux encadrés distincts regroupent les activations, les réductions de température et les limites de durée EcoWatt. Les lignes de synthèse indiquent les conditions en cours et les consignes après chaque correction.*

### 6. Absence Auto

[![Absence Auto](Images/Auto-Absence.png)](Images/Auto-Absence.png)

*Activation globale et locale, choix de l’occupant principal et affichage de la présence détectée. La ligne de consigne permet de comparer la valeur de base à la valeur corrigée.*

### 7. Hors-gel et pilotage par humidité

[![Hors-gel et pilotage par humidité](Images/Pilotage%20par%20humidit%C3%A9.png)](Images/Pilotage%20par%20humidit%C3%A9.png)

*Température minimale, humidité mesurée, seuil maximal d’humidité et plafond de chauffe sont réunis dans la carte. La cible colorée signale la correction de consigne liée à l’humidité.*

### 8. Carte Prog : programmation et historique

[![Carte Prog : programmation et historique](Images/Carte%20Prog.png)](Images/Carte%20Prog.png)

*La vue Prog de la pièce Michel réunit Scheduler, les courbes sur 24 h et 6 h et le comportement du relais au démarrage. Les graphiques comparent la température intérieure, la consigne finale corrigée, la demande de chauffe et la température extérieure.*

### 9. Édition des horaires avec Scheduler

[![Édition des horaires avec Scheduler](Images/Programmation%20Scheduler.png)](Images/Programmation%20Scheduler.png)

*Édition d’une journée avec plusieurs plages de température, choix des jours de répétition et réglage de la consigne de chaque plage.*

### 10. Dashboard de diagnostic et de test

[![Dashboard de diagnostic et de test](Images/Debug.png)](Images/Debug.png)

*Vue de contrôle regroupant les cartes de test, l’activation générale, la gestion Absence Auto, les forçages de présence et EcoWatt. Les valeurs réellement reçues et les valeurs effectives sont affichées séparément.*

### 11. Énergie : consommation et coût par tarif

[![Énergie : consommation et coût par tarif](Images/Tableau%20Energie%2001.png)](Images/Tableau%20Energie%2001.png)

*Tableau Énergie de Home Assistant : consommation du logement issue du Linky, ventilée par couleur Tempo et période HC/HP, avec les coûts et le détail journalier des appareils. Cette vue nécessite de raccorder les sources correspondantes dans la configuration Énergie de HA.*

### 12. Énergie : répartition par appareil et flux

[![Énergie : répartition par appareil et flux](Images/Tableau%20Energie%2002.png)](Images/Tableau%20Energie%2002.png)

*Répartition quotidienne, classement des consommations par appareil et diagramme des flux par étage et pièce. Les radiateurs sont présentés avec les autres usages suivis ; leur consommation reste une estimation lorsqu’elle est calculée par le projet.*

### 13. Ressources installées dans le Marketplace

[![Ressources installées dans le Marketplace](Images/Marketplace%20-%20Install%C3%A9.png)](Images/Marketplace%20-%20Install%C3%A9.png)

*Exemple des cartes et intégrations présentes dans l’installation Melleray. Certains éléments sont propres à ce logement ; la section Prérequis précise ceux nécessaires au projet.*

## Prérequis

### Home Assistant et équipements

La configuration de référence utilise **Home Assistant 2026.11**. Prévoir une sonde de température par zone, une sonde d'humidité si cette option est utilisée, et une commande de chauffage compatible avec le mode choisi. Les relais, contacts et sondes doivent déjà être intégrés à HA ; ZHA est utilisé dans l'installation de référence, sans être une obligation pour tous les équipements.

La présence des utilisateurs repose sur les entités `person` et les sources de présence configurées. Les notifications nécessitent l'application Home Assistant Companion sur les appareils destinataires et leurs services de notification associés.

### Marketplace : cartes et intégrations

Depuis **Home Assistant 2026.11**, le **Marketplace** est intégré à HA et remplace HACS. Ouvrir **Paramètres → Marketplace** pour installer les projets ci-dessous ; il n'est plus nécessaire d'installer HACS séparément. Voir la [documentation officielle du Marketplace](https://www.home-assistant.io/integrations/marketplace/).

Pour reprendre **le dashboard complet**, installer ces ressources de tableau de bord :

| Projet | Utilisation |
| --- | --- |
| [Button Card](https://github.com/custom-cards/button-card) **7 ou plus récent** | Commandes, états et icônes dynamiques, navigation |
| [Decluttering Card](https://github.com/custom-cards/decluttering-card) | Modèles partagés des cartes de chauffage et des fenêtres |
| [NumberBox Card](https://github.com/junkfix/numberbox-card) | Réglages numériques avec boutons − / + |
| [hui-element](https://github.com/thomasloven/lovelace-hui-element) | Insertion de cartes dans les lignes conditionnelles et tiroirs |
| [Multiple Entity Row](https://github.com/benct/lovelace-multiple-entity-row) | Affichage de plusieurs valeurs sur une ligne |
| [Template Entity Row](https://github.com/thomasloven/lovelace-template-entity-row) | Lignes d'information calculées |
| [Scheduler Card](https://github.com/nielsfaber/scheduler-card) | Consultation et modification des programmations |
| [ApexCharts Card](https://github.com/RomRider/apexcharts-card) | Courbes de diagnostic 24 h et 6 h |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | Cartes de présence et synthèses de l'accueil |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | Styles, encadrements, espacements et alignements |

Ajouter aussi les **intégrations communautaires** correspondant aux fonctions utilisées :

| Projet | Utilisation |
| --- | --- |
| [Scheduler Component](https://github.com/nielsfaber/scheduler-component) | Moteur des programmations, distinct de Scheduler Card |
| [Browser Mod](https://github.com/thomasloven/hass-browser_mod) | Fenêtres superposées et `custom:popup-card` ; aucune extension « Popup Card » séparée |
| [My EcoWatt by RTE](https://github.com/kamaradclimber/rte-ecowatt) | Signal réel et calendrier EcoWatt ; configurer les identifiants API RTE demandés par l'intégration |

Après leur installation depuis le Marketplace, configurer ces intégrations dans **Paramètres → Appareils et services** selon leur documentation. Browser Mod nécessite aussi le rechargement des clients navigateur/application.

Les fonctions suivantes reposent sur des intégrations ou fonctions **natives HA**, à configurer selon les besoins : [Workday](https://www.home-assistant.io/integrations/workday/) pour les jours ouvrés/fériés, [Mobile App](https://www.home-assistant.io/integrations/mobile_app/) et [Companion](https://companion.home-assistant.io/docs/notifications/notifications-basic/) pour les notifications, [OpenWeatherMap](https://www.home-assistant.io/integrations/openweathermap/) et [Météo-France](https://www.home-assistant.io/integrations/meteo_france/) pour les sources météo. Template, Integral, Utility Meter et l'historique sont également natifs. Tempo utilise les capteurs REST/template fournis ; les informations Linky et les autres widgets personnels du dashboard nécessitent leurs sources propres.

Les dépendances visuelles servent au dashboard ; elles ne sont pas nécessaires au calcul TPI seul. Si une fonction ou un widget est retiré, sa dépendance peut l'être aussi après suppression de toutes ses références. Les tiroirs fournis n'exigent pas Bubble Card ou fold-entity-row.

Installer une carte de tableau de bord ne crée pas les capteurs, helpers ou automatisations qu'elle affiche. Après installation des ressources, recharger le navigateur ; suivre également les éventuelles demandes de redémarrage des intégrations. Si les ressources Lovelace sont gérées en YAML, ajouter les ressources indiquées par le Marketplace à cette configuration.

Les blueprints de ce dépôt s'importent séparément : ils ne sont pas des cartes du Marketplace. SQLite Web et le composant expérimental de suivi Zigbee MELL-006 ne sont pas nécessaires.

## Organisation et installation

Les [blueprints](blueprint/) séparent le thermostat TPI, le pilotage des modes semaine/week-end, le Boost, Tempo, Absence Auto et EcoWatt. Le dossier [config](config/) contient les exports de configuration ; choisir l'export fourni avec la v1.50 plutôt qu'un ancien état daté.

La chaîne de consignes suit l'ordre **Pilotage → Tempo → EcoWatt → Absence Auto → consigne finale → TPI → commande du chauffage**, avec les exceptions Boost et Hors-gel/humidité décrites plus haut.

Les helpers restent rangés par nature (`input_boolean`, `input_number`, `input_select`, `input_datetime`, `input_text`, etc.). Les dossiers `template`, `sensor`, `automation`, `script` et `utility_meter` portent les calculs, actions et compteurs. Les macros communes sont dans `custom_templates/`.

1. **Sauvegarder** la configuration et exporter le tableau de bord existant.
2. **Installer les dépendances** correspondant aux fonctions conservées, puis configurer les intégrations et appareils.
3. **Fusionner les fichiers de configuration**, en adaptant les identifiants des pièces, sondes, relais/thermostats, contacts, occupants et services mobiles. Ne pas remplacer aveuglément `configuration.yaml` ou les automatisations personnelles.
4. **Respecter les inclusions existantes** : les listes (`template`, `sensor`, automatisations, notifications…) utilisent `!include_dir_merge_list` ; les dictionnaires de helpers, scripts et compteurs utilisent `!include_dir_merge_named`. Les ancres YAML restent locales à leur fichier. Ne pas laisser une ancienne copie `.yaml` dans un dossier inclus, sous peine de charger des définitions en double.
5. **Importer les blueprints** et raccorder leurs instances à chaque pièce. Dans HA, leurs fichiers résident sous `/config/blueprints/automation/`, même si le dossier source du dépôt s'appelle `blueprint/`. Copier les macros `.jinja` dans `/config/custom_templates/` et conserver les relations prévues entre les helpers.
6. **Vérifier la configuration**, puis recharger les domaines concernés ou redémarrer HA lorsque les changements le nécessitent. Contrôler les entités créées et les journaux avant les essais de chauffe.
7. **Installer le tableau de bord complet** en conservant `decluttering_templates` à la racine, au même niveau que `views`. Une carte factorisée seule ne suffit pas sans ses modèles. Adapter aussi les chemins des vues et fenêtres Browser Mod.
8. **Valider une pièce**, puis étendre aux autres : mode Arrêt, chauffe normale, Boost et fin de Boost, ouvertures, Hors-gel/humidité, Tempo/EcoWatt, notifications et estimations de consommation.

Les blocs communs, registres de pièces et modèles évitent les grandes duplications. Pour ajouter une pièce, renseigner ses entités dans les fichiers concernés et dans les variables des cartes, en conservant les exceptions utiles : sonde partagée avec une autre pièce, plusieurs chauffages, ouverture commune ou équipement RF sans retour d'état.

Dans l'exemple Melleray, 14 pièces disposent de cartes ; 12 circuits sont raccordés aux automatisations. **Boîtes et Couloir étage restent préparés pour un raccordement ultérieur**. SdB Fond renvoie au chauffage SdB ; il ne doit pas compter comme un radiateur supplémentaire. Ces exemples ne sont pas une liste de pièces à reproduire telle quelle.

Le [classeur d'installation](HA%20Chauffage%20Install.xlsx) et les [illustrations](Images/) restent utiles pour comprendre l'organisation initiale. Le classeur documente un état antérieur et ne constitue pas un guide exhaustif de la v1.50. Consulter le [changelog](CHANGELOG-fr.md) pour les évolutions récentes.

## Limites et évolutions envisagées

- Les estimations de consommation ne remplacent pas un compteur électrique ; un état de commande RF X2D n'est pas une confirmation de réception par le radiateur.
- La confirmation des commandes par retour d'état des relais, avec alerte et adaptation aux matériels sans acquittement, reste à développer.
- La fraîcheur des données d'humidité est contrôlée dans HA ; la version retenue n'ajoute pas de composant de surveillance directe Zigbee.
- La recette sur un équipement et un téléphone ne garantit pas le même comportement pour tous les modèles et versions mobiles.
- Restent envisagés : préchauffage progressif avant retour de vacances, décalage des radiateurs d'une même pièce (`over_switch`), délestage local selon la puissance du logement et surveillance complémentaire des anomalies de chauffe.

## Travail original et projet connexe

Ce projet s'appuie sur le travail **« Home Assistant – Gestion de bout en bout du chauffage » d'Argonaute**, présenté sur le [forum HACF](https://forum.hacf.fr/t/gestion-de-bout-en-bout-du-chauffage/4897).

À découvrir également : **[Versatile Thermostat](https://www.versatile-thermostat.org/fr/)** de jmcollin78, pour radiateurs électriques, vannes thermostatiques et climatisation. C'est un projet connexe, pas une dépendance de cette configuration.
