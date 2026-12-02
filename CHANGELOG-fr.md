# Journal des modifications

[English](CHANGELOG.md) | **Français** · [Présentation du projet](README-fr.md)

## v1.50 — Chauffage, humidité, EcoWatt et dashboard factorisé

État préparé pour publication le **2 décembre 2026**, sur la branche `Week-Vs-WE`.

Cette version regroupe les évolutions réalisées depuis la base v1.30, du pilotage par humidité à la généralisation des cartes factorisées. Elle intègre l'état final des propositions locales jusqu'à **MELL-020** ; les essais remplacés en cours de développement ne constituent pas des fonctionnalités à installer.

**v1.50** désigne la version globale publiée sur GitHub. Les identifiants **MELL-xxx** servent à la traçabilité des propositions locales, et les blueprints conservent leurs propres versions. Ces trois numérotations sont distinctes.

### Pilotage par humidité en mode Hors-gel

- Ajout d'une option de pilotage par humidité, activable séparément dans chaque pièce, sans modifier les autres modes de chauffage.
- Remplacement de la température Hors-gel fixe par une température minimale réglable de **6 à 18 °C**, initialisée à **8 °C**.
- Ajout d'une humidité maximale souhaitée, initialisée à **55 %**, réglable de **40 à 80 %** par pas de **5 %**.
- Ajout d'un plafond de consigne par pièce, initialisé à **18 °C**, réglable de **8 à 20 °C**. Une automatisation maintient la cohérence entre minimum et plafond en conservant le dernier réglage modifié.
- Calcul d'une température de maintien à partir de la température ambiante, de l'humidité relative mesurée et de la cible d'humidité. La demande est arrondie au **dixième de degré supérieur**, puis bornée par les réglages de la pièce.
- Application ordinaire de la demande toutes les **30 minutes**, à **:00 et :30**. Les changements de mode, de réglages ou de validité sont traités sans attendre la prochaine échéance habituelle.
- Contrôles de validité des valeurs, des unités et de leur ancienneté : **12 h pour la température**, **24 h pour l'humidité**. Repli conservateur lorsque le calcul n'est plus exploitable ; arrêt de la commande TPI lorsqu'une de ses mesures thermiques ou sa consigne n'est pas numérique.
- Calcul et validations factorisés dans une macro Jinja commune ; helpers et raccordements organisés par pièce, avec conservation des réglages au redémarrage.
- Raccordement des **12 pièces équipées**. Helpers et cartes préparés pour Boîtes et Couloir étage, dont les équipements de chauffage restent à raccorder.
- Conservation des particularités de l'installation, notamment l'utilisation des sondes de l'Atelier pour la Garçonnière.

Le suivi de fraîcheur repose sur `last_reported` des entités Home Assistant existantes, et non sur la seule date du dernier changement de valeur. Une valeur inchangée peut être rapportée à nouveau ; inversement, la date exposée par HA ne prouve pas à elle seule une réception radio récente. L'expérimentation de suivi direct des réceptions Zigbee **MELL-006 n'est pas retenue** dans cette version : aucun composant spécifique ZHA/Zigpy ni réveil forcé des sondes n'est nécessaire.

Chauffer fait baisser l'humidité **relative**, sans évacuer l'eau. Le plafond limite la consigne demandée ; il ne garantit ni l'atteinte du taux d'humidité souhaité ni une température ambiante maximale sans dépassement.

### Interaction avec Tempo et EcoWatt

- La correction Auto-Tempo réduit désormais le **plafond de température** utilisé par le pilotage humidité en Hors-gel.
- La correction EcoWatt s'applique ensuite à ce plafond, sans double soustraction sur la consigne calculée et sans descendre sous le minimum Hors-gel.
- Le libellé « Ne pas dépasser » indique dynamiquement les corrections actives et leurs montants, y compris lorsque Tempo et EcoWatt agissent simultanément.
- Les changements d'activation, de signal et de durée maximale sont répercutés dans les calculs et les diagnostics.

### Effacement réseau EcoWatt RTE

- Ajout d'un **blueprint EcoWatt séparé**, avec activation générale et activation par pièce.
- Exploitation du signal courant fourni par **MyEcoWatt by RTE** : signal Vert, absence de signal, Orange ou Rouge. Le signal Vert est distingué de l'absence de signal.
- Réductions de consigne configurables par pièce, par pas de **0,5 °C** : **−1 °C en Orange** et **−2 °C en Rouge** à l'initialisation.
- Limite de durée facultative pour chaque couleur : **1 h en Orange** et **2 h en Rouge** initialement. Une montée Orange → Rouge ouvre la durée propre au Rouge.
- Mémorisation des échéances : un retour Rouge → Orange conserve l'échéance Orange déjà engagée ; un redémarrage, minuit ou une désactivation/réactivation ne réinitialisent pas les durées.
- Calcul de la consigne après Tempo puis après EcoWatt ; retour aux corrections applicables à la fin de l'épisode ou de la durée autorisée.
- Ajout d'un mode de test avec un sélecteur unique : Auto, signal Vert manuel, absence de signal manuelle, signal Orange manuel ou signal Rouge manuel.
- Possibilité d'inclure ou non les notifications dans un test. Les notifications réelles et forcées passent par **la même chaîne d'envoi** ; le vrai signal RTE reste consultable séparément.
- En test sans notifications forcées, les notifications liées au vrai signal restent suivies. Les mémoires des épisodes réels et des essais sont séparées.
- Comparaison des valeurs reçues et effectives sur le dashboard. Le redémarrage remet le test en Auto et désactive l'envoi de notifications de test.

Le forçage manuel teste réellement la chaîne de chauffage ; il ne s'agit pas d'une simple simulation graphique.

### Boost et priorités

- **Boost prioritaire sur les réductions Tempo, Absence Auto et EcoWatt**, puis reprise des corrections applicables à sa fin.
- Les durées d'effacement EcoWatt déjà engagées ne sont pas renouvelées par un Boost.
- Correction de cas où l'activation du Boost ne se traduisait pas par le passage effectif au mode Manuel et à sa consigne ; correction du raccordement Boost de Cuisine.
- Renforcement de l'action mobile « Arrêter » et du contrôle des actions rattachées à un ancien épisode de Boost.
- Préservation des protections existantes, notamment la suspension de chauffe liée aux ouvertures : la priorité Boost concerne les réductions automatiques, pas ces protections.

### Notifications et sources de température extérieure

- Consolidation du transport des notifications pour **Android et iOS/iPadOS**, avec gestion commune des destinataires, des identifiants de message, des durées de validité et des demandes d'effacement.
- Ciblage des téléphones **et tablettes** rattachés aux personnes concernées. Le filtre « Appareils présents » suit la **présence de la personne**, sans géolocaliser séparément chacun de ses appareils : lorsqu'elle est présente, tous les appareils inscrits dans son groupe sont destinataires.
- Réduction des effets des messages retardés ou périmés : contrôle de l'état courant, traitement des actions obsolètes, priorités et expirations de transport, nettoyage périodique et exploitation des reçus Android lorsque disponibles.
- Chaîne de secours de température extérieure : **ressenti OpenWeatherMap → ressenti Météo-France → sonde extérieure locale → valeur fixe de secours**. Le secours fixe de la configuration de référence est de **0 °C**.
- Réutilisation du mécanisme commun pour les notifications d'indisponibilité et de retour des sources de température extérieure.
- Correction du format de l'attribut template contenant le registre des destinataires.

La réception et le retrait effectifs dépendent de l'application Companion, de la connexion et du système mobile. iOS ne propose pas la même notification non balayable qu'Android ; aucune garantie de livraison instantanée ou d'effacement immédiat n'est ajoutée.

### Notifications de couleur Tempo

- Vérification de la **date du jour annoncé** : après minuit, « Demain » repasse à Inconnu lorsque la nouvelle information n'est pas encore disponible. Cela évite de conserver la couleur de la veille jusqu'au prochain rafraîchissement de la source, comportement observé auparavant jusque vers **00 h 45**.
- Actualisation Tempo toutes les **30 minutes**.
- Notification non persistante à l'annonce de la couleur du lendemain, avec mémoire de déduplication.
- Activation générale puis réglages indépendants par personne : activation, choix **Toutes les couleurs / Blanc et Rouge / Rouge uniquement**, et envoi à tous ses appareils ou seulement lorsqu'elle est présente.
- Migration des préférences antérieures et présentation dans un tiroir de paramètres, avec encadré par personne, sélections exclusives de dimensions égales et réglages masqués lorsque la personne est désactivée.
- Titre et séparateur des paramètres affichés ensemble selon l'activation des notifications.

### Notifications EcoWatt

- Réglages par personne : activation, autorisation distincte des signaux Vert, Orange et Rouge, et filtre de présence.
- Notifications maintenues pendant l'épisode applicable, avec demande de retrait à sa fin, à son remplacement ou lorsque les préférences ne permettent plus l'envoi.
- Action **« Effacer la notification »**, qui acquitte l'épisode pour la personne et évite sa réapparition au contrôle suivant.
- Même titre, contenu, actions et transport pour un signal réel et un signal forcé avec notifications activées.

### Ouvertures et suspension du chauffage

- Ajout de bulles sur l'accueil pour les ouvertures laissées ouvertes alors qu'au moins un chauffage associé est dans un mode autre qu'Arrêt.
- Une seule bulle et une seule alerte par **contact physique**, même lorsqu'il protège plusieurs pièces ; la porte commune Atelier/Garçonnière ne produit plus deux alertes.
- Suivi global des ouvertures avec un compteur disponible dans `sensor.chauffage_ouvertures` : nombre de contacts ouverts associés à un chauffage actif. Le dashboard livré affiche les **bulles des trois contacts configurés**, pas une bulle unique portant ce total ; cette présentation globale reste une extension possible.
- Fond adapté au thème clair ou sombre et contour orange, puis rouge après une minute ; nuances et icônes distinctes pour portes et fenêtres.
- Affichage du nom de la pièce, puis « Porte/Fenêtre - durée ». La durée est rafraîchie toutes les **10 secondes**, avec apparition et disparition sur changement d'état.
- Notification après au moins une minute d'ouverture et confirmation de la suspension par les états de chauffage suivis dans HA ; demande d'effacement à la fermeture ou à l'arrêt de tous les chauffages associés.
- Registre commun et définitions par pièce pour faciliter l'ajout de contacts.

### Dashboard et cartes de chauffage

- Déploiement des commandes Hors-gel/humidité dans les cartes simples et avancées, avec affichage conditionnel des réglages et de l'humidité actuelle.
- Indicateurs de consigne en violet/fuchsia lors d'une correction humidité, fuchsia plus vif lorsque le plafond limite la demande, et bleu de repli selon l'état du calcul. Couleurs de l'humidité actuelle harmonisées avec le tableau de l'accueil.
- Harmonisation des alignements, bordures et espacements ; cadres de réglages plus compacts, graphiques non rognés et espacement des programmations rétabli.
- Ouverture de la carte d'une pièce dans une **fenêtre Browser Mod** depuis son icône radiateur ; navigation entre Simple, Avancé et Prog, accès aux pages complètes par appui long et passage à la pièce précédente/suivante.
- Icône radiateur discrète lorsque la pièce est à l'arrêt.
- Graphiques de diagnostic **24 h et 6 h** utilisant la **consigne finale utilisée par la régulation**, après les corrections applicables, au lieu de la seule consigne de base.
- Cadres Tempo et EcoWatt séparés dans leur tiroir commun, lignes d'information homogènes et indication des consignes avant/après correction.
- Priorité visuelle EcoWatt sur Tempo lorsque la correction EcoWatt est activée ; retour aux indicateurs Tempo lorsqu'elle est désactivée globalement ou pour la pièce. Les indicateurs Tempo tiennent aussi compte de leur activation.
- Bloc EcoWatt d'accueil avec signal effectif, fond orange/rouge atténué, période courante et tiroir « Prochaines plages de tension ».
- Rétablissement de la liste des pièces Absence Auto ; présence de l'occupant principal, icônes dynamiques et **quatre colonnes fixes** dans le détail des consignes et états.
- Titre de prévisions Météo-France clarifié et conservation des retouches propres au dashboard fourni.

### Consommation et coût du chauffage

- Ajout du total estimé des radiateurs pour la journée, ventilé en **heures creuses, heures pleines et total**, avec le coût correspondant à chaque ligne.
- Intégration du coût selon les tarifs Tempo applicables au fil du temps ; le total de la journée n'est pas recalculé rétroactivement au seul tarif courant.
- Ajout de « Chauffage puissance instantanée », calculé comme la somme des **puissances nominales × demandes TPI / 100**, avec contribution nulle d'une pièce à l'arrêt.
- Accès à l'historique HA par clic sur la valeur en watts.
- Maintien de la distinction entre la puissance moyenne demandée par le TPI et l'estimation des kWh/coûts fondée sur les commandes ON/OFF.
- Signalement d'une estimation partielle lorsque les données disponibles ne couvrent pas toute la période.

Ces valeurs sont des estimations de chauffage, pas des mesures électriques individuelles Linky. Les radiateurs RF sans retour d'état restent estimés à partir des commandes connues.

### Factorisation et maintenabilité

- Généralisation de **Decluttering Card** après le pilote Voitures : cartes simples, avancées, composants de diagnostic et fenêtres Prog partagent leurs modèles.
- Conservation des entités, sondes partagées, spécificités RF, filtres Scheduler, batteries, actions et styles propres aux pièces.
- Pour le dashboard de référence : **17 modèles**, **157 appels externes**, couverture de **14 pièces**, dont les deux pièces préparées pour un équipement ultérieur.
- Passage de **86 207 à 28 821 lignes**, et de **4 021 387 à 1 136 395 octets**, soit environ **72 % de réduction de taille du YAML**.
- Comparaison automatique de la configuration développée par Decluttering avec la configuration source : entités, actions, textes, styles et expressions conservés.
- Documentation bilingue et prérequis actualisés avec la terminologie **Marketplace** de Home Assistant 2026.11.

La factorisation facilite la maintenance et réduit le fichier stocké. Elle ne constitue pas une accélération mesurée du rendu : les cartes doivent toujours être développées et affichées dans le navigateur.

### Repères des propositions locales

Les numéros ci-dessous retracent la construction de v1.50 ; ce ne sont pas vingt versions GitHub supplémentaires à installer successivement depuis une configuration complète à jour.

| Repère | Évolution principale |
|---|---|
| Avant MELL-001 | Pilotage humidité, helpers, contrôles TPI, cartes conditionnelles, fenêtres de pièces, ouvertures et premiers correctifs de notifications. |
| MELL-001 | Boost 1.18, ressenti Météo-France en secours et correction du registre de notifications. |
| MELL-002 | Plafond humidité sensible à Auto-Tempo et libellé dynamique. |
| MELL-003 | Raccordement humidité des onze autres pièces déjà équipées, en complément de Voitures. |
| MELL-004 | Validation de la date Tempo « Demain » après minuit. |
| MELL-005 | Notifications Tempo et transport commun. |
| MELL-006 | Expérimentation de suivi direct des réceptions Zigbee, **non retenue**. |
| MELL-007 | Solution conservée : température 12 h / humidité 24 h, sans composant Zigbee supplémentaire. |
| MELL-008 | Tempo toutes les 30 minutes et préférences de notification par personne. |
| MELL-009 | Encadrés personnels et choix de dimensions égales. |
| MELL-010 | Visibilité cohérente du séparateur et du titre des paramètres. |
| MELL-011 | EcoWatt : réductions, durées, notifications et dashboard. |
| MELL-012 | Priorité Boost et reprise des corrections. |
| MELL-013 | Tests manuels EcoWatt et comparaison réel/effectif. |
| MELL-014 | Plafond humidité EcoWatt et notifications persistantes communes aux signaux réels/forcés. |
| MELL-015 | Calendrier repliable et affichage EcoWatt corrigé. |
| MELL-016 | Liste Absence Auto, colonnes fixes et sous-titres EcoWatt. |
| MELL-017 | Pilote Voitures factorisé, indicateurs selon activation et compteurs HC/HP/coûts. |
| MELL-018 | Puissance proportionnelle à la demande TPI et accès à son historique. |
| MELL-019 | Alignement du bloc Radiateurs et titre météo. |
| MELL-020 | Généralisation de la factorisation à toutes les cartes de chauffage. |

### Portée et points restant ouverts

- Le suivi d'accusé de réception des commandes de relais a été étudié, mais **n'est pas ajouté** par cette version. Les commandes RF Delta Dore X2D sans retour d'état n'acquièrent pas de confirmation physique.
- Le délestage local sur seuil de puissance Linky et la répartition des commandes entre plusieurs radiateurs restent distincts de l'effacement national EcoWatt et ne sont pas ajoutés ici.
- Les variantes et réglages propres au logement restent à adapter lors d'un déploiement ailleurs. Les contrôles automatisés ne remplacent pas la vérification des équipements et des notifications sur les appareils réellement utilisés.

Pour les prérequis et la mise en place, consulter le [README français](README-fr.md).
