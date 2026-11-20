[English](Installation) · [Deutsch](de-Installation) · [Français](fr-Installation) · **Italiano** <!-- languages -->

# Installazione

Richiede Home Assistant **2025.2** o successivo.

## Marketplace o HACS (consigliato)

L'integrazione si trova nei repository predefiniti di HACS.

1. Aprire **Impostazioni → Marketplace** (Home Assistant 2026.11 e successivi) oppure **HACS** (versioni precedenti).
2. Cercare **Feller zeptrionAir** e scaricarla.
3. Riavviare Home Assistant.
4. Proseguire con la [Configurazione](it-Configurazione).

Se la ricerca non la trova, aggiungerla come repository personalizzato: menu **⋮ → Custom repositories**, inserire `https://github.com/diaznet/ha-zeptrionair`, scegliere il tipo **Integration**, poi proseguire con il passo 2.

## Installazione manuale

1. Scaricare `zeptrionair.zip` dalla [versione più recente](https://github.com/diaznet/ha-zeptrionair/releases/latest).
2. Decomprimerlo in `config/custom_components/zeptrionair/`, in modo che `manifest.json` si trovi in quella cartella.
3. Riavviare Home Assistant.

## Aggiornamento

- **Marketplace / HACS:** un aggiornamento compare sotto **Impostazioni → Aggiornamenti**. Installarlo e riavviare Home Assistant.
- **Manuale:** sostituire la cartella `custom_components/zeptrionair` con la nuova versione e riavviare.

Leggere il [registro delle modifiche](https://github.com/diaznet/ha-zeptrionair/blob/main/CHANGELOG.md) prima dell'aggiornamento. Le impostazioni, i tempi di corsa appresi e le scene memorizzate vengono mantenuti.

## Rimozione

1. **Impostazioni → Dispositivi e servizi → Feller zeptrionAir**: eliminare ogni voce zApp.
2. Rimuovere l'integrazione nel Marketplace / in HACS, oppure eliminare `custom_components/zeptrionair`.
3. Riavviare Home Assistant.

Gli zApp continuano a funzionare come prima: le loro scene, i nomi e i programmi dei tasti Smart sono memorizzati nei dispositivi stessi.
