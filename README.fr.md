[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Interviste

![Interviste : transcription dedans, questions-réponses dehors](docs/screenshot-interviste-fr.png)

![Démo Interviste : enregistrez, découpez, réécoutez, exportez — pas à pas](docs/demo-interviste-fr.gif)

Web app, votre **studio local d’interviews segmentées** : collez la transcription brute, découpez-la en questions et réponses, corrigez les rôles, réécoutez chaque segment, chapitres automatiques, exportez en TXT pour le papier et en SRT pour la vidéo. Toutes les données restent sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- ✂️ Découpe Q/R automatique (rôles + noms modifiables)
- 🎙️ Enregistrement audio (MediaRecorder) + dictée en direct (Web Speech)
- 🔊 Réécoute par segment + lecture complète (TTS), chapitres auto par mots-clés
- 📄 TXT pour le papier, SRT pour la vidéo, archive CSV, recherche plein texte
- 🌐 5 langues d’interface, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Interviste.git
cd BoduareLabs-NEW-Interviste
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. Nouvelle interview : titre, invité, intervieweur — collez, Découper Q/R, sauvegardez.
3. Ouvrez l’Éditeur : ajustez les segments, écoutez, exportez en TXT/SRT.

## Confidentialité

Tout reste sur votre appareil (localStorage + audio de session). La documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
