[English](Lights-and-dimmers) · [Deutsch](de-Lichter-und-Dimmer) · **Français** · [Italiano](it-Luci-e-dimmer) <!-- languages -->

# Lumières et variateurs

## Lumières marche/arrêt

Chaque canal marche/arrêt est une entité lumière. L'allumer ou l'éteindre dans Home Assistant ou au mur met à jour l'état en une fraction de seconde.

## Variateurs

> **Expérimental :** les variateurs n'ont pas encore été testés sur du vrai matériel. Les retours des propriétaires de variateurs sont les bienvenus : merci d'[ouvrir une issue](https://github.com/diaznet/ha-zeptrionair/issues).

Les canaux de variateur sont des lumières avec une luminosité. Le zApp n'a pas de commande « régler la luminosité » et signale un variateur uniquement comme *allumé* ou *éteint*, quelle que soit sa luminosité. L'intégration fonctionne donc ainsi :

- **La luminosité est suivie par Home Assistant.** Il mémorise la luminosité qu'il a réglée, y compris après un redémarrage.
- **Une luminosité demandée est atteinte en variant pendant une durée calculée :** à partir de la luminosité connue lorsque la lumière est allumée, ou en allumant (100 %) puis en diminuant lorsqu'elle est éteinte.
- **Les changements faits au mur** ne sont vus que comme marche/arrêt. Après une variation au mur, la luminosité affichée est la dernière réglée dans Home Assistant.

La durée calculée provient du réglage *Durée de variation complète* : les millisecondes dont un variateur a besoin pour passer de 0 % à 100 % (par défaut 3400). Si les luminosités obtenues sont trop claires ou trop sombres, ajustez-le dans les [options](fr-Options#variateurs).

## Scènes et noms

Les lumières ont 4 scènes, comme les stores. Voir [Scènes](fr-Scenes). Leurs noms peuvent être écrits dans le zApp avec [`zeptrionair.write_name`](fr-Actions#écrire-le-nom-dans-le-zapp).
