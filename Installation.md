<!-- languages --> **English** · [Deutsch](de-Installation) · [Français](fr-Installation) · [Italiano](it-Installazione)

# Installation

Requires Home Assistant **2025.2** or newer.

## Marketplace or HACS (recommended)

The integration is in the HACS default repositories.

1. Open **Settings → Marketplace** (Home Assistant 2026.11 and newer) or **HACS** (older versions).
2. Search for **Feller zeptrionAir** and download it.
3. Restart Home Assistant.
4. Continue with [Setup](Setup).

If the search doesn't find it, add it as a custom repository: menu **⋮ → Custom repositories**, enter `https://github.com/diaznet/ha-zeptrionair`, choose the type **Integration**, then continue with step 2.

## Manual installation

1. Download `zeptrionair.zip` from the [latest release](https://github.com/diaznet/ha-zeptrionair/releases/latest).
2. Unpack it into `config/custom_components/zeptrionair/`, so that `manifest.json` ends up in that folder.
3. Restart Home Assistant.

## Updating

- **Marketplace / HACS:** an update appears under **Settings → Updates**. Install it and restart Home Assistant.
- **Manual:** replace the `custom_components/zeptrionair` folder with the new release and restart.

Read the [changelog](https://github.com/diaznet/ha-zeptrionair/blob/main/CHANGELOG.md) before updating. Your settings, learned travel times and remembered scenes are kept.

## Removing

1. **Settings → Devices & services → Feller zeptrionAir**: delete each zApp entry.
2. Remove the integration in the Marketplace / HACS, or delete `custom_components/zeptrionair`.
3. Restart Home Assistant.

The zApps keep working as before: their scenes, names and Smartbutton programmes are stored on the devices themselves.
