[English](Actions) · [Deutsch](de-Aktionen) · **Français** · [Italiano](it-Azioni) <!-- languages -->

# Actions

Toutes les actions de l'intégration, avec leurs champs. Utilisez-les dans **Outils de développement → Actions**, dans les scripts et dans les automatisations. Les cibles peuvent être des entités, des appareils ou des pièces ; seuls les lumières et les stores zeptrionAir sont utilisés.

| Action | Cibles | Résumé |
|---|---|---|
| [`zeptrionair.store_scene`](#enregistrer-une-scène) | lumières, stores | enregistrer l'état actuel comme scène 1–4 |
| [`zeptrionair.recall_scene`](#rappeler-une-scène) | lumières, stores | rappeler la scène 1–4 |
| [`zeptrionair.move_step`](#déplacer-un-store-dun-pas) | stores | déplacer un store pendant un court instant |
| [`zeptrionair.calibrate`](#calibrer-le-store) | stores | mesurer les durées de course |
| [`zeptrionair.write_name`](#écrire-le-nom-dans-le-zapp) | lumières, stores | écrire le nom et le groupe dans le zApp |
| [`zeptrionair.program_smartbutton`](#programmer-une-touche-smart) | un zApp | programmer une touche Smart |

## Enregistrer une scène

`zeptrionair.store_scene` enregistre l'état actuel dans le zApp comme scène 1–4, comme en maintenant une touche de scène au mur. Le contenu précédent de cette scène est remplacé. Pour les stores à lamelles, voir [Enregistrer les scènes depuis le haut](fr-Scenes#enregistrer-les-scènes-depuis-le-haut).

| Champ | Obligatoire | Description |
|---|---|---|
| `scene` | oui | numéro de scène 1–4 |

```yaml
action: zeptrionair.store_scene
target:
  entity_id: cover.office_shade
data:
  scene: 1
```

## Rappeler une scène

`zeptrionair.recall_scene` rappelle la scène 1–4 enregistrée dans le zApp. Voir [Scènes](fr-Scenes).

| Champ | Obligatoire | Description |
|---|---|---|
| `scene` | oui | numéro de scène 1–4 |

```yaml
action: zeptrionair.recall_scene
target:
  area_id: office
data:
  scene: 2
```

## Déplacer un store d'un pas

`zeptrionair.move_step` déplace un store pendant un court instant, par exemple pour orienter les lamelles d'un store à lamelles.

| Champ | Obligatoire | Description |
|---|---|---|
| `direction` | oui | `up` ou `down` |
| `duration` | non | millisecondes, 100–32000. Par défaut : l'option *Durée d'un pas* du store (250 ms) |

```yaml
action: zeptrionair.move_step
target:
  entity_id: cover.office_blinds
data:
  direction: down
  duration: 600
```

## Calibrer le store

`zeptrionair.calibrate` mesure les deux durées de course, comme le bouton *Calibrer* : montée complète, descente et montée, puis retour à la position précédente. Arrêter le store ou inverser son sens interrompt sans modification. Une notification affiche le résultat. Aucun champ. Voir [Stores](fr-Stores#1-calibrer-recommandé).

```yaml
action: zeptrionair.calibrate
target:
  entity_id: cover.office_shade
```

L'action rend la main immédiatement ; la calibration se déroule en arrière-plan. Un store en mouvement, ou déjà en cours de calibration ou d'enregistrement d'une scène, répond par une erreur.

## Écrire le nom dans le zApp

`zeptrionair.write_name` écrit un nom et un groupe (pièce) dans le zApp, pour que l'app Feller zeptrion affiche les mêmes noms que Home Assistant.

| Champ | Obligatoire | Description |
|---|---|---|
| `name` | non | nom à écrire. Par défaut : le nom de l'appareil du canal dans Home Assistant |
| `group` | non | groupe (pièce) à écrire. Par défaut : la pièce de l'appareil |

Chacun fait au plus 32 octets ; les textes plus longs sont tronqués. Les lettres accentuées occupent 2 octets.

```yaml
action: zeptrionair.write_name
target:
  entity_id: cover.office_shade
```

## Programmer une touche Smart

`zeptrionair.program_smartbutton` programme une touche Smart d'un zApp. **Le programme précédent de la touche est remplacé et ne peut pas être relu.** Voir [Touches Smart](fr-Smartbuttons) pour la procédure.

| Champ | Obligatoire | Description |
|---|---|---|
| `device_id` | oui | le zApp (appareil hub) dont la touche Smart est programmée |
| `commands` | non* | liste de `{entity_id, command}` pour les lumières et les stores de n'importe quel zApp. Commandes : `on`, `off`, `toggle`, `stop`, `open`, `close`, `recall_s1`–`recall_s4`, `dim_up`, `dim_down`, `move_open`, `move_close` et les commandes temporisées comme `move_close_5000` |
| `requests` | non* | requêtes brutes au format Feller (`req`, `loc`, `pth`, `bdy`, `typ`, `hdr`, `prt`) |
| `wait` | non | secondes pour appuyer sur la touche Smart, 10–120 (par défaut 60) |

\* Au moins une commande ou une requête. Le programme complet fait au plus 730 octets.

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
```

## Actions standard

Les actions habituelles de Home Assistant fonctionnent aussi : `light.turn_on` / `turn_off` / `toggle` (avec `brightness` pour les variateurs), `cover.open_cover` / `close_cover` / `stop_cover` / `set_cover_position`, et les actions d'orientation pour les stores avec une [durée d'orientation](fr-Lamelles).
