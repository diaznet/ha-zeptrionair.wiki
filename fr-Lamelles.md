<!-- languages --> [English](Slats) · [Deutsch](de-Lamellen) · **Français** · [Italiano](it-Lamelle)

# Lamelles

Les stores à lamelles orientent leurs lamelles avant de commencer à se déplacer : la première partie de chaque course après un changement de sens oriente les lamelles, puis le store se déplace. Avec une *Durée d'orientation des lamelles*, l'intégration dote le store de commandes d'**orientation** : ouvrir les lamelles, fermer les lamelles, arrêter et régler la position d'orientation (0 % fermé, 100 % ouvert).

## Mise en place

1. Déterminez la durée d'orientation : avec le store complètement remonté, appuyez brièvement sur *descendre* et observez les lamelles. La durée d'orientation est le temps dont les lamelles ont besoin pour s'orienter complètement, généralement entre 1 et 2 secondes. Vous pouvez aussi utiliser le bouton *Pas vers le bas* avec différentes valeurs de *Durée d'un pas* pour la trouver.
2. Saisissez-la comme **Durée d'orientation des lamelles** dans les [options](fr-Options#stores) du store. 0 signifie « pas de lamelles » (la valeur par défaut).
3. Calibrez à nouveau le store (voir [Stores](fr-Stores#1-calibrer-recommandé)), afin que les durées de course n'incluent pas l'orientation.

## Comportement

- L'orientation ne fait que tourner les lamelles. La position du store reste la même.
- Après une montée, les lamelles sont ouvertes (100 %). Après une descente, elles sont fermées (0 %).
- Si l'angle est inconnu, l'intégration suppose que les lamelles sont du côté opposé à la cible. *Ouvrir les lamelles* et *fermer les lamelles* se terminent alors toujours complètement ouvertes ou complètement fermées, et l'angle est connu à partir de là.
- Régler la position tient compte de l'orientation : une course qui change de sens oriente d'abord les lamelles, puis se déplace.

## Sans durée d'orientation

Utilisez les boutons *Pas vers le haut* / *Pas vers le bas* ou l'action [`zeptrionair.move_step`](fr-Actions#déplacer-un-store-dun-pas) pour orienter les lamelles par une courte marche du moteur.
