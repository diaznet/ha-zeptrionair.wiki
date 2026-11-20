<!-- languages --> [English](Covers) · [Deutsch](de-Storen) · **Français** · [Italiano](it-Tapparelle)

# Stores

Les stores, stores à lamelles et stores bannes sont des entités store avec **ouvrir**, **fermer** et **arrêter**. Ils affichent *en ouverture* et *en fermeture* en direct, y compris lorsqu'ils sont actionnés depuis le mur.

## Ce que le zApp signale

Un zApp signale un store uniquement comme **moteur en marche** ou **moteur arrêté**, jamais une position ni un sens. Tout le reste est déduit par l'intégration :

- **Le sens** provient de la commande envoyée par Home Assistant, ou de la touche murale qui a été pressée (l'intégration connaît la disposition des touches de la Smartfront).
- **Ouvert ou fermé** provient des fins de course (voir ci-dessous).
- **La position** provient des durées de course (voir [Estimation de la position](#estimation-de-la-position)).

## Ouvert et fermé sans aucune configuration

Le zApp coupe le moteur lorsque le store atteint une fin de course. Une course que personne n'a arrêtée (pas de commande d'arrêt, pas d'appui sur une touche, pas de pas, pas de scène) s'est donc terminée à une fin de course :

- une montée que personne n'a arrêtée affiche **ouvert** ;
- une descente que personne n'a arrêtée affiche **fermé** ;
- une course arrêtée entre les deux affiche **ouvert** (partiellement ouvert).

Un store à une fin de course ne peut que s'en éloigner. Une course démarrée ailleurs, par exemple par une touche Smart d'un autre zApp, a donc tout de même un sens connu lorsque le store était à une fin de course. Sinon, le sens est inconnu et l'état devient *inconnu* jusqu'à la prochaine course complète.

**Les touches murales qui ne font bouger le store que tant qu'elles sont maintenues** sont prises en charge : relâcher la touche compte comme un arrêt du store.

## Estimation de la position

Avec l'estimation de la position activée, le store affiche une position (0 % fermé, 100 % ouvert) et accepte **régler la position**. La position est calculée à partir de la durée de fonctionnement du moteur et des deux durées de course : de complètement fermé à complètement ouvert (*montée*) et inversement (*descente*). Chaque course qui atteint une fin de course remet la position exactement à 0 % ou 100 %.

Il y a trois façons d'obtenir les durées de course :

### 1. Calibrer (recommandé)

Appuyez sur le bouton **Calibrer** du store, ou appelez l'action [`zeptrionair.calibrate`](fr-Actions#calibrer-le-store). Le store alors :

1. monte complètement ;
2. descend complètement (mesure la *descente*) ;
3. monte complètement (mesure la *montée*) ;
4. revient là où il était, si sa position était connue.

Une notification affiche le résultat, par exemple *Office Shade calibré : durée de montée 36.4 s, de descente 35.3 s.* L'estimation de la position s'active. La calibration dure environ trois courses complètes. **N'arrêtez pas le store pendant ce temps :** l'arrêter ou inverser son sens interrompt la calibration sans rien modifier.

### 2. Apprendre les durées de course (activé par défaut)

Avec *Apprendre les durées de course* activé, chaque course complète d'une fin de course à l'autre que personne n'a arrêtée met à jour la durée de ce sens. L'estimation de la position s'active d'elle-même dès que les deux durées sont connues, tant que vous n'avez pas enregistré les réglages du store avec *Estimer la position* désactivé. Il vous suffit d'ouvrir et de fermer complètement le store une fois chacun.

### 3. Les saisir

Mesurez une course complète dans chaque sens avec un chronomètre, saisissez les deux durées dans les [options](fr-Options#stores) et activez *Estimer la position*. Pour conserver vos durées, désactivez *Apprendre les durées de course* : sinon, la prochaine course complète les remplace par les durées mesurées.

## Régler la position

Avec une position connue, **régler la position** amène le store à cette position et l'arrête. Régler 0 % ou 100 % ferme ou ouvre simplement le store, de sorte qu'il s'arrête exactement à la fin de course.

Si la position est inconnue (par exemple juste après la configuration), Home Assistant répond *La position actuelle est inconnue. Ouvrez ou fermez d'abord complètement le store.* Ouvrez-le ou fermez-le une fois et réessayez.

## Boutons de pas

*Pas vers le haut* et *Pas vers le bas* font bouger le store pendant un court instant (l'option *Durée d'un pas*, par défaut 250 ms). Utilisez-les pour des réglages fins ou pour orienter les lamelles des stores sans [durée d'orientation](fr-Lamelles). L'action [`zeptrionair.move_step`](fr-Actions#déplacer-un-store-dun-pas) fait de même avec n'importe quelle durée.

## Précision

Avec des durées calibrées, l'estimation est précise à quelques pour cent près. Elle dérive lorsque le store est actionné par quelque chose que l'intégration ne peut pas interpréter. Chaque course complète jusqu'à une fin de course la corrige.

## Pages associées

- [Lamelles](fr-Lamelles) : commandes d'orientation pour les stores à lamelles.
- [Scènes](fr-Scenes) : comment les scènes des stores fonctionnent et sont suivies.
- [Options](fr-Options#stores) : tous les réglages des stores.
