<!-- languages --> [English](Options) · [Deutsch](de-Optionen) · **Français** · [Italiano](it-Opzioni)

# Options

Les stores et les variateurs ont des réglages par canal : **Paramètres → Appareils et services → Feller zeptrionAir → Configurer** sur l'entrée du zApp, puis choisissez le canal. Les modifications s'appliquent immédiatement, sans rechargement.

Les lumières marche/arrêt n'ont pas de réglages. Un zApp sans store ni variateur répond *Cet appareil n'a pas de store ni de variateur à configurer.*

## Stores

| Réglage | Par défaut | Plage | Signification |
|---|---|---|---|
| **Estimer la position** | désactivé, activé dès que les deux durées sont mesurées | activé/désactivé | afficher une position estimée et permettre *régler la position*. Voir [Stores](fr-Stores#estimation-de-la-position) |
| **Apprendre les durées de course** | activé | activé/désactivé | mesurer les durées de course lors de courses complètes entre les fins de course que personne n'a arrêtées |
| **Durée de montée** | 30 s | 1–300 s | secondes de complètement fermé à complètement ouvert |
| **Durée de descente** | 30 s | 1–300 s | secondes de complètement ouvert à complètement fermé |
| **Durée d'orientation des lamelles** | 0 s (pas de lamelles) | 0–10 s | secondes nécessaires aux lamelles d'un store pour s'orienter complètement. Voir [Lamelles](fr-Lamelles) |
| **Durée d'un pas** | 250 ms | 100–32000 ms | durée pendant laquelle *Pas vers le haut* / *Pas vers le bas* et `move_step` déplacent le store |

**Interaction des réglages :**
- *Calibrer* et *Apprendre les durées de course* écrivent les durées mesurées dans *Durée de montée/descente*. Vous les voyez la prochaine fois que vous ouvrez les réglages.
- *Calibrer* active toujours *Estimer la position*.
- L'apprentissage n'active l'estimation que si vous n'avez pas enregistré les réglages avec *Estimer la position* désactivé. Si c'est le cas, activez-la vous-même.
- Avec *Apprendre les durées de course* activé, une durée que vous avez saisie est remplacée par la prochaine durée mesurée. Désactivez l'apprentissage pour conserver vos propres durées.

## Variateurs

| Réglage | Par défaut | Plage | Signification |
|---|---|---|---|
| **Durée de variation complète** | 3400 ms | 500–32000 ms | millisecondes pour passer de 0 % à 100 %, utilisées pour atteindre une luminosité demandée. Voir [Lumières et variateurs](fr-Lumieres-et-variateurs#variateurs) |
