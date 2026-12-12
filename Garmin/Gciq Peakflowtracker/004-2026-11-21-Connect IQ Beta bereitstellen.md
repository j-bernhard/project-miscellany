---
title: "Connect IQ Beta bereitstellen"
project: "Gciq Peakflowtracker"
project_id: "g-p-6afdddb8f3ec81919521df3ec33ab6ac"
conversation_id: "6b01e8ed-4bb8-83ed-91a1-6c8ab8721cdb"
created_at: "2026-11-21T18:54:38.043Z"
updated_at: "2026-11-21T19:06:33.775Z"
source: "https://chatgpt.com/g/g-p-6afdddb8f3ec81919521df3ec33ab6ac/c/6b01e8ed-4bb8-83ed-91a1-6c8ab8721cdb"
---

# Connect IQ Beta bereitstellen

## User

wie kann ich meine app als connect iq beta bereitstellen damit ich die activity komplett testen kann

## Assistant

Für deine **Peak Flow Tracker App** gibt es zwei Möglichkeiten, sie auf einer echten Garmin-Uhr zu testen.

Da du insbesondere prüfen möchtest, ob die drei Peak-Flow-Messwerte korrekt als Aktivität gespeichert werden und anschließend in **Garmin Connect inklusive Diagrammen** erscheinen, empfehle ich dir zunächst einen Test auf deinem eigenen Gerät.

Wichtig ist die Unterscheidung:

| Variante | Zweck |
|---|---|
| **Sideloading** | App direkt auf deiner Garmin-Uhr installieren, ohne Store-Veröffentlichung |
| **Connect IQ Beta-Test** | App über Garmin verteilen und mit Testern ausprobieren, sofern die entsprechende Testverteilung unterstützt wird |

Der Simulator allein reicht für deinen Test nicht aus. Du musst die Aktivität auf einer echten Uhr speichern und anschließend mit Garmin Connect synchronisieren.

## Meine Empfehlung: Als private Connect IQ Beta hochladen

Für deinen konkreten Fall ist **die Garmin-Beta tatsächlich notwendig**, wenn du die benutzerdefinierten FIT-Felder und deren Darstellung in Garmin Connect vollständig testen möchtest. Bei einer per USB installierten App fehlen unter Umständen die erforderlichen Store-Metadaten. <Cite refs={["turn432524search7","turn432524search9"]}/>

### Schritt für Schritt

1. Öffne dein Monkey-C-Projekt in VS Code.
2. Drücke `Ctrl + Shift + P`.
3. Wähle **Monkey C: Export Project**.
4. Wähle deinen Developer Key und exportiere die App als `.iq`-Datei.
5. Öffne das <Link url="https://apps.garmin.com/developer/dashboard" title="Garmin Connect IQ Developer Dashboard"/>.
6. Erstelle eine neue App und lade die `.iq`-Datei hoch.
7. Aktiviere beim Hochladen die Option **Beta App / This app is for testing purposes**.
8. Ergänze die erforderlichen App-Informationen und schließe die Einreichung ab.

Die Beta wird normalerweise unmittelbar freigegeben und ist **nur für dein Entwicklerkonto sichtbar und installierbar**. <Cite refs={["turn432524search3","turn432524search7"]}/>

### Beta auf deiner Uhr installieren

Öffne das Developer Dashboard auf deinem Smartphone, melde dich mit demselben Garmin-Konto an und öffne den Link deiner Beta-App. Von dort kannst du die Installation über die Connect IQ Store App starten.

Die Beta erscheint nicht in der normalen öffentlichen Store-Suche. <Cite refs={["turn432524search6","turn432524search9"]}/>

## Was du anschließend testen solltest

Für deinen Peak Flow Tracker würde ich diese Punkte überprüfen:

- [ ] Alle drei Messwerte werden gespeichert.
- [ ] Der höchste Wert wird korrekt ermittelt.
- [ ] Die Aktivität erscheint als „Peak Flow“.
- [ ] Die FIT-Felder sind in Garmin Connect sichtbar.
- [ ] Die Werte werden im gewünschten Diagramm angezeigt.
- [ ] Die Ampelbereiche werden korrekt dargestellt, soweit von Garmin Connect unterstützt.

**Wichtig:** Die Beta-Veröffentlichung allein erzeugt noch keine Diagramme. Deine App muss die FIT-Contributor-Felder korrekt definieren und aufzeichnen. Die Darstellung hängt außerdem von den Feldtypen und den zugehörigen Metadaten ab.

## Später veröffentlichen

Garmin behandelt Beta- und Produktions-App als separate Anwendungen. Für die spätere öffentliche Version benötigst du deshalb eine neue App-UUID im `manifest.xml`. Deine Beta kannst du weiterhin für Entwicklung und Tests behalten. <Cite refs={["turn432524search3","turn432524search14"]}/>

Offizielle Dokumentation: <Link url="https://developer.garmin.com/connect-iq/core-topics/beta-apps/" title="Garmin Connect IQ – Beta Apps"/>.

Für unser Projekt würde ich also dauerhaft zwei Varianten vorsehen: **Peak Flow Tracker Beta** für Entwicklung und **Peak Flow Tracker** für die spätere Veröffentlichung.

## User

create a short description (max 4000 characters), and titel (max 50 characters) about the peak flow tracker

## Assistant

**Title** (max. 50 characters)

<WritingBlock id="58321" variant="standard">Peak Flow Tracker</WritingBlock>

**Description** (max. 4,000 characters)

<WritingBlock id="58322" variant="standard">Track your peak expiratory flow (PEF) directly on your Garmin watch.

Peak Flow Tracker makes it easy to record and monitor your peak flow measurements, helping you keep an eye on your respiratory health.

**Features:**
- Record three peak flow measurements per session.
- Automatically identify and display the highest value.
- Color-coded traffic light zones (green, yellow, red) for quick assessment.
- Configure zones using your personal best or custom thresholds provided by your healthcare professional.
- Save all three measurements in a Garmin Connect activity.
- Simple, intuitive interface optimized for Garmin watches with buttons and touchscreens.

**How it works:**
1. Measure your peak flow three times using your peak flow meter.
2. Enter each result on your Garmin watch.
3. Review your best value and its corresponding traffic light zone.
4. Save the session as a Garmin activity.

**Note:** A physical peak flow meter is required. The app does not measure airflow directly and is not a medical device. It is intended for personal tracking and does not replace professional medical advice.

Powered by PeakAce5.</WritingBlock>
