[English](FAQ) · [Deutsch](de-FAQ) · **Français** · [Italiano](it-FAQ) <!-- languages -->

# FAQ

## A-t-elle besoin du cloud ou de l'app Feller ?

Non. Tout est local, entre Home Assistant et les zApps. L'app Feller zeptrion continue de fonctionner en parallèle.

## À quelle vitesse les mises à jour arrivent-elles ?

Un appui sur une touche ou un changement d'état apparaît en une fraction de seconde : le zApp transmet chaque changement. Par sécurité, l'intégration lit aussi les états toutes les 5 minutes (toutes les 30 secondes pour les zApps sans connexion WebSocket).

## Pourquoi mon store n'affiche-t-il pas de position ?

Le zApp signale uniquement *moteur en marche* ou *arrêté*. La position est estimée à partir des durées de course. Appuyez une fois sur **Calibrer**, voir [Stores](fr-Stores#estimation-de-la-position).

## Pourquoi mon store est-il d'abord monté lorsque j'ai rappelé une scène ?

C'est ainsi que le zApp rejoue les scènes des stores : il se rend à la fin de course depuis laquelle la scène a été enregistrée, puis revient. Voir [Scènes sur les stores](fr-Scenes#scènes-sur-les-stores).

## Puis-je déplacer un store depuis Home Assistant pendant que quelqu'un utilise la touche murale ?

Oui. La dernière commande l'emporte, comme avec deux touches murales. Home Assistant suit ce que fait le moteur.

## Puis-je utiliser les touches pour autre chose dans Home Assistant ?

Oui, chaque touche et chaque touche Smart possède une entité événement. La touche continue de faire son travail dans le zApp. Voir [Touches, événements et LED](fr-Touches-evenements-et-LED).

## Une touche Smart programmée a-t-elle besoin de Home Assistant ?

Non. Une fois programmée, elle envoie ses commandes directement aux zApps. Voir [Touches Smart](fr-Smartbuttons).

## Pourquoi Home Assistant ne peut-il pas lire la luminosité du variateur ?

Le zApp signale un variateur uniquement comme allumé ou éteint. Home Assistant mémorise la luminosité qu'il a réglée. Voir [Lumières et variateurs](fr-Lumieres-et-variateurs#variateurs).

## Mes données sont-elles envoyées quelque part ?

Non. Le téléchargement des diagnostics, que vous créez vous-même pour un rapport de bogue, ne contient ni l'hôte, ni le numéro de série, ni l'adresse MAC, ni les noms.

## Quels zApps sont pris en charge ?

Voir [Matériel pris en charge](fr-Accueil#matériel-pris-en-charge). Le matériel non testé est le bienvenu : merci d'indiquer comment il fonctionne.
