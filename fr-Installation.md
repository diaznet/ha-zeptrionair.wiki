[English](Installation) · [Deutsch](de-Installation) · **Français** · [Italiano](it-Installazione) <!-- languages -->

# Installation

Nécessite Home Assistant **2025.2** ou plus récent.

## Marketplace ou HACS (recommandé)

L'intégration fait partie des dépôts par défaut de HACS.

1. Ouvrez **Paramètres → Marketplace** (Home Assistant 2026.11 et plus récent) ou **HACS** (versions plus anciennes).
2. Recherchez **Feller zeptrionAir** et téléchargez-la.
3. Redémarrez Home Assistant.
4. Continuez avec la [Configuration](fr-Configuration).

Si la recherche ne la trouve pas, ajoutez-la comme dépôt personnalisé : menu **⋮ → Dépôts personnalisés**, saisissez `https://github.com/diaznet/ha-zeptrionair`, choisissez le type **Intégration**, puis continuez à l'étape 2.

## Installation manuelle

1. Téléchargez `zeptrionair.zip` depuis la [dernière version](https://github.com/diaznet/ha-zeptrionair/releases/latest).
2. Décompressez-le dans `config/custom_components/zeptrionair/`, de sorte que `manifest.json` se trouve dans ce dossier.
3. Redémarrez Home Assistant.

## Mise à jour

- **Marketplace / HACS :** une mise à jour apparaît sous **Paramètres → Mises à jour**. Installez-la et redémarrez Home Assistant.
- **Manuelle :** remplacez le dossier `custom_components/zeptrionair` par la nouvelle version et redémarrez.

Lisez le [journal des modifications](https://github.com/diaznet/ha-zeptrionair/blob/main/CHANGELOG.md) avant la mise à jour. Vos réglages, les durées de course apprises et les scènes mémorisées sont conservés.

## Suppression

1. **Paramètres → Appareils et services → Feller zeptrionAir** : supprimez chaque entrée zApp.
2. Supprimez l'intégration dans le Marketplace / HACS, ou supprimez `custom_components/zeptrionair`.
3. Redémarrez Home Assistant.

Les zApps continuent de fonctionner comme avant : leurs scènes, leurs noms et les programmes de leurs touches Smart sont enregistrés dans les appareils eux-mêmes.
