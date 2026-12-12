---
title: "Eigene Werte anzeigen"
project: "Gciq Peakflowtracker"
project_id: "g-p-6afdddb8f3ec81919521df3ec33ab6ac"
conversation_id: "6b020031-5308-83eb-b1a5-a34620acc8d0"
created_at: "2026-11-21T20:33:53.928Z"
updated_at: "2026-11-21T20:56:48.061Z"
source: "https://chatgpt.com/g/g-p-6afdddb8f3ec81919521df3ec33ab6ac/c/6b020031-5308-83eb-b1a5-a34620acc8d0"
---

# Eigene Werte anzeigen

## User

eigene werte in garmin connect anzeigen

## Assistant

Für deinen **Peak Flow Tracker** als Garmin Connect IQ App möchtest du die drei gemessenen Peak-Flow-Werte nicht nur auf der Uhr speichern, sondern auch in **Garmin Connect anzeigen und auswerten**.

Das ist grundsätzlich möglich, allerdings gibt es Einschränkungen bei benutzerdefinierten Daten.

## 1. Was ist in Garmin Connect möglich?

| Funktion | Möglich? |
|---|---|
| Aktivität „Peak Flow“ speichern | <icon name="check" color="success" /> |
| Drei Peak-Flow-Messwerte speichern | <icon name="check" color="success" /> |
| Eigene Datenfelder in FIT speichern | <icon name="check" color="success" /> |
| Eigene Werte in Garmin Connect anzeigen | <icon name="check" color="success" /> Eingeschränkt |
| Eigenen Peak-Flow-Graphen anzeigen | <icon name="check" color="success" /> Über Connect IQ Developer Fields |
| Ampelfarben im Graphen frei definieren | <icon name="x" color="danger" /> Nicht direkt |
| Eigene Gesundheitsmetrik in Garmin Health integrieren | <icon name="x" color="danger" /> Nicht über Connect IQ |

Der entscheidende Mechanismus heißt **FIT Developer Fields**.

## 2. Meine Empfehlung für Peak Flow Tracker

Ich würde vier Developer Fields definieren:

| Feld | Beispiel | Anzeige |
|---|---:|---|
| Peak Flow 1 | 480 L/min | Messwert |
| Peak Flow 2 | 510 L/min | Messwert |
| Peak Flow 3 | 495 L/min | Messwert |
| Peak Flow Best | 510 L/min | Graph + Bestwert |

Die drei Einzelwerte sollten als Aktivitätsdaten erhalten bleiben. Für den Graphen würde ich den Bestwert verwenden.

Die technischen Bausteine sind:

- `ActivityRecording.Session.createField()` für die FIT-Felder
- `FitContributor` für Datentypen und Metadaten
- `resources/fitcontributions.xml` für die Darstellung in Garmin Connect

Garmin unterstützt dabei bis zu 16 benutzerdefinierte Metriken pro Aktivität. <Cite refs={["turn944562search0","turn944562search1"]}/>

## 3. Wichtig für deine Connect IQ Beta

Da du gerade deine Beta vorbereitest, ist ein Punkt besonders relevant:

**Die App sollte im Connect IQ Store als Beta registriert sein**, damit Garmin Connect die Darstellungsinformationen deiner Developer Fields abrufen kann.

Nur die FIT-Datei mit den Messwerten zu speichern, reicht für die Anzeige eigener Graphen nicht immer aus. <Cite refs={["turn944562search10","turn944562search4"]}/>

## 4. Einschränkung beim Ampelschema

Garmin Connect kann eigene Graphen darstellen und eine Graphenfarbe konfigurieren. Eine dynamische Hintergrunddarstellung mit deinen individuellen grünen, gelben und roten Peak-Flow-Zonen wird jedoch nicht direkt unterstützt.

**Mein Vorschlag:** Wir erweitern deine bestehende Device App um die vier Developer Fields und testen mit der Beta, wie Garmin Connect die Werte tatsächlich anzeigt. Dafür ist kein Wechsel des Projekttyps erforderlich.

Die offizielle Dokumentation dazu: <Link url="https://developer.garmin.com/connect-iq/core-topics/activity-recording/" title="Garmin Connect IQ – Activity Recording"/>.

## User

können in dem graphen auch einfach die ampel als bereiche angezeigt weren, und dann sieht man das die punkte in den bereichen liegen

## Assistant

**Leider nicht direkt in Garmin Connect.** Die Idee ist aber genau richtig für deinen Peak Flow Tracker.

Du möchtest einen Graphen, bei dem die Y-Achse den Peak Flow in L/min zeigt und die Hintergrundbereiche entsprechend den persönlichen Grenzwerten eingefärbt sind:

- 🟢 Grün: 80–100 % des persönlichen Bestwerts
- 🟠 Gelb: 50–79 %
- 🔴 Rot: unter 50 %

Die Messpunkte sollen dann innerhalb dieser farbigen Bereiche liegen.

**Das Problem:** Garmin Connect IQ Developer Fields erlauben eigene Messwerte und Graphen, aber keine frei definierbaren farbigen Hintergrundzonen in diesen Graphen.

## Alternative: Drei separate Graphen

Wir könnten drei Developer Fields für die jeweiligen Zonen definieren und nur den passenden Messwert in das jeweilige Feld schreiben.

Damit wären grüne, gelbe und rote Datenreihen möglich. Allerdings wären es **keine echten Hintergrundbereiche**, und Garmin Connect garantiert keine gemeinsame Darstellung der drei Reihen.

Garmin dokumentiert ausdrücklich nur eine konfigurierbare Farbe pro Developer-Field-Graph. <Cite refs={["turn454270search1","turn454270search4"]}/>

**Meine Empfehlung:** Speichere die drei Rohwerte, den Bestwert und die verwendeten Zonengrenzen in der FIT-Aktivität. Zeige in Garmin Connect zunächst einen normalen Peak-Flow-Graphen an. So bleiben die Daten für eine spätere Auswertung mit echten Ampelbereichen vollständig erhalten.

## User

das heißt wir können auch die punkte nicht einfärben?

## Assistant

Genau. **In Garmin Connect können wir die einzelnen Messpunkte nicht dynamisch nach ihrer Ampelzone einfärben.**

Bei Connect IQ Developer Fields gilt:

- 🟢 **Grün:** Eine feste Farbe für einen gesamten Graphen ist möglich.
- 🟠 **Gelb:** Einzelne Messpunkte abhängig vom Messwert orange einfärben – nicht möglich.
- 🔴 **Rot:** Einzelne Messpunkte abhängig vom Messwert rot einfärben – ebenfalls nicht möglich.

### Ein möglicher Workaround

Wir könnten drei separate Developer Fields anlegen:

- `Peak Flow Green`
- `Peak Flow Yellow`
- `Peak Flow Red`

Jeder Messwert wird ausschließlich in das Feld seiner jeweiligen Zone geschrieben. Jedes Feld erhält eine eigene Graphenfarbe.

**Aber:** Garmin Connect stellt diese Daten nicht garantiert in einem gemeinsamen Graphen dar. Vermutlich entstehen drei getrennte Graphen.

Für deinen Peak Flow Tracker würde ich deshalb zunächst **einen Graphen mit dem Peak-Flow-Bestwert** verwenden und den Ampelstatus zusätzlich als numerischen Developer Field speichern.

Auf der Garmin-Uhr selbst können wir die Ampelfarben dagegen vollständig nach deinen Vorstellungen darstellen.

## User

kannst du mir ein bsp zeigen wie der graph aussehn würde

## Assistant

So könnte der **Peak-Flow-Graph in Garmin Connect** aussehen, wenn wir den Bestwert jeder Messung als Developer Field speichern.

<box border radius="xl" padding={3} gap={2}>
  <row align="center" justify="between">
    **Peak Flow**
    <text color="secondary" size="xs">Beispieldaten · L/min</text>
  </row>
  <Chart content={{"chartType":"line","meta":{"footer":"Illustrative Darstellung, kein originaler Garmin-Screenshot"},"xKey":"day","series":[{"dataKey":"peak","label":"Peak Flow","valueSuffix":" L/min"}],"yAxisMin":200,"yAxisMax":600,"data":[{"day":"Mo","peak":510},{"day":"Di","peak":490},{"day":"Mi","peak":530},{"day":"Do","peak":420},{"day":"Fr","peak":390},{"day":"Sa","peak":470},{"day":"So","peak":520}]}}/>
  <caption>Vereinfachte Vorschau eines einfarbigen Messwert-Graphen.</caption>
</box>

Der Graph zeigt die Werte als Linie mit Messpunkten. Alle Punkte haben dieselbe Farbe, unabhängig davon, ob sie im grünen, gelben oder roten Bereich liegen.

**Wichtig für deine App:** Garmin Connect zeigt den Developer-Field-Graphen innerhalb einer einzelnen Aktivität an. Eine automatisch zusammengefasste Verlaufskurve über mehrere gespeicherte Peak-Flow-Aktivitäten hinweg ist damit nicht gewährleistet.

Wenn du pro Aktivität nur drei Messwerte speicherst, würde ich deshalb einen Graphen mit genau diesen drei Messpunkten vorsehen.

## User

können wir auch die atem frequenz mit aufnehmen wie die heartrate?

## Assistant

**Ja, grundsätzlich!** Garmin FIT unterstützt neben der Herzfrequenz auch die **Atemfrequenz (Respiration Rate)** als standardisierte Metrik.

Für deinen **Peak Flow Tracker** müssen wir allerdings zwischen zwei Möglichkeiten unterscheiden:

1. **Garmin-Atemfrequenz:** Atemzüge pro Minute (`brpm`), vergleichbar mit der Herzfrequenz in `bpm`. Wenn das Garmin-Gerät diese Metrik während der Aktivität bereitstellt, könnten wir versuchen, sie zusammen mit den Peak-Flow-Werten aufzuzeichnen.
2. **Eigene Atemfrequenz:** Wir könnten die Atemfrequenz selbst messen oder berechnen und als Connect IQ Developer Field speichern.

Der große Vorteil der ersten Variante wäre, dass wir keine eigene Metrik definieren müssten.

## Was ich für unsere App empfehlen würde

| Messwert | Aufzeichnung | Garmin Connect |
|---|---|---|
| Peak Flow | Manuelle Eingabe | Developer Fields |
| Herzfrequenz | Optischer Sensor der Uhr | Standard-Herzfrequenzgraph |
| Atemfrequenz | Geräteabhängig | Standard-Atemfrequenzgraph, sofern aufgezeichnet |

Die FIT-Spezifikation unterstützt Atemfrequenz direkt in den Aktivitätsdaten. <Cite ref="turn606904search11"/>

**Die entscheidende Einschränkung:** Die öffentliche Connect IQ API stellt uns die Atemfrequenz nicht wie `currentHeartRate` direkt zur Verfügung. <Cite refs={["turn606904search1","turn606904search6"]}/> Deshalb können wir nicht einfach garantieren, dass unsere Watch App die von Garmin berechnete Atemfrequenz aufzeichnen kann.

Ich würde deshalb zunächst die normale Herzfrequenzaufzeichnung aktivieren und auf deiner Garmin-Uhr testen, ob die Firmware zusätzlich Atemfrequenzdaten in der FIT-Aktivität erzeugt.

**Welche Garmin-Uhr verwendest du für den Peak Flow Tracker?** Dann können wir gezielt prüfen, ob und wie wir die Atemfrequenz integrieren können.
