[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Interviste

![Interviste: Roh-Transkript rein, Frage-Antwort raus](docs/screenshot-interviste-de.png)

![Interviste-Demo: aufnehmen, teilen, anhören, exportieren — Schritt für Schritt](docs/demo-interviste-de.gif)

Web-App, dein **lokales Studio für segmentierte Interviews**: Roh-Transkript einfügen, automatisch in Fragen und Antworten teilen, Rollen korrigieren, jedes Segment anhören, automatische Kapitel, als TXT für Print und SRT für Video exportieren. Alle Daten bleiben auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- ✂️ Automatische F/A-Teilung (Rollen + Namen editierbar)
- 🎙️ Audioaufnahme (MediaRecorder) + Live-Diktat (Web Speech)
- 🔊 Wiedergabe pro Segment + alles vorlesen (TTS), Auto-Kapitel aus Schlüsselwörtern
- 📄 TXT für Print, SRT für Video, CSV-Archiv, Volltextsuche
- 🌐 5 UI-Sprachen, keine Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Interviste.git
cd BoduareLabs-NEW-Interviste
```

1. Öffne `index.html` (oder `python3 server.py`).
2. Neues Interview: Titel, Gast, Interviewer — einfügen, F/A teilen, speichern.
3. Öffne den Editor: Segmente anpassen, anhören, als TXT/SRT exportieren.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage + Session-Audio). Die interne Dokumentation ist auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — vollständiger Text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
