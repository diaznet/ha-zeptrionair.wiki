<!-- languages --> [English](Setup) · [Deutsch](de-Einrichtung) · **Français** · [Italiano](it-Configurazione)

# Configuration

## Ajouter un zApp

**Automatiquement :** les zApps de votre réseau sont détectés (mDNS `_zapp._tcp`, `_http._tcp` pour les firmwares plus anciens, et DHCP). Ils apparaissent sous **Paramètres → Appareils et services** comme *Découvert*. Cliquez sur **Ajouter** et confirmez.

**Manuellement :** **Paramètres → Appareils et services → Ajouter une intégration → Feller zeptrionAir**, puis saisissez le nom d'hôte ou l'adresse IP du zApp, par exemple `zapp-12345678` ou `192.168.1.50`.

Ajoutez chaque zApp une seule fois. Chaque zApp est une entrée distincte.

> **Astuce :** attribuez à chaque zApp une adresse IP fixe (une réservation DHCP dans votre routeur). La détection ne fonctionne pas toujours entre réseaux Wi-Fi ou VLAN, et certains zApps y répondent mal.

## Modifier l'adresse

Lorsqu'un zApp détecté reçoit une nouvelle adresse IP, l'intégration la met à jour d'elle-même. Pour la modifier à la main : **Paramètres → Appareils et services → Feller zeptrionAir**, menu **⋮** de l'entrée → **Reconfigurer**, puis saisissez la nouvelle adresse. L'adresse doit appartenir au même zApp.

## Appareils et entités

Chaque zApp devient un **appareil** (le hub). Chaque canal utilisé devient son propre appareil, nommé d'après le canal, avec la lumière ou le store comme entité principale. La pièce enregistrée dans le zApp (son *groupe*) est proposée comme pièce.

**Par zApp :**

| Entité | Activée par défaut | Page |
|---|---|---|
| Événements *Touche N* / *Touche Smart N* (avec une Smartfront) | oui | [Touches, événements et LED](fr-Touches-evenements-et-LED) |
| Lumières *LED N* et *Annuler le changement de LED* (avec une Smartfront) | non | [Touches, événements et LED](fr-Touches-evenements-et-LED#led-smartfront) |
| Bouton *Reconnecter* | oui | [Dépannage](fr-Depannage#reconnecter) |
| *Signal Wi-Fi*, *Température de l'appareil* | non | [Dépannage](fr-Depannage#capteurs-de-diagnostic) |
| *Connexions*, *Coupures courtes*, *Coupures longues* | non | [Dépannage](fr-Depannage#capteurs-de-diagnostic) |
| Luminosité ambiante, humidité (façades à capteurs uniquement, non testé) | oui | |

**Par canal :**

| Entité | Activée par défaut | Page |
|---|---|---|
| La lumière ou le store | oui | [Lumières et variateurs](fr-Lumieres-et-variateurs), [Stores](fr-Stores) |
| Boutons *Rappeler la scène 1–4*, *Enregistrer la scène 1–4* | non | [Scènes](fr-Scenes) |
| Boutons *Pas vers le haut*, *Pas vers le bas*, *Calibrer* (stores) | oui | [Stores](fr-Stores) |

Pour activer une entité désactivée par défaut : ouvrez la page de l'appareil, cliquez sur la ligne des entités masquées (*+N entities not shown*), sélectionnez l'entité, puis **⚙ → Activé**.

## ID d'entité

Home Assistant construit les ID d'entité à partir de la pièce et du nom du canal. Un canal « Kitchen Shade » dans la pièce « Kitchen » devient `cover.kitchen_kitchen_shade`. Vous pouvez renommer n'importe quel ID d'entité dans ses paramètres. Les exemples de ce wiki utilisent des ID courts comme `cover.office_shade`.

## Noms dans le zApp

Les noms des canaux et les groupes proviennent du zApp (définis avec l'app Feller zeptrion). Pour réécrire dans le zApp les noms que vous utilisez dans Home Assistant, utilisez l'action [`zeptrionair.write_name`](fr-Actions#écrire-le-nom-dans-le-zapp).

## Réglages

Les stores et les variateurs ont des réglages par canal : **Paramètres → Appareils et services → Feller zeptrionAir → Configurer**, puis choisissez un canal. Voir [Options](fr-Options).
