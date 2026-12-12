---
title: "Build Quellen ablegen"
project: "Gciq Peakflowtracker"
project_id: "g-p-6afdddb8f3ec81919521df3ec33ab6ac"
conversation_id: "6b021217-7474-83ed-996e-e3b75e4e897a"
created_at: "2026-11-21T21:50:16.294Z"
updated_at: "2026-11-21T21:51:29.999Z"
source: "https://chatgpt.com/g/g-p-6afdddb8f3ec81919521df3ec33ab6ac/c/6b021217-7474-83ed-996e-e3b75e4e897a"
---

# Build Quellen ablegen

## User

wo lege ich am besten build sourcen mit ab

## Assistant

Für deinen **Peak Flow Tracker (Garmin Connect IQ / Monkey C)** würde ich zwischen Quellcode, Build-Artefakten und veröffentlichten Releases unterscheiden.

Meine Empfehlung: **GitHub Repository für den Source Code, GitHub Releases für fertige Builds und GitHub Actions für automatisierte Builds.**

## Empfohlene Repository-Struktur

```text
peak-flow-tracker/
├── .github/
│   └── workflows/
│       ├── build.yml
│       └── release.yml
├── resources/
├── source/
├── manifest.xml
├── monkey.jungle
├── .gitignore
├── README.md
├── CHANGELOG.md
└── docs/
    └── screenshots/
```

## Wohin mit den Build-Dateien?

| Datei | Ablage |
|---|---|
| `.mc` Monkey C Source | Git Repository |
| `.jungle`, `manifest.xml` | Git Repository |
| `.prg` Debug-/Test-Build | GitHub Actions Artifacts |
| `.iq` Connect IQ Store Package | GitHub Releases |
| Screenshots / Store Assets | Git Repository |
| Developer Key (`.der`) | Lokal / GitHub Secrets, niemals ins Repository |

## Release-Konzept

Ich würde direkt mit Semantic Versioning arbeiten:

<box border radius="lg" padding={3} gap={2}>
  <row align="center" justify="between">
    **v0.1.0-beta.1**
    <badge>Pre-release</badge>
  </row>
  Erste Testversion für Garmin Connect IQ
  <divider color="subtle"/>
  <row align="center" justify="between">
    **v0.1.0**
    <badge color="success">Release</badge>
  </row>
  Erste veröffentlichte Version
</box>

Für jeden Git-Tag `v*` könnte GitHub Actions automatisch das `.iq`-Paket bauen und als GitHub Release bereitstellen.

**Wichtig:** Das `.iq`-Paket wird für den Connect IQ Store benötigt. `.prg`-Dateien sind vor allem für Entwicklung und Tests relevant.

Damit hast du saubere Versionierung, reproduzierbare Builds und musst keine generierten Binärdateien ins Git Repository committen.

Ich würde für dein Projekt **keinen separaten Build-Repository** anlegen. GitHub Releases und Actions reichen dafür vollkommen aus.

## User

also hero banner unter docs?

## Assistant

Ja, genau. Den **Hero-Banner für den Garmin Connect IQ Store** würde ich unter `docs/assets/` ablegen.

Meine Empfehlung:

```text
peak-flow-tracker/
├── source/
├── resources/
│   ├── drawables/
│   └── launcher_icon.png
├── docs/
│   ├── assets/
│   │   ├── hero-banner.png
│   │   ├── app-icon.png
│   │   └── screenshots/
│   └── store/
│       ├── description.md
│       └── release-notes.md
├── manifest.xml
└── monkey.jungle
```

**Faustregel:**
- `resources/` → Assets, die tatsächlich in der Garmin-App verwendet werden.
- `docs/assets/` → Marketingmaterial wie Hero-Banner, Screenshots und Store-Grafiken.
- `docs/store/` → Store-Beschreibungen und Release-Texte.

So bleiben **App-Ressourcen und Store-Materialien sauber getrennt**.
