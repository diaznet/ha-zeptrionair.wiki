[English](Smartbuttons) · [Deutsch](de-Smartbuttons) · **Français** · [Italiano](it-Smartbutton) <!-- languages -->

# Touches Smart

Une **touche Smart** est une touche d'une Smartfront qui envoie des requêtes HTTP à d'autres zApps (ou à d'autres appareils) lorsqu'elle est pressée. Elle fonctionne directement entre les appareils, même lorsque Home Assistant est arrêté. L'intégration peut programmer les touches Smart, comme le fait l'app Feller zeptrion.

> **Pas encore vérifié sur du vrai matériel.** La programmation suit l'API documentée par Feller et est testée sur un appareil simulé. Les retours sont les bienvenus.

> ⚠️ **La programmation remplace le programme précédent de la touche.** Le zApp ne peut pas restituer l'ancien programme, il ne peut donc pas être rétabli. Ne programmez qu'une touche Smart que vous êtes prêt à écraser.

Chaque touche Smart dispose aussi d'une entité événement *Touche Smart N*, vous pouvez donc l'utiliser dans des automatisations sans la programmer du tout. Voir [Touches, événements et LED](fr-Touches-evenements-et-LED).

## Programmer une touche Smart

1. Appelez l'action [`zeptrionair.program_smartbutton`](fr-Actions#programmer-une-touche-smart) (**Outils de développement → Actions**, ou un script). Choisissez le **zApp** qui possède la touche Smart et indiquez la liste des commandes.
2. L'intégration vérifie d'abord le programme. Si quelque chose ne va pas (entité inconnue, commande invalide, trop long), elle s'arrête avec une erreur et rien ne clignote.
3. Une notification indique *Appuyez dans les 60 s sur la touche Smart qui clignote sur ….* Les touches Smart de ce zApp clignotent.
4. Appuyez sur la touche Smart à programmer.
5. Une notification confirme : *Touche Smart sur … programmée (N requête(s)).* Si aucune touche Smart n'a été pressée à temps, rien n'est modifié.

Le zApp que vous choisissez est l'**appareil zApp** (le hub), pas un appareil de canal. Sa façade doit prendre en charge les touches Smart ; sinon, l'action répond *La façade de ce zApp ne peut pas programmer de touches Smart.*

## Commandes

Chaque commande est une lumière ou un store de **n'importe quel** zApp dans Home Assistant, plus ce qu'il faut lui envoyer :

| Commande | Effet |
|---|---|
| `on`, `off`, `toggle` | commuter une lumière |
| `open`, `close`, `stop` | déplacer ou arrêter un store |
| `recall_s1` … `recall_s4` | rappeler une scène |
| `dim_up`, `dim_down` | faire varier un variateur |
| `move_open`, `move_close` | commencer à déplacer un store |
| `move_open_5000`, `move_close_5000` | déplacer un store pendant le nombre de millisecondes indiqué |

```yaml
action: zeptrionair.program_smartbutton
data:
  device_id: 0123456789abcdef0123456789abcdef  # le zApp avec la touche Smart
  commands:
    - entity_id: cover.office_shade
      command: recall_s1
    - entity_id: light.terrace
      command: toggle
  wait: 60
```

Pour trouver le `device_id` en mode YAML : sélectionnez d'abord le zApp dans l'éditeur visuel, puis passez en YAML.

## Requêtes brutes

Pour d'autres appareils, ajoutez des `requests` au format Feller. Chaque requête a les champs `req` (méthode), `loc` (hôte), `pth` (chemin) et, en option, `bdy` (corps), `typ` (type de contenu), `hdr` (en-têtes) et `prt` (port) :

```yaml
  requests:
    - req: GET
      loc: 192.168.1.20
      pth: /api/scene/1
```

## Limite de taille

Un zApp accepte au plus **730 octets** par programme de touche Smart. Environ 150 octets sont fixes. Chaque commande pour un zApp qui ne figure pas encore dans le programme ajoute environ 50 octets, et chaque commande supplémentaire pour le même zApp environ 25 octets. Il est donc possible de faire tenir environ 10 commandes pour 10 zApps différents, ou environ 20 pour des canaux du même zApp. L'intégration vérifie la taille avant que quoi que ce soit ne clignote : *Le programme fait N octets ; le zApp en accepte au plus 730. Utilisez moins de commandes.*
