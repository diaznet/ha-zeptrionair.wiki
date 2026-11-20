[English](Home) · [Deutsch](de-Startseite) · **Français** · [Italiano](it-Home) <!-- languages -->

# Feller zeptrionAir pour Home Assistant

Une intégration personnalisée pour les interrupteurs Wi-Fi **Feller zeptrionAir** (zApp 3340-2-x et 3340-4-x). Elle fonctionne entièrement en local : pas de cloud, pas de compte. Les appuis sur les interrupteurs muraux apparaissent dans Home Assistant en une fraction de seconde, car le zApp transmet chaque changement.

**Ce que vous obtenez :**
- **Lumières :** canaux marche/arrêt et variateurs (expérimental).
- **Stores :** stores, stores à lamelles et stores bannes. *Ouvert/fermé* est détecté à partir des fins de course sans aucune configuration. La position est estimée à partir des durées de course, que l'intégration mesure pour vous. Les stores à lamelles disposent de commandes d'orientation des lamelles.
- **Scènes :** rappelez et enregistrez les 4 scènes de chaque canal. Les scènes rappelées au mur sont suivies.
- **Touches :** un événement pour chaque touche Smartfront et chaque touche Smart, pour vos automatisations.
- **Touches Smart :** programmez-les depuis Home Assistant. Elles fonctionnent ensuite sans Home Assistant.
- **LED Smartfront :** utilisez la LED derrière chaque touche comme petit voyant d'état.

## Documentation

| Page | À lire pour… |
|---|---|
| [Installation](fr-Installation) | installer, mettre à jour ou supprimer l'intégration |
| [Configuration](fr-Configuration) | ajouter vos zApps et comprendre les appareils et entités obtenus |
| [Lumières et variateurs](fr-Lumieres-et-variateurs) | commander les lumières marche/arrêt et les variateurs |
| [Stores](fr-Stores) | obtenir ouvert/fermé et les positions des stores, stores à lamelles et stores bannes |
| [Lamelles](fr-Lamelles) | orienter les lamelles d'un store |
| [Scènes](fr-Scenes) | enregistrer et rappeler les scènes conservées dans le zApp |
| [Touches, événements et LED](fr-Touches-evenements-et-LED) | réagir aux appuis sur les touches et utiliser les LED Smartfront |
| [Touches Smart](fr-Smartbuttons) | programmer une touche Smart depuis Home Assistant |
| [Actions](fr-Actions) | consulter chaque action et ses champs |
| [Exemples d'automatisations](fr-Exemples-d-automatisations) | copier des automatisations prêtes à l'emploi |
| [Options](fr-Options) | consulter chaque réglage et sa valeur par défaut |
| [Dépannage](fr-Depannage) | résoudre les problèmes de détection, de connexion ou de stores |
| [FAQ](fr-FAQ) | trouver des réponses rapides |

## Matériel pris en charge

| Matériel | Statut |
|---|---|
| 3340-2-B, firmware 01.08.28 : lumières marche/arrêt, stores et stores à lamelles, Smartfront | testé sur de vrais appareils |
| 3340-2-A, 3340-4-A/B, variateurs, stores bannes, façades à capteurs, firmware antérieur à 01.08 | devrait fonctionner, **non testé** |

Vous avez du matériel non testé ? Merci d'[ouvrir une issue](https://github.com/diaznet/ha-zeptrionair/issues) et de joindre un téléchargement des diagnostics (voir [Dépannage](fr-Depannage#signaler-un-problème)).

Nécessite Home Assistant **2025.2** ou plus récent. Non affilié à Feller AG ni approuvé par Feller AG.
