[English](Scenes) · [Deutsch](de-Szenen) · **Français** · [Italiano](it-Scene) <!-- languages -->

# Scènes

Chaque canal d'un zApp conserve **4 scènes**. Elles sont enregistrées dans le zApp lui-même et sont les mêmes scènes que celles que vous enregistrez et rappelez avec les touches de scène au mur ou dans l'app Feller zeptrion.

## Rappeler et enregistrer

- **Boutons :** chaque canal dispose des boutons *Rappeler la scène 1–4* et *Enregistrer la scène 1–4*. Ils sont désactivés par défaut ; activez ceux dont vous avez besoin (voir [Configuration](fr-Configuration#appareils-et-entités)).
- **Actions :** [`zeptrionair.recall_scene`](fr-Actions#rappeler-une-scène) et [`zeptrionair.store_scene`](fr-Actions#enregistrer-une-scène), pour les lumières et les stores, également plusieurs à la fois.

**Enregistrer** sauvegarde l'état actuel comme cette scène, comme en maintenant une touche de scène au mur. Cela remplace ce qui était enregistré auparavant.

## Scènes sur les lumières

Une scène de lumière est allumée ou éteinte (et la luminosité pour les variateurs). La rappeler commute la lumière. Home Assistant mémorise la luminosité des scènes de variateur enregistrées via Home Assistant.

## Scènes sur les stores

Le zApp n'enregistre pas de position. Il enregistre **« la fin de course d'où venait le store, plus la durée de fonctionnement du moteur depuis celle-ci »**. Cela explique le comportement des rappels :

- **Rappel depuis cette fin de course :** une seule course, directement vers la scène.
- **Rappel depuis n'importe où ailleurs :** le zApp se rend d'abord à cette fin de course, fait une pause d'environ une demi-seconde, puis repart en sens inverse pendant la durée enregistrée.

Un rappel peut donc faire d'abord monter le store, puis le faire redescendre jusqu'à la scène. C'est normal.

### Enregistrer les scènes depuis le haut

Feller recommande d'enregistrer une scène de store à lamelles après l'avoir d'abord monté complètement, puis descendu à la hauteur voulue. La scène se termine alors par une descente, ce qui ferme aussi les lamelles de la même manière à chaque fois.

Lorsque vous enregistrez une scène via Home Assistant sur un store à lamelles dont la position est connue et qui venait en dernier du bas, l'intégration le fait pour vous : elle le monte complètement, le redescend à la même hauteur, puis enregistre la scène. Une notification affiche la progression.

### Suivi des rappels

Avec l'[estimation de la position](fr-Stores#estimation-de-la-position) activée :

- **Les scènes enregistrées via Home Assistant** sont mémorisées (attribut `scene_1` … `scene_4`, p. ex. `up + 13.9 s`). Leur rappel est suivi exactement, les deux courses, et le store s'arrête à la position enregistrée.
- **Les scènes rappelées ailleurs** (touche murale, app, autre zApp) sont suivies lorsque la première course peut être reconnue à sa durée (elle a atteint une fin de course). La deuxième course est ensuite suivie comme n'importe quelle autre course.
- **Les scènes enregistrées ailleurs** ne sont pas connues de Home Assistant. Leur rappel est suivi course par course ; si une course ne peut pas être interprétée, la position devient inconnue jusqu'à la prochaine course complète.

## Exemples

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

```yaml
action: zeptrionair.recall_scene
target:
  entity_id:
    - cover.office_shade
    - light.office_ceiling
data:
  scene: 2
```

Plus d'exemples dans [Exemples d'automatisations](fr-Exemples-d-automatisations).
