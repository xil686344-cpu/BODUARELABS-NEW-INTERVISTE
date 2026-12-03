[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Interviste

![Interviste: trascrizione grezza dentro, botta e risposta fuori](docs/screenshot-interviste-it.png)

![Demo Interviste: registra, dividi, riascolta, esporta — passo passo](docs/demo-interviste-it.gif)

Web app, il tuo **studio locale per interviste segmentate**: incolla la trascrizione grezza, dividila in automatico in domande e risposte, correggi i ruoli, riascolta ogni segmento, capitoli automatici, esporta TXT per la carta e SRT per il video. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- ✂️ Divisione Q/A automatica della trascrizione (ruoli + nomi correggibili)
- 🎙️ Registrazione audio (MediaRecorder) + dettatura live (Web Speech)
- 🔊 Riascolto per segmento + lettura completa (TTS), capitoli auto dalle keyword
- 📄 Export TXT per la carta, SRT per il video, archivio CSV, ricerca full-text
- 🌐 5 lingue interfaccia, zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Interviste.git
cd BoduareLabs-NEW-Interviste
```

1. Apri `index.html` (oppure `python3 server.py`).
2. Nuova intervista: titolo, ospite, intervistatore — incolla, Dividi Q/A, salva.
3. Apri l'Editor: sistema i segmenti, ascolta, esporta TXT/SRT.

## Privacy

Tutto resta sul tuo dispositivo (localStorage + audio di sessione).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
