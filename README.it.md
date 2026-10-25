# Homebrew Cask per SystemEQ for Mac

> 🇮🇹 Italiano | 🇬🇧 [English](README.md) | 🇺🇦 [Українська](README.ua.md)

Equalizzatore parametrico a livello di sistema per macOS 13+ — [repository principale](https://github.com/denzam/SystemEQ-for-Mac).

## Installazione

```bash
brew trust denzam/systemeq
brew install --cask denzam/systemeq/systemeq
```

Da Homebrew 6.0 i tap di terze parti devono essere resi attendibili in modo
esplicito, altrimenti l'installazione fallisce con `Refusing to load cask ...
from untrusted tap`. Il proprietario del tap non può farlo al posto tuo, quindi
è un comando da eseguire una volta per Mac. Su Homebrew 5 e precedenti il
comando non esiste: saltalo.

A partire dalla v1.4.6, le versioni ufficiali contengono un’app firmata Developer ID
e notarizzata da Apple; anche il DMG è firmato e notarizzato. Apri normalmente
l’app senza rimuovere la quarantena. Le versioni fino alla v1.4.4 inclusa usano
firme ad-hoc: per queste segui le istruzioni nelle relative note di rilascio.

## Aggiornamento

```bash
brew upgrade --cask systemeq
```

## Disinstallazione

```bash
brew uninstall --cask systemeq
```

La sezione `zap` del Cask pulisce anche Application Support, Preferences e Caches:

```bash
brew uninstall --cask --zap systemeq
```

## Risoluzione dei problemi

### `Error: Refusing to load cask ... from untrusted tap`

Homebrew 6.0 non carica i tap di terze parti finché non li contrassegni come
attendibili, e il proprietario del tap non può farlo al posto tuo. Esegui questo
comando una volta per Mac, poi installa o aggiorna come sempre:

```bash
brew trust denzam/systemeq
brew upgrade --cask systemeq   # oppure: brew install --cask denzam/systemeq/systemeq
```

Su Homebrew 5 e precedenti il comando `trust` non esiste: saltalo.

### Dopo un aggiornamento l'app chiede di nuovo l'accesso al microfono

Il primo permesso audio è necessario anche per un’app firmata e notarizzata.
Una build ad-hoc o una diversa identità di firma possono causare una nuova richiesta;
firme Developer ID compatibili permettono a macOS di riconoscere gli aggiornamenti.
Vedi la [spiegazione Apple](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements).

## Requisiti

- macOS 13 (Ventura) o successivo
- Apple Silicon o Mac Intel
- Backend audio: su macOS 14.4+, SystemEQ acquisisce automaticamente l'audio di sistema tramite Native Process Tap; [BlackHole 2ch](https://github.com/ExistentialAudio/BlackHole) è richiesto solo su macOS 13–14.3 o come backend manuale/fallback (installabile tramite il Setup Assistant integrato).

## Per i manutentori

L'aggiornamento del Cask è completamente automatizzato: il workflow di release nel [repository principale](https://github.com/denzam/SystemEQ-for-Mac) aggiorna automaticamente `Casks/systemeq.rb` con la nuova versione e lo SHA-256 del DMG a ogni pubblicazione di release.

La modifica manuale di `Casks/systemeq.rb` è necessaria solo in caso di modifiche a metadati, dipendenze o struttura del Cask.

## Licenza

La formula in questo repository è rilasciata sotto la stessa licenza di
SystemEQ for Mac — [GNU GPL v3](https://github.com/denzam/SystemEQ-for-Mac/blob/main/LICENSE).
