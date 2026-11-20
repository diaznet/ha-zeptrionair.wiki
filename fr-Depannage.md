[English](Troubleshooting) · [Deutsch](de-Fehlerbehebung) · **Français** · [Italiano](it-Risoluzione-dei-problemi) <!-- languages -->

# Dépannage

## Un zApp n'est pas détecté

- La détection utilise mDNS, qui ne traverse pas toujours les réseaux Wi-Fi, les VLAN ou les réseaux invités. Ajoutez le zApp manuellement par son adresse IP (voir [Configuration](fr-Configuration#ajouter-un-zapp)).
- Trouvez l'adresse IP dans la liste des clients de votre routeur ; les zApps sont généralement nommés `zapp-` suivi de leur numéro de série.
- Attribuez à chaque zApp une adresse IP fixe (réservation DHCP).

## *Impossible de se connecter à un appareil zeptrionAir à cette adresse*

- Vérifiez que Home Assistant et le zApp sont sur le même réseau, ou que votre pare-feu autorise HTTP (port 80) de Home Assistant vers le zApp.
- Ouvrez `http://<address>/zrap/id` dans un navigateur sur le même réseau : un zApp répond par un court document XML.
- Si le zApp ne répond pas du tout, coupez brièvement son alimentation (le disjoncteur). Il ne peut pas être redémarré à distance.

## Les entités sont indisponibles

L'intégration maintient une connexion en direct avec chaque zApp. Lorsqu'elle est interrompue, les entités restent disponibles pendant **60 secondes** et se rétablissent d'elles-mêmes lorsque le zApp est de retour. Elles ne deviennent indisponibles qu'après une coupure plus longue.

- Vérifiez le signal Wi-Fi du zApp (le capteur *Signal Wi-Fi*, voir ci-dessous) et les compteurs *Coupures courtes* / *Coupures longues*.
- Appuyez sur **Reconnecter** (voir ci-dessous).
- Si l'adresse du zApp a changé, voir [Modifier l'adresse](fr-Configuration#modifier-ladresse).

## Reconnecter

Le bouton **Reconnecter** de l'appareil zApp recharge ce zApp dans Home Assistant : nouvelle connexion, états actualisés, mêmes entités. Il reste utilisable tant que le zApp est indisponible. Il ne redémarre pas le zApp lui-même.

## Capteurs de diagnostic

Ces capteurs sont désactivés par défaut ; activez-les sur la page de l'appareil zApp (voir [Configuration](fr-Configuration#appareils-et-entités)).

| Capteur | Signification |
|---|---|
| *Signal Wi-Fi* | intensité du signal en dBm |
| *Température de l'appareil* | température à l'intérieur du zApp |
| *Connexions* | nombre de fois où la connexion en direct a été établie depuis le chargement du zApp (démarrage de Home Assistant, rechargement ou *Reconnecter*) |
| *Coupures courtes* | interruptions de connexion rétablies en moins de 60 s (les entités sont restées disponibles) |
| *Coupures longues* | interruptions de connexion qui ont duré plus longtemps |

De nombreuses coupures courtes indiquent un signal Wi-Fi faible.

## Stores

| Symptôme | Cause et solution |
|---|---|
| État *inconnu* | Le sens d'une course n'a pas pu être déterminé (p. ex. une scène ou une touche Smart d'un autre zApp, alors que le store n'était pas à une fin de course). Ouvrez ou fermez complètement le store une fois. |
| Pas de position, *régler la position* absent | L'estimation de la position est désactivée. [Calibrez](fr-Stores#1-calibrer-recommandé) le store. |
| *La position actuelle est inconnue* | Ouvrez ou fermez complètement le store une fois, puis réglez à nouveau la position. |
| La position dérive | Calibrez à nouveau. Chaque course complète jusqu'à une fin de course corrige la position. |
| *… : la séquence a été interrompue. Rien n'a été modifié.* | Le store a été arrêté ou son sens inversé pendant la calibration, ou il n'a pas démarré. Recommencez et laissez-le tranquille pendant trois courses complètes. |
| *… exécute déjà une calibration ou une séquence de scène* | Attendez la fin de la calibration ou de l'enregistrement de scène en cours. |

## Variateurs

Luminosité trop élevée ou trop faible : ajustez *Durée de variation complète* (voir [Options](fr-Options#variateurs)). Une luminosité modifiée au mur n'est pas vue (voir [Lumières et variateurs](fr-Lumieres-et-variateurs#variateurs)).

## Journalisation de débogage

Ajoutez ceci à `configuration.yaml` et redémarrez, ou activez la journalisation de débogage depuis la page de l'intégration (**⋮ → Activer la journalisation de débogage**) :

```yaml
logger:
  logs:
    custom_components.zeptrionair: debug
    zeptrionair_api: debug
```

## Tester un zApp sans Home Assistant

La bibliothèque [zeptrionair-api](https://github.com/diaznet/zeptrionair-api) dispose d'un outil en ligne de commande :

```bash
pip install "zeptrionair-api[cli]"
zeptrion info 192.168.1.50    # appareil, canaux, façade
zeptrion watch 192.168.1.50   # appuis sur les touches et changements de canal en direct
```

## Signaler un problème

[Ouvrez une issue](https://github.com/diaznet/ha-zeptrionair/issues) avec :

1. vos versions de Home Assistant et de l'intégration ;
2. un **téléchargement des diagnostics** : page de l'appareil zApp → **⋮ → Télécharger les diagnostics**. L'hôte, le numéro de série, l'adresse MAC, les noms et les groupes en sont retirés ;
3. un journal de débogage du problème, si possible.
