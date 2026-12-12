---
title: "User Story erstellen"
project: "Gciq Peakflowtracker"
project_id: "g-p-6afdddb8f3ec81919521df3ec33ab6ac"
conversation_id: "6afddef3-a1b4-83eb-9cbb-375ca1f13402"
created_at: "2026-11-18T17:23:00.551Z"
updated_at: "2026-11-18T17:52:31.535Z"
source: "https://chatgpt.com/g/g-p-6afdddb8f3ec81919521df3ec33ab6ac/c/6afddef3-a1b4-83eb-9cbb-375ca1f13402"
---

# User Story erstellen

## User

Lasse uns den text für eine user story erstellen die initial den MVP des Trackers beschreibt

## Assistant

Für den **GCIQ PeakFlowTracker** würde ich die erste User Story bewusst auf einen schlanken, aber bereits nutzbaren MVP begrenzen.

Das Ziel ist eine Garmin-Connect-IQ-App, mit der sich Peak-Flow-Messwerte direkt auf einer Garmin-Uhr erfassen, anhand eines persönlichen Ampelschemas bewerten und im zeitlichen Verlauf nachvollziehen lassen.

<WritingBlock id="58321" variant="document"># US-001 – Initial MVP: Peak Flow Tracker

## User Story

**Als** Nutzer eines Garmin-Wearables  
**möchte ich** meine Peak-Flow-Messwerte schnell und unkompliziert direkt auf meiner Garmin-Uhr erfassen und bewerten können,  
**damit ich** meine Atemwegsfunktion regelmäßig dokumentieren, Veränderungen frühzeitig erkennen und meine Messwerte über einen längeren Zeitraum nachvollziehen kann.

## Ziel

Entwicklung einer eigenständigen Garmin Connect IQ App zur Erfassung und Auswertung von Peak-Expiratory-Flow-Werten (PEF).

Der MVP soll ohne Smartphone oder externe Dienste für die grundlegende Nutzung funktionieren.

## Funktionale Anforderungen

### 1. Erfassung von Messwerten

- Manuelle Eingabe eines Peak-Flow-Wertes in l/min.
- Einfache, für die Bedienung auf einer Uhr optimierte Eingabe.
- Automatische Speicherung mit Datum und Uhrzeit.
- Mehrere Messungen pro Tag sind möglich.
- Anzeige des zuletzt erfassten Messwertes.

### 2. Persönlicher Referenzwert

- Konfiguration eines persönlichen Peak-Flow-Bestwertes (Personal Best).
- Der Referenzwert dient als Grundlage für die Bewertung der Messungen.
- Der Referenzwert kann jederzeit angepasst werden.

### 3. Bewertung nach Ampelschema

Jeder Messwert wird anhand des persönlichen Bestwertes automatisch bewertet.

| Zone | Bereich | Bedeutung |
|---|---|---|
| 🟢 Grün | ≥ 80 % | Normalbereich |
| 🟡 Gelb | ≥ 50 % bis < 80 % | Eingeschränkter Bereich |
| 🔴 Rot | < 50 % | Kritischer Bereich |

- Anzeige der Zone durch eine entsprechende Farbe.
- Zusätzlich Anzeige des prozentualen Anteils am persönlichen Bestwert.
- Die Bewertung dient ausschließlich der Orientierung und stellt keine medizinische Diagnose dar.

### 4. Messwertverlauf

- Speicherung der erfassten Messwerte auf dem Gerät.
- Anzeige der zuletzt erfassten Messungen.
- Chronologische Darstellung mit Datum, Uhrzeit, Wert und Ampelzone.
- Die Messwerte bleiben nach einem Neustart der App erhalten.

### 5. Benutzeroberfläche

- Minimalistische und übersichtliche Oberfläche.
- Optimierung für kleine Garmin-Displays.
- Möglichst wenige Bedienungsschritte zur Erfassung eines Messwertes.
- Klare farbliche Darstellung der aktuellen Ampelzone.

## Nicht Bestandteil des MVP

- Automatische Messwerterfassung über externe Peak-Flow-Messgeräte.
- Synchronisation mit Garmin Connect als benutzerdefinierte Gesundheitsmetrik.
- Cloud-Synchronisation oder eigener Backend-Service.
- Smartphone-Begleit-App.
- Export als FIT-, TCX- oder CSV-Datei.
- Erweiterte Statistiken und Trendanalysen.
- Erinnerungen oder Benachrichtigungen.
- Automatische medizinische Handlungsempfehlungen.

## Akzeptanzkriterien

**AC-001 – Erstkonfiguration**  
Beim erstmaligen Start kann der Nutzer seinen persönlichen Peak-Flow-Bestwert konfigurieren.

**AC-002 – Messwerterfassung**  
Der Nutzer kann einen Peak-Flow-Wert eingeben und speichern.

**AC-003 – Automatische Bewertung**  
Nach dem Speichern wird der Messwert anhand des persönlichen Bestwertes automatisch einer Ampelzone zugeordnet.

**AC-004 – Messwertanzeige**  
Der zuletzt gespeicherte Wert wird inklusive Einheit, prozentualer Bewertung und Ampelfarbe angezeigt.

**AC-005 – Messwerthistorie**  
Der Nutzer kann seine zuvor gespeicherten Messungen chronologisch einsehen.

**AC-006 – Persistenz**  
Messwerte und Einstellungen bleiben nach dem Beenden und erneuten Starten der App erhalten.

**AC-007 – Offline-Nutzung**  
Die grundlegenden Funktionen können ohne Smartphone, Internetverbindung oder Garmin-Connect-Synchronisation verwendet werden.

## Technische Rahmenbedingungen

- Plattform: Garmin Connect IQ
- Programmiersprache: Monkey C
- Anwendungstyp: Watch App
- Datenspeicherung: Lokale persistente Speicherung über Connect IQ
- Architektur: Trennung von Benutzeroberfläche, Messwertverwaltung, Speicherung und Ampelbewertung
- Zielgeräte: Kompatible Garmin-Smartwatches mit Connect-IQ-Unterstützung

## Definition of Done

- Alle Akzeptanzkriterien sind erfüllt.
- Die App lässt sich im Garmin Connect IQ Simulator ausführen.
- Die Kernfunktionen wurden auf einem kompatiblen Garmin-Gerät getestet.
- Die Ampelberechnung ist durch automatisierte Tests abgedeckt, soweit von der Entwicklungsumgebung unterstützt.
- Messwerte und Einstellungen werden zuverlässig gespeichert.
- Der Quellcode ist versioniert und der Build-Prozess dokumentiert.</WritingBlock>

## Zwei wichtige Produktentscheidungen

Für den MVP würde ich zunächst **keine FIT-Aktivitäten erzeugen**, da unsere bisherigen Importversuche gezeigt haben, dass Garmin Connect die Peak-Flow-Werte nicht wie gewünscht visualisiert. Die lokale Datenerfassung sollte deshalb unabhängig davon funktionieren.

Außerdem würde ich den **Personal Best zunächst manuell konfigurieren**, statt ihn automatisch aus den bisherigen Messungen abzuleiten. Das macht die Ampelbewertung nachvollziehbar und vermeidet unbeabsichtigte Änderungen der Zonengrenzen.

Eine Frage sollten wir vor der technischen Spezifikation noch entscheiden:

{@body const [mode,setMode] = DIL.useState("single")}
<box border radius="xl" padding={3} gap={3}>
  **Wie sollen die Peak-Flow-Messungen erfasst werden?**
  <radio-group direction="col" value={mode} onChange={setMode}>
    <radio value="single">**Einzelmessung** – Jeder eingegebene Wert wird separat gespeichert.</radio>
    <radio value="triple">**Dreifachmessung** – Pro Messung werden drei Versuche erfasst; der höchste Wert zählt für die Ampelbewertung.</radio>
    <radio value="both">**Beides** – Einzelmessung und Dreifachmessung sind möglich.</radio>
  </radio-group>
  <button block onClick={()=>GenUI.issueNewTurn(({single:"Für den MVP verwenden wir Einzelmessungen.",triple:"Für den MVP verwenden wir Dreifachmessungen mit dem höchsten Wert als Ergebnis.",both:"Für den MVP unterstützen wir Einzel- und Dreifachmessungen."})[mode]+ " Aktualisiere die User Story entsprechend.")}>Entscheidung übernehmen</button>
</box>

Gerade die Dreifachmessung wäre für einen Peak-Flow-Tracker fachlich sinnvoll, weil üblicherweise der höchste Wert aus drei korrekt durchgeführten Versuchen dokumentiert wird.

## User

Das Ampelschema sollte wie folgt möglich sein zu hinterlegen, der Nutzer gibt nur seinen persönlichen bestwert an, dann greift die prozentual ableitung, oder er gibt die bereichen (schwellen manuell ein, wie sie vom bspw. vom Arzt vorgegeben wurden). 

Es werden immer 3 Messerte erfasst. Der Bestwert einer Messung ist der Aktuelle Peakflow. Wenn, der Nutzer die Eingabe Tätigt, sollte der Bestwert seiner letzten Messung automatisch vorausgewählt sein. Nach allen 3 Messung, wird noch die Info angezeigt, ob alles OK ist bezogen auf die Ampel. 
Es werden alle 3 Messwerte immer gespeichert. Und der verwendete graph soll auch zeigen in welchem bereich ein messwert liegt.  
Ein eingegebener Peakflow werte muss größer und <= 800 sein in der Eingabe.

## Assistant

Ich würde die User Story **US-001** entsprechend aktualisieren. Wesentliche Änderungen sind die zwei konfigurierbaren Ampelmodelle, die verpflichtende Dreifachmessung, die Vorbelegung und die grafische Darstellung der Messwerte einschließlich ihrer Ampelzonen.

<WritingBlock id="58321" variant="document"># US-001 – Initial MVP: Peak Flow Tracker

## User Story

**Als** Nutzer einer Garmin-Smartwatch  
**möchte ich** meine Peak-Flow-Werte durch drei aufeinanderfolgende Messungen erfassen, automatisch bewerten und ihren Verlauf grafisch nachvollziehen können,  
**damit ich** meine Atemwegsfunktion regelmäßig überwachen und Veränderungen anhand meines persönlichen Ampelschemas erkennen kann.

## Ziel

Entwicklung einer eigenständigen Garmin Connect IQ Watch App zur Erfassung, Speicherung und Visualisierung von Peak-Flow-Messungen.

Die App soll vollständig offline funktionieren und eine möglichst einfache Bedienung auf der Smartwatch ermöglichen.

## Funktionale Anforderungen

### FR-001 – Konfiguration des Ampelschemas

Der Nutzer kann zwischen zwei Konfigurationsmodellen wählen.

**Modell A – Prozentbasierte Bewertung**

- Der Nutzer hinterlegt seinen persönlichen Peak-Flow-Bestwert in l/min.
- Die Grenzen der Ampelzonen werden automatisch aus diesem Bestwert berechnet.
- Grün: ≥ 80 % des persönlichen Bestwertes.
- Gelb: ≥ 50 % und < 80 % des persönlichen Bestwertes.
- Rot: < 50 % des persönlichen Bestwertes.

**Modell B – Individuelle Schwellenwerte**

- Der Nutzer kann die Grenzen der Ampelzonen manuell konfigurieren, beispielsweise entsprechend ärztlicher Vorgaben.
- Es werden zwei Schwellenwerte hinterlegt:
  - Untergrenze für den grünen Bereich.
  - Untergrenze für den gelben Bereich.
- Unterhalb der gelben Untergrenze liegt der rote Bereich.
- Die Schwellenwerte müssen in einer logisch gültigen Reihenfolge liegen.

Der Nutzer kann zwischen beiden Modellen wechseln. Das aktive Modell bestimmt die Bewertung neuer Messungen und die Darstellung des Messwertverlaufs.

### FR-002 – Erfassung einer Peak-Flow-Messung

Eine vollständige Peak-Flow-Messung besteht immer aus **genau drei Einzelwerten**.

- Der Nutzer gibt drei Peak-Flow-Werte nacheinander ein.
- Die Eingabe erfolgt in l/min.
- Jeder Wert muss größer als 0 und kleiner oder gleich 800 sein.
- Es sind ausschließlich positive Ganzzahlen zulässig.
- Ungültige Eingaben können nicht übernommen werden.
- Die Benutzeroberfläche zeigt den aktuellen Fortschritt (Messung 1/3, 2/3, 3/3).
- Der Nutzer kann eingegebene Werte vor dem Abschluss korrigieren.

**Automatische Vorbelegung**

- Beim Start einer neuen Messung wird der höchste Einzelwert der letzten vollständig gespeicherten Messung als Eingabewert vorausgewählt.
- Dieser Wert wird für alle drei Eingabeschritte als Vorschlagswert verwendet.
- Der Nutzer kann den vorgeschlagenen Wert jederzeit ändern.
- Ist noch keine vorherige Messung vorhanden, erfolgt die Eingabe ohne Vorbelegung.

### FR-003 – Bestimmung des aktuellen Peak-Flow-Wertes

- Nach Eingabe aller drei Einzelwerte wird automatisch der höchste Wert bestimmt.
- Dieser höchste Einzelwert ist der aktuelle Peak-Flow-Wert der Messung.
- Die beiden übrigen Werte bleiben Bestandteil der Messung.
- Es wird kein Durchschnittswert zur Bewertung verwendet.

Beispiel:

| Einzelmessung | Wert |
|---|---:|
| Versuch 1 | 450 l/min |
| Versuch 2 | 480 l/min |
| Versuch 3 | 465 l/min |
| **Aktueller Peak Flow** | **480 l/min** |

### FR-004 – Bewertung und Ergebnisanzeige

Nach Abschluss aller drei Einzelmessungen erscheint eine Ergebnisansicht.

Diese zeigt:

- Den höchsten gemessenen Peak-Flow-Wert in l/min.
- Die zugeordnete Ampelzone.
- Eine gut erkennbare farbliche Kennzeichnung.
- Eine kurze textuelle Bewertung des Ergebnisses.
- Bei prozentbasierter Konfiguration zusätzlich den prozentualen Anteil am persönlichen Bestwert.

**Ergebnisdarstellung**

- Grün: „Alles OK – im grünen Bereich“
- Gelb: „Achtung – gelber Bereich“
- Rot: „Warnung – roter Bereich“

Die Texte sind als Statusinformationen zu verstehen und ersetzen keine ärztlichen Handlungsempfehlungen.

### FR-005 – Speicherung der Messwerte

- Jede vollständige Messung wird mit Datum und Uhrzeit gespeichert.
- Es werden immer alle drei Einzelwerte gespeichert.
- Zusätzlich wird der ermittelte höchste Peak-Flow-Wert gespeichert.
- Die Daten bleiben nach dem Beenden und Neustarten der App erhalten.
- Messungen werden chronologisch verwaltet.

### FR-006 – Messwertverlauf und grafische Darstellung

Die App stellt den zeitlichen Verlauf der Peak-Flow-Messungen grafisch dar.

- Die X-Achse zeigt den zeitlichen Verlauf.
- Die Y-Achse zeigt den Peak-Flow-Wert in l/min.
- Pro vollständiger Messung wird der höchste der drei Einzelwerte dargestellt.
- Die Ampelzonen werden als farblich hinterlegte Bereiche im Diagramm visualisiert.
- Die Grenzen der Zonen richten sich nach dem aktuell aktiven Ampelmodell.
- Der Nutzer kann erkennen, in welchem Ampelbereich sich ein Messwert befindet.
- Die Messwerte werden in chronologischer Reihenfolge angezeigt.
- Der Verlauf berücksichtigt mehrere Messungen pro Tag.

### FR-007 – Messwerthistorie

Neben dem Diagramm kann der Nutzer die gespeicherten Messungen einsehen.

Jeder Eintrag enthält:

- Datum und Uhrzeit.
- Alle drei Einzelwerte.
- Den ermittelten höchsten Wert.
- Die aktuelle Ampelbewertung.

### FR-008 – Benutzeroberfläche

- Minimalistisches, für Garmin-Smartwatches optimiertes Design.
- Einfache Navigation mit möglichst wenigen Eingabeschritten.
- Gut lesbare Messwerte und eindeutige Farbcodierung.
- Direkter Zugriff auf die Erfassung einer neuen Messung.
- Anzeige des zuletzt erfassten Peak-Flow-Wertes auf der Startansicht.
- Zugriff auf Verlauf, Historie und Einstellungen.

## Akzeptanzkriterien

**AC-001 – Ampelkonfiguration**

Der Nutzer kann zwischen prozentbasierter und manueller Konfiguration wählen. Beide Modelle führen zu einer korrekten Zonenzuordnung.

**AC-002 – Dreifachmessung**

Eine vollständige Messung besteht aus genau drei Einzelwerten. Erst nach Eingabe aller drei Werte kann sie abgeschlossen werden.

**AC-003 – Eingabevalidierung**

Es können ausschließlich ganzzahlige Peak-Flow-Werte zwischen 1 und 800 l/min eingegeben und übernommen werden.

**AC-004 – Vorbelegung**

Bei einer neuen Messung ist der höchste Wert der letzten vollständig gespeicherten Messung automatisch vorausgewählt.

**AC-005 – Bestwertermittlung**

Der höchste der drei Einzelwerte wird automatisch als aktueller Peak-Flow-Wert ermittelt.

**AC-006 – Ergebnisbewertung**

Nach Abschluss der Messung wird eine Ergebnisansicht mit Peak-Flow-Wert, Ampelfarbe und textueller Statusmeldung angezeigt.

**AC-007 – Vollständige Speicherung**

Alle drei Einzelwerte sowie der ermittelte Höchstwert und der Zeitpunkt werden persistent gespeichert.

**AC-008 – Grafischer Verlauf**

Der zeitliche Verlauf der Peak-Flow-Bestwerte wird in einem Diagramm dargestellt. Die Ampelzonen sind im Diagramm eindeutig erkennbar.

**AC-009 – Historie**

Der Nutzer kann alle drei Einzelwerte einer gespeicherten Messung einsehen.

**AC-010 – Offline-Funktionalität**

Alle Kernfunktionen stehen ohne Internetverbindung oder gekoppeltes Smartphone zur Verfügung.

## Nicht Bestandteil des MVP

- Automatische Messwerterfassung über Bluetooth-Messgeräte.
- Cloud-Synchronisation.
- Eigene Smartphone-App.
- Synchronisation als Gesundheitsmetrik mit Garmin Connect.
- FIT-, TCX- oder CSV-Export.
- Automatische Erinnerungen.
- Medizinische Therapie- oder Medikamentenempfehlungen.

## Technische Rahmenbedingungen

- Plattform: Garmin Connect IQ
- Sprache: Monkey C
- App-Typ: Watch App
- Speicherung: Lokale persistente Speicherung
- Betrieb: Offline-fähig
- Architektur: Trennung von Messwerterfassung, Bewertungslogik, Persistenz und Visualisierung

## Definition of Done

- Alle Akzeptanzkriterien sind erfüllt.
- Die App ist im Garmin Connect IQ Simulator lauffähig.
- Die App wurde auf einem unterstützten Garmin-Gerät getestet.
- Die Berechnung der Ampelzonen ist getestet.
- Die Eingabevalidierung funktioniert zuverlässig.
- Die drei Einzelwerte jeder Messung werden dauerhaft gespeichert.
- Das Diagramm stellt Messwerte und Ampelzonen korrekt dar.
- Die Bedienung ist auf dem Zielgerät praktikabel.</WritingBlock>

## Beispiel: Grafische Darstellung

So könnte die Verlaufsgrafik fachlich aussehen. Die Werte sind Beispieldaten mit einem persönlichen Bestwert von 600 l/min.

{@body const [scheme,setScheme] = DIL.useState("percent")}
{@body const [best,setBest] = DIL.useState(600)}
{@body const [yellow,setYellow] = DIL.useState(300)}
{@body const [green,setGreen] = DIL.useState(480)}
{@body const low = scheme==="percent"?best*.5:yellow}
{@body const high = scheme==="percent"?best*.8:green}
{@body const values=[510,490,460,475,420,530,505]}
<box border radius="xl" padding={3} gap={3}>
  <segmented-control block={true} size="md" value={scheme} onChange={setScheme} options={[{label:"Prozentual",value:"percent"},{label:"Manuell",value:"manual"}]}/>
  {#if scheme==="percent"}
    <row align="center" justify="between">
      <text weight="medium" size="sm">Persönlicher Bestwert</text>
      <row align="center" gap={2}>
        <button size="sm" variant="outline" color="secondary" onClick={()=>setBest(Math.max(100,best-10))}><icon name="minus"/></button>
        <text weight="medium" tabularNums>{best} l/min</text>
        <button size="sm" variant="outline" color="secondary" onClick={()=>setBest(Math.min(800,best+10))}><icon name="plus"/></button>
      </row>
    </row>
  {:else}
    <text color="secondary" size="xs">Individuelle Schwellenwerte (Beispiel)</text>
    <row align="center" justify="between">
      <text size="sm">Gelb ab {yellow} l/min</text>
      <row gap={1}>
        <button size="sm" variant="outline" color="secondary" disabled={yellow<=1} onClick={()=>setYellow(Math.max(1,yellow-10))}><icon name="minus"/></button>
        <button size="sm" variant="outline" color="secondary" disabled={yellow+10>=green} onClick={()=>setYellow(yellow+10)}><icon name="plus"/></button>
      </row>
    </row>
    <row align="center" justify="between">
      <text size="sm">Grün ab {green} l/min</text>
      <row gap={1}>
        <button size="sm" variant="outline" color="secondary" disabled={green-10<=yellow} onClick={()=>setGreen(green-10)}><icon name="minus"/></button>
        <button size="sm" variant="outline" color="secondary" disabled={green>=800} onClick={()=>setGreen(Math.min(800,green+10))}><icon name="plus"/></button>
      </row>
    </row>
  {/if}
  <box gap={1}>
    <row align="center" justify="between">
      **Peak-Flow-Verlauf**
      <text color="secondary" size="xs">l/min</text>
    </row>
    <svg viewBox="0 0 340 218" width="100%" xmlns="http://www.w3.org/2000/svg">
      <rect x="40" y={12+(800-high)/800*166} width="285" height={high/800*166} fill="#16a34a" fillOpacity=".17"/>
      <rect x="40" y={12+(800-low)/800*166} width="285" height={(low>high?0:high-low)/800*166} fill="#eab308" fillOpacity=".19"/>
      <rect x="40" y={12+(800-0)/800*166} width="285" height={low/800*166} fill="#ef4444" fillOpacity=".15"/>
      {#each [0,200,400,600,800] as v}
        <line x1="40" x2="325" y1={178-v/800*166} y2={178-v/800*166} stroke="currentColor" strokeOpacity=".12"/>
        <text x="32" y={182-v/800*166} fontSize="10" textAnchor="end" fill="currentColor">{v}</text>
      {/each}
      <line x1="40" y1={178-high/800*166} x2="325" y2={178-high/800*166} stroke="#16a34a" strokeDasharray="4 3" strokeWidth="1.5"/>
      <line x1="40" y1={178-low/800*166} x2="325" y2={178-low/800*166} stroke="#d6a10b" strokeDasharray="4 3" strokeWidth="1.5"/>
      <polyline points={values.map((v,i)=>`${52+i*43},${178-v/800*166}`).join(" ")} fill="none" stroke="currentColor" strokeWidth="2.2" strokeLinejoin="round"/>
      {#each values as v,i}
        <circle cx={52+i*43} cy={178-v/800*166} r="4.5" fill={v>=high?"#16a34a":v>=low?"#eab308":"#ef4444"} stroke="currentColor" strokeWidth=".6"/>
        <text x={52+i*43} y="197" textAnchor="middle" fill="currentColor" fontSize="10">{i+1}</text>
      {/each}
      <text x="183" y="213" textAnchor="middle" fontSize="10" fill="currentColor">Messung</text>
    </svg>
    <row justify="center" gap={3} wrap="wrap">
      <row align="center" gap={1}><box background="#16a34a" size="10px" radius="sm"/><text size="xs">Grün ≥ {high}</text></row>
      <row align="center" gap={1}><box background="#eab308" size="10px" radius="sm"/><text size="xs">Gelb ≥ {low}</text></row>
      <row align="center" gap={1}><box background="#ef4444" size="10px" radius="sm"/><text size="xs">Rot <escape><</escape> {low}</text></row>
    </row>
  </box>
  <caption>Interaktive Konzeptdarstellung, noch kein Garmin-Watch-UI. Jede Markierung repräsentiert den höchsten Wert einer Dreifachmessung.</caption>
</box>

## Eine fachliche Ergänzung würde ich noch empfehlen

Bei einer Änderung des Ampelschemas sollten die **historischen Messwerte unverändert bleiben**. Die Verlaufsgrafik kann sie anhand der aktuell konfigurierten Grenzen neu einfärben.

Für die spätere Nachvollziehbarkeit wäre es außerdem sinnvoll, das zum Messzeitpunkt verwendete Ampelmodell einschließlich seiner Grenzwerte mitzuspeichern. So lässt sich auch später rekonstruieren, wie eine Messung ursprünglich bewertet wurde.

Eine weitere kleine Anpassung: Statt „Alles OK“ würde ich im grünen Bereich eher **„Peak Flow im grünen Bereich“** anzeigen. Das ist präziser, weil ein guter Peak-Flow-Wert allein nicht garantiert, dass gesundheitlich alles in Ordnung ist.

## User

Ja arbeite deine Fachliche empfehlungen aufjedenfall mit ein, das ist defnitiv wichtig und richtig. Eine gespeicherte Aktivität im garmin soll auch immer den Titel: "Peak Flow" haben. Und erstelle mir das ganze auf english

## Assistant

Here is the updated English version of **US-001 – Peak Flow Tracker MVP**, including the historical evaluation rules, preservation of the original zone configuration, and the Garmin activity title **“Peak Flow”**.

I've also distinguished between locally stored measurements and Garmin activities so that both requirements are clearly defined.

<WritingBlock id="58321" variant="document"># US-001 – Initial MVP: Peak Flow Tracker

## User Story

**As a** Garmin smartwatch user,  
**I want to** record three consecutive peak expiratory flow (PEF) measurements, automatically evaluate the highest value against my personal traffic-light thresholds, and visualize my measurement history,  
**so that I can** monitor changes in my respiratory function over time and identify measurements outside my configured ranges.

## Goal

Develop a standalone Garmin Connect IQ Watch App for recording, evaluating, storing, and visualizing peak expiratory flow measurements.

The application must provide a simple, intuitive experience optimized for Garmin smartwatches and support offline operation.

Each completed measurement session consists of exactly three individual PEF readings. The highest reading represents the current peak flow result.

## Functional Requirements

### FR-001 – Traffic-Light Zone Configuration

The application must support two configurable evaluation modes.

**Mode A – Percentage-Based Evaluation**

The user configures their personal best peak flow value in l/min.

The application automatically calculates the traffic-light thresholds:

| Zone | Threshold | Interpretation |
|---|---|---|
| Green | ≥ 80% of personal best | Within configured green zone |
| Yellow | ≥ 50% and < 80% | Below green zone |
| Red | < 50% | Below yellow zone |

The personal best value must be a positive integer between 1 and 800 l/min.

**Mode B – Manually Configured Thresholds**

The user can manually configure the traffic-light thresholds, for example, based on values provided by their physician.

The following thresholds must be configurable:

- Green zone lower threshold (l/min).
- Yellow zone lower threshold (l/min).

The red zone includes all values below the yellow threshold.

Validation rules:

- Thresholds must be positive integers.
- Thresholds must not exceed 800 l/min.
- The green threshold must be greater than the yellow threshold.
- The configured ranges must not overlap or contain gaps.

**General Behavior**

- The user can switch between both configuration modes.
- The active configuration determines the evaluation of new measurements.
- Changes to the configuration must not modify previously recorded measurement values.
- Historical measurements must retain their original evaluation configuration.

### FR-002 – Peak Flow Measurement Entry

A complete measurement session always consists of exactly three individual PEF readings.

- The user enters three readings consecutively.
- Values are entered in l/min.
- Only positive integers between 1 and 800 are accepted.
- Invalid values cannot be confirmed.
- The application displays the current progress: Reading 1/3, 2/3, and 3/3.
- Previously entered readings can be corrected before completing the session.
- An incomplete session must not be stored as a completed measurement.

**Automatic Value Preselection**

When starting a new measurement session:

- The highest reading from the most recently completed measurement session is automatically preselected.
- The same value is used as the initial suggestion for each of the three reading inputs.
- The user can modify the suggested value at any time.
- If no previous measurement exists, the input starts without a suggested value.

Preselected values are not automatically considered confirmed readings.

### FR-003 – Current Peak Flow Determination

After all three readings have been entered, the application automatically determines the highest reading.

This value represents the current peak flow result.

Example:

| Reading | Value |
|---|---:|
| Reading 1 | 450 l/min |
| Reading 2 | 480 l/min |
| Reading 3 | 465 l/min |
| **Current Peak Flow** | **480 l/min** |

Rules:

- The highest individual reading determines the result.
- No average is calculated for traffic-light evaluation.
- All three individual readings must be preserved.
- The result is evaluated against the active traffic-light configuration.

### FR-004 – Measurement Evaluation and Result Screen

After completing all three readings, the application displays a measurement result screen.

The result screen includes:

- Highest recorded PEF value in l/min.
- Traffic-light zone.
- Clearly visible zone color.
- Short textual status message.
- Percentage of personal best when percentage-based evaluation is active.

**Status Messages**

| Zone | Message |
|---|---|
| Green | "Peak Flow within green zone" |
| Yellow | "Peak Flow within yellow zone" |
| Red | "Peak Flow within red zone" |

The application must avoid statements such as "Everything is OK" because a peak flow reading alone cannot determine a person's overall respiratory health.

The traffic-light evaluation is informational and does not replace medical advice or an individualized asthma action plan.

### FR-005 – Measurement Persistence

Every completed measurement session must be stored persistently.

Each stored session contains:

- Unique measurement identifier.
- Date and time of the measurement.
- Reading 1 (l/min).
- Reading 2 (l/min).
- Reading 3 (l/min).
- Highest reading (l/min).
- Evaluation mode used.
- Effective traffic-light thresholds at the time of measurement.
- Original traffic-light zone classification.

For percentage-based evaluation, the personal best value used for the calculation must also be preserved.

**Historical Integrity**

- All three original readings must remain unchanged when the user modifies their traffic-light configuration.
- The original evaluation configuration must be preserved for every measurement session.
- The original traffic-light classification must remain available for historical review.
- Existing measurements must not be silently overwritten or reclassified when configuration settings change.

Measurement data and settings must survive application restarts.

### FR-006 – Measurement History and Graph

The application provides a graphical representation of historical peak flow measurements.

**Graph Requirements**

- X-axis: Measurement date and time.
- Y-axis: Peak flow in l/min.
- Each completed session is represented by its highest individual reading.
- Multiple measurements per day are supported.
- Measurement points are displayed chronologically.
- Traffic-light zones are visualized using colored background regions.
- The user can identify the zone in which each measurement falls.

**Traffic-Light Visualization**

The graph uses the currently active traffic-light configuration to determine its colored background regions.

Historical measurement points may be visually classified according to the current thresholds for comparison.

However:

- Original measurement values must never change.
- The original traffic-light classification must remain preserved.
- A historical measurement must not lose its original evaluation information.
- The application must clearly distinguish between the original classification and any classification recalculated using current thresholds.

This ensures that changes to the user's personal best or physician-defined thresholds do not destroy historical context.

### FR-007 – Measurement History Details

The user can browse previously completed measurement sessions.

Each history entry provides:

- Measurement date and time.
- All three individual readings.
- Highest reading.
- Original traffic-light classification.
- Original evaluation configuration.

When the current traffic-light configuration differs from the configuration used at measurement time, the application must preserve the original classification and make it possible to distinguish it from the current evaluation.

### FR-008 – Garmin Activity Recording

Each completed peak flow measurement session must also be recorded as a Garmin activity, where supported by the Connect IQ recording APIs.

**Activity Requirements**

- The activity title must always be exactly **"Peak Flow"**.
- The activity must be associated with the completed measurement session.
- The activity must not be created before all three readings have been confirmed.
- The local measurement data remains the authoritative source for all three readings and their evaluation.
- Activity recording must not modify or discard locally stored measurement data.

**Activity Naming**

The application must consistently use the following activity title:

`Peak Flow`

No automatically generated timestamps, measurement values, or additional text may be appended to the title by the application.

**Platform Considerations**

Garmin Connect IQ may impose limitations on activity types, custom data fields, activity naming, and synchronization.

The implementation must use the supported Garmin APIs and must not assume that arbitrary PEF readings can be displayed as native Garmin Connect health metrics.

If the Garmin platform does not support the exact activity title or required recording behavior, this limitation must be documented and verified on the target device.

### FR-009 – User Interface

The application must provide a minimal and intuitive interface optimized for Garmin smartwatches.

The main interface provides:

- Last recorded peak flow result.
- Traffic-light status of the last measurement.
- Quick access to start a new measurement.
- Measurement history.
- Graphical measurement trend.
- Traffic-light configuration.

**Interaction Principles**

- Minimize the number of interactions required to complete a measurement.
- Use large, readable values.
- Provide clear visual feedback.
- Support the input capabilities of the target Garmin device.
- Avoid unnecessary confirmation screens.
- Ensure traffic-light zones remain identifiable through text in addition to color.

## Acceptance Criteria

**AC-001 – Percentage-Based Configuration**

Given a configured personal best value, the application correctly calculates green, yellow, and red thresholds.

**AC-002 – Manual Threshold Configuration**

The user can configure custom green and yellow thresholds. Invalid or overlapping ranges are rejected.

**AC-003 – Three-Reading Measurement**

A completed measurement session contains exactly three confirmed individual readings.

**AC-004 – Input Validation**

Only integer values between 1 and 800 l/min can be confirmed.

**AC-005 – Automatic Preselection**

The highest reading from the most recently completed session is automatically suggested for each new reading input.

**AC-006 – Highest Reading Determination**

The application correctly identifies the highest of the three readings as the current peak flow result.

**AC-007 – Result Evaluation**

After completing a session, the application displays the highest reading, its traffic-light zone, and an appropriate status message.

**AC-008 – Complete Measurement Storage**

All three readings, the highest value, timestamp, original zone, and evaluation configuration are stored persistently.

**AC-009 – Historical Evaluation Integrity**

Changing the traffic-light configuration does not modify historical measurement values, original thresholds, or original zone classifications.

**AC-010 – Graphical Measurement History**

The graph displays historical peak flow results and visually represents the traffic-light zones using the currently active configuration.

**AC-011 – Historical Classification**

When a historical measurement is evaluated using current thresholds, its original classification remains accessible and distinguishable.

**AC-012 – Measurement Details**

The user can inspect all three individual readings and the original evaluation details of a previously recorded measurement.

**AC-013 – Garmin Activity Title**

When an activity is created successfully, the application requests the exact activity title "Peak Flow" using the available Garmin APIs.

**AC-014 – Activity Recording**

A completed measurement session triggers the supported Garmin activity recording workflow. Local measurement storage remains independent of activity recording success.

**AC-015 – Offline Operation**

Measurement entry, evaluation, local storage, history, and graph visualization work without an internet connection or paired smartphone.

**AC-016 – Persistence**

Measurements and configuration settings remain available after closing and restarting the application.

## Out of Scope for MVP

- Automatic measurement acquisition from external peak flow meters.
- Cloud synchronization or custom backend services.
- Dedicated smartphone companion application.
- Native Garmin Connect health metric integration.
- Manual FIT, TCX, or CSV export.
- Automatic measurement reminders.
- Advanced statistical analysis.
- Medication tracking.
- Medical treatment recommendations.

## Technical Constraints

- Platform: Garmin Connect IQ
- Programming language: Monkey C
- Application type: Watch App
- Storage: Persistent local Connect IQ storage
- Activity integration: Supported Garmin activity recording APIs
- Operation: Offline-first
- Target devices: Compatible Garmin smartwatches

The implementation should separate the following responsibilities:

- Measurement entry and validation.
- Measurement session management.
- Traffic-light configuration and evaluation.
- Persistent measurement storage.
- Historical evaluation management.
- Graph visualization.
- Garmin activity recording.

## Definition of Done

- All acceptance criteria are implemented and verified.
- The application runs successfully in the Garmin Connect IQ Simulator.
- The core functionality is tested on at least one compatible Garmin device.
- Both traffic-light evaluation modes are tested.
- Boundary conditions for input values and thresholds are verified.
- All three readings are stored reliably.
- Historical measurements retain their original evaluation context.
- The graph correctly visualizes measurement results and traffic-light zones.
- Garmin activity recording and naming behavior are tested on the target device.
- Any platform limitations affecting the exact "Peak Flow" activity title are documented.
- The application remains functional when Garmin activity recording fails.
- The source code is version-controlled and build instructions are documented.</WritingBlock>

## Important implementation note

The Garmin activity requirement is now included, but **the exact title “Peak Flow” in Garmin Connect is not yet guaranteed**. Garmin's recording APIs and Garmin Connect may handle activity names differently depending on the device and activity type. This needs a small technical proof of concept before we consider AC-013 fully achievable.

I would also make **local storage the source of truth**. That way, even if activity recording or Garmin Connect synchronization fails, the three readings, original thresholds, and historical classifications remain intact.

The updated story is suitable as the starting point for a spec-driven implementation, with the Garmin activity integration treated as an explicit technical validation item.

## User

also each save activity only stores the three measured values

## Assistant

Agreed. Each saved Garmin activity must contain **only the three individual measured Peak Flow values**. The highest value, traffic-light classification, and thresholds are derived or managed locally and must not be stored as additional activity measurement values.

The following sections replace the corresponding requirements in **US-001**.

<WritingBlock id="58321" variant="document">### FR-008 – Garmin Activity Recording

Each completed Peak Flow measurement session must be saved as a Garmin activity.

**Activity Requirements**

- The activity title must always be exactly **"Peak Flow"**.
- Each activity represents exactly one completed measurement session.
- Each activity contains exactly three Peak Flow measurement values in l/min.
- The values correspond to Reading 1, Reading 2, and Reading 3, preserving their original order.
- No additional Peak Flow values, calculated averages, or derived measurement values are stored in the activity.
- The highest reading is calculated from the three recorded values when needed.
- The activity must only be saved after all three readings have been confirmed.
- The activity must not require GPS or location tracking.
- Local measurement storage remains independent of Garmin activity recording.

**Example Activity**

Title: `Peak Flow`

| Measurement | Value |
|---|---:|
| Reading 1 | 450 l/min |
| Reading 2 | 480 l/min |
| Reading 3 | 465 l/min |

The current Peak Flow result is derived as `max(450, 480, 465) = 480 l/min`.

**Platform Considerations**

The implementation must verify whether Garmin Connect IQ supports recording the three individual PEF values as custom activity data fields and whether these values remain accessible after synchronization with Garmin Connect.

The activity title must be requested as "Peak Flow". Any Garmin platform restrictions affecting the final displayed activity name must be documented.

### AC-013 – Garmin Activity Title

Each successfully recorded Garmin activity uses the requested title "Peak Flow", subject to verified Garmin platform capabilities.

### AC-014 – Garmin Activity Measurement Data

Given a completed measurement session containing three readings, when the Garmin activity is saved:

- Exactly three individual Peak Flow values are recorded.
- Their original order is preserved.
- No fourth Peak Flow value is added.
- No calculated highest value or average is stored as an additional measurement value.
- The highest Peak Flow value can be reconstructed from the three readings.

### AC-015 – Independent Local Persistence

The local measurement history stores all three readings, the derived highest value, the original evaluation configuration, and the original traffic-light classification.

A Garmin activity recording failure must not cause the locally stored measurement session to be lost.</WritingBlock>

One important distinction: Garmin may still include mandatory activity metadata, such as timestamps and activity type. **Exactly three values** therefore refers specifically to the Peak Flow measurement data, not the entire activity file.

## User

ok - create final description

## Assistant

<WritingBlock id="58321" variant="document"># US-001 – Peak Flow Tracker: Initial MVP

**Project:** GCIQ-PeakFlowTracker  
**Platform:** Garmin Connect IQ  
**Application Type:** Watch App  
**Priority:** High  
**Status:** Ready for Implementation

---

## 1. User Story

**As a** Garmin smartwatch user,  
**I want to** record three consecutive Peak Expiratory Flow (PEF) measurements, automatically evaluate the highest reading against my personal traffic-light thresholds, and review my measurement history,  
**so that I can** monitor my respiratory function over time and identify changes in my peak flow measurements.

## 2. Goal

Develop a lightweight, standalone Garmin Connect IQ application that allows users to record, evaluate, store, and visualize Peak Expiratory Flow measurements directly on their Garmin smartwatch.

The application must provide an intuitive user experience, require minimal interaction, and work independently of a smartphone or internet connection.

Each measurement session consists of exactly three individual readings. The highest reading represents the current Peak Flow result.

Each completed session must also be recorded as a Garmin activity titled **"Peak Flow"**, containing exactly the three individual measurement values.

## 3. Functional Requirements

### FR-001 – Traffic-Light Configuration

The application must support two evaluation modes.

**Mode A – Percentage-Based Evaluation**

The user configures their personal best Peak Flow value in l/min.

The application automatically calculates the traffic-light thresholds.

| Zone | Range | Description |
|---|---|---|
| Green | ≥ 80% | Within green zone |
| Yellow | ≥ 50% and < 80% | Within yellow zone |
| Red | < 50% | Within red zone |

Requirements:

- Personal best must be an integer between 1 and 800 l/min.
- Thresholds are calculated automatically.
- The user can modify the personal best at any time.

**Mode B – Manually Configured Thresholds**

The user can define individual thresholds, for example, based on recommendations from their physician.

Required settings:

- Green zone lower threshold.
- Yellow zone lower threshold.

Validation rules:

- Thresholds must be integers between 1 and 800 l/min.
- The green threshold must be greater than the yellow threshold.
- Values at or above the green threshold belong to the green zone.
- Values below the green threshold but at or above the yellow threshold belong to the yellow zone.
- Values below the yellow threshold belong to the red zone.

**General Behavior**

- The user can switch between evaluation modes.
- The active configuration is used for new measurements.
- Configuration changes must not modify historical measurement values or their original evaluation results.

### FR-002 – Measurement Entry

Each completed measurement session consists of exactly three individual readings.

Requirements:

- The user enters three readings consecutively.
- Values are entered in l/min.
- Valid input range: 1–800 l/min.
- Only positive integers are accepted.
- Invalid values cannot be confirmed.
- The application displays the current progress: 1/3, 2/3, and 3/3.
- Previously entered values can be corrected before completing the session.
- Incomplete sessions must not be saved as completed measurements.

**Automatic Value Preselection**

When starting a new measurement session:

- The highest reading from the most recently completed session is automatically preselected.
- This value is suggested for each of the three reading inputs.
- The user can modify the suggested value.
- Suggested values must be explicitly confirmed.
- If no previous session exists, the input starts without a preselected value.

### FR-003 – Peak Flow Result Calculation

After all three readings have been confirmed, the application determines the highest individual value.

This value represents the current Peak Flow result.

Example:

| Reading | Value |
|---|---:|
| Reading 1 | 450 l/min |
| Reading 2 | 480 l/min |
| Reading 3 | 465 l/min |
| **Current Peak Flow** | **480 l/min** |

Rules:

- The highest individual reading determines the result.
- No average is used for evaluation.
- All three readings must be preserved.
- The highest reading is evaluated against the active traffic-light configuration.

### FR-004 – Measurement Evaluation

After completing all three readings, the application displays a result screen.

The result screen must show:

- Highest Peak Flow value in l/min.
- Traffic-light zone.
- Clearly visible zone color.
- Short textual status message.
- Percentage of personal best when percentage-based evaluation is active.

**Status Messages**

| Zone | Message |
|---|---|
| Green | Peak Flow within green zone |
| Yellow | Peak Flow within yellow zone |
| Red | Peak Flow within red zone |

The application must not display general health statements such as "Everything is OK".

The traffic-light evaluation is informational and does not replace medical advice or an individualized asthma action plan.

### FR-005 – Local Measurement Storage

Every completed measurement session must be stored persistently on the device.

Each locally stored session contains:

- Unique measurement identifier.
- Measurement date and time.
- Reading 1 in l/min.
- Reading 2 in l/min.
- Reading 3 in l/min.
- Highest reading in l/min.
- Evaluation mode used.
- Effective traffic-light thresholds.
- Original traffic-light classification.
- Personal best used for evaluation, when applicable.

Requirements:

- All three readings must always be preserved.
- Data must survive application restarts.
- Measurements must be stored chronologically.
- Multiple measurements per day must be supported.
- Local measurement storage must not depend on successful Garmin activity recording.

### FR-006 – Historical Evaluation Integrity

Historical measurements must retain their original evaluation context.

Requirements:

- Original measurement values must never change when the traffic-light configuration is modified.
- The evaluation mode and effective thresholds used at measurement time must be preserved.
- The original traffic-light classification must remain available.
- Historical measurements must not be silently overwritten or reclassified.

**Reevaluation Using Current Thresholds**

The application may evaluate historical readings against the currently active traffic-light configuration for comparison.

However:

- The original classification must remain unchanged.
- The original evaluation configuration must remain accessible.
- Any classification calculated using current thresholds must be distinguishable from the original classification.

This ensures that historical measurements remain meaningful even when a physician changes the user's recommended thresholds.

### FR-007 – Measurement History and Graph

The application must provide a graphical representation of the Peak Flow measurement history.

**Graph Requirements**

- X-axis: Measurement date and time.
- Y-axis: Peak Flow value in l/min.
- Each completed session is represented by its highest individual reading.
- Measurements are displayed chronologically.
- Multiple measurements per day are supported.
- Traffic-light zones are visualized as colored background regions.
- Zone boundaries are determined by the currently active traffic-light configuration.
- Measurement points must be clearly visible within their corresponding zones.

**Historical Classification**

The graph uses the currently active thresholds for its colored background regions.

Historical measurement points can be classified using these current thresholds for visual comparison.

The original classification must remain preserved and accessible through the measurement details.

### FR-008 – Measurement History Details

The user must be able to browse previously completed measurement sessions.

Each history entry must provide:

- Measurement date and time.
- All three individual readings.
- Highest reading.
- Original traffic-light classification.
- Original evaluation configuration.

If the current traffic-light configuration differs from the original configuration, the application must distinguish between the original and current classifications.

### FR-009 – Garmin Activity Recording

Each completed measurement session must be recorded as a Garmin activity using the supported Garmin Connect IQ recording APIs.

**Activity Requirements**

- The requested activity title must always be exactly **"Peak Flow"**.
- Each activity represents exactly one completed measurement session.
- Each activity contains exactly three individual Peak Flow measurement values.
- The original order of the three readings must be preserved.
- No calculated average or additional derived Peak Flow value is stored as a measurement value.
- The highest reading can be reconstructed from the three stored values.
- An activity must only be created after all three readings have been confirmed.
- GPS or location tracking must not be required.
- Local measurement storage must remain independent of activity recording.

**Example Garmin Activity**

Activity title: `Peak Flow`

| Measurement | Value |
|---|---:|
| Reading 1 | 450 l/min |
| Reading 2 | 480 l/min |
| Reading 3 | 465 l/min |

Only these three Peak Flow values are stored as measurement data.

Mandatory Garmin activity metadata, such as timestamps, activity type, or other platform-required information, is permitted.

**Platform Compatibility**

The implementation must verify that the supported Garmin Connect IQ APIs allow the three individual PEF values to be recorded and retained as custom activity data.

The application must request the activity title "Peak Flow".

Any Garmin platform restrictions affecting the final activity name, activity type, custom data fields, or Garmin Connect visualization must be documented.

### FR-010 – User Interface

The application must provide a minimal, intuitive interface optimized for Garmin smartwatches.

**Main Screen**

- Last recorded Peak Flow result.
- Traffic-light status of the last measurement.
- Start new measurement.
- Measurement history and graph.
- Settings.

**Measurement Workflow**

1. Start a new measurement.
2. Enter or confirm Reading 1.
3. Enter or confirm Reading 2.
4. Enter or confirm Reading 3.
5. Display the calculated Peak Flow result and traffic-light evaluation.
6. Save the completed measurement session locally and record the Garmin activity.

**UI Principles**

- Minimize required user interactions.
- Use large and readable measurement values.
- Provide clear visual feedback.
- Support the input capabilities of the target Garmin device.
- Avoid unnecessary confirmation screens.
- Display zone names alongside colors for accessibility.

## 4. Acceptance Criteria

**AC-001 – Percentage-Based Configuration**

Given a configured personal best value, the application correctly calculates the traffic-light thresholds and assigns measurements to the corresponding zones.

**AC-002 – Manual Threshold Configuration**

The user can configure custom green and yellow thresholds. Invalid threshold configurations are rejected.

**AC-003 – Three-Reading Measurement**

A completed measurement session contains exactly three confirmed individual readings.

**AC-004 – Input Validation**

Only integer values between 1 and 800 l/min can be confirmed.

**AC-005 – Automatic Preselection**

The highest reading from the most recently completed measurement session is automatically suggested for each new reading input.

**AC-006 – Peak Flow Calculation**

The highest of the three individual readings is correctly identified as the current Peak Flow result.

**AC-007 – Result Evaluation**

After completing a measurement session, the application displays the highest reading, traffic-light zone, and corresponding status message.

**AC-008 – Complete Local Storage**

All three readings, highest value, timestamp, original evaluation configuration, and original classification are stored persistently.

**AC-009 – Historical Integrity**

Changing the traffic-light configuration does not modify historical measurement values, original thresholds, or original classifications.

**AC-010 – Graphical History**

The graph displays historical Peak Flow results and visually represents the traffic-light zones using the currently active configuration.

**AC-011 – Historical Classification**

When historical readings are evaluated using current thresholds, their original classifications remain accessible and distinguishable.

**AC-012 – Measurement Details**

The user can inspect all three readings and the original evaluation configuration of any stored measurement session.

**AC-013 – Garmin Activity Title**

The application requests the exact activity title "Peak Flow" for every recorded activity.

The displayed title must be verified on the target Garmin device and in Garmin Connect.

**AC-014 – Garmin Activity Measurement Data**

Each successfully recorded Garmin activity contains exactly three individual Peak Flow measurement values, preserving their original order.

No additional calculated Peak Flow values are stored as measurement data.

**AC-015 – Independent Local Persistence**

A Garmin activity recording failure must not cause the locally stored measurement session to be lost.

**AC-016 – Offline Operation**

Measurement entry, evaluation, local storage, history, and graph visualization work without an internet connection or paired smartphone.

**AC-017 – Data Persistence**

Measurements and configuration settings remain available after closing and restarting the application.

## 5. Out of Scope for MVP

- Automatic measurement acquisition from external Peak Flow meters.
- Cloud synchronization or a custom backend.
- Dedicated smartphone companion application.
- Native Garmin Connect health metric integration.
- Manual FIT, TCX, or CSV export.
- Automatic measurement reminders.
- Advanced statistical analysis.
- Medication tracking.
- Medical treatment recommendations.

## 6. Technical Constraints

| Area | Technology / Requirement |
|---|---|
| Platform | Garmin Connect IQ |
| Programming Language | Monkey C |
| Application Type | Watch App |
| Local Storage | Connect IQ persistent storage |
| Activity Recording | Garmin Connect IQ activity recording APIs |
| Connectivity | Offline-first |
| Target Devices | Compatible Garmin smartwatches |

**Architecture**

The implementation should separate the following responsibilities:

- Measurement entry and validation.
- Measurement session management.
- Peak Flow result calculation.
- Traffic-light configuration and evaluation.
- Local persistence.
- Historical evaluation management.
- Graph visualization.
- Garmin activity recording.

## 7. Definition of Done

The MVP is considered complete when:

- All acceptance criteria are implemented and verified.
- The application runs successfully in the Garmin Connect IQ Simulator.
- The core functionality is tested on at least one compatible Garmin smartwatch.
- Both traffic-light configuration modes work correctly.
- Input validation and threshold boundary conditions are tested.
- All three individual readings are stored reliably.
- Historical measurements preserve their original evaluation context.
- The graph correctly displays Peak Flow results and traffic-light zones.
- Garmin activity recording is tested on the target device.
- Each Garmin activity contains exactly three Peak Flow measurement values.
- The activity title "Peak Flow" is verified, or any platform restriction is explicitly documented as an unresolved acceptance criterion.
- Local measurement storage works even if Garmin activity recording fails.
- The application is usable without an internet connection.
- Source code is version-controlled.
- Build and deployment instructions are documented.

## 8. Technical Validation Required

Before finalizing the Garmin activity integration, a technical proof of concept must verify:

1. Whether three individual PEF readings can be recorded using Connect IQ activity data fields.
2. Whether these values remain accessible after synchronization with Garmin Connect.
3. Whether the activity can be named exactly "Peak Flow".
4. Which activity type is supported without requiring GPS or other unrelated tracking.
5. Whether the target Garmin devices provide sufficient persistent storage and rendering capabilities for the required measurement history and graph.

Any identified limitations must be documented before the implementation is considered complete.</WritingBlock>

This is the consolidated English MVP specification, ready to use as the initial user story in your spec-driven development workflow.

## User

as markdown please

## Assistant

Here is the complete specification in Markdown format, ready to copy into your repository as `US-001-peak-flow-tracker-mvp.md`.

<WritingBlock id="58321" variant="document"># US-001 – Peak Flow Tracker: Initial MVP

**Project:** GCIQ-PeakFlowTracker  
**Platform:** Garmin Connect IQ  
**Application Type:** Watch App  
**Priority:** High  
**Status:** Ready for Implementation

---

## 1. User Story

**As a** Garmin smartwatch user,  
**I want to** record three consecutive Peak Expiratory Flow (PEF) measurements, automatically evaluate the highest reading against my personal traffic-light thresholds, and review my measurement history,  
**so that I can** monitor my respiratory function over time and identify changes in my peak flow measurements.

## 2. Goal

Develop a lightweight, standalone Garmin Connect IQ application that allows users to record, evaluate, store, and visualize Peak Expiratory Flow measurements directly on their Garmin smartwatch.

The application must provide an intuitive user experience, require minimal interaction, and work independently of a smartphone or internet connection.

Each measurement session consists of exactly three individual readings. The highest reading represents the current Peak Flow result.

Each completed session must also be recorded as a Garmin activity titled **"Peak Flow"**, containing exactly the three individual measurement values.

## 3. Functional Requirements

### FR-001 – Traffic-Light Configuration

The application must support two evaluation modes.

#### Mode A – Percentage-Based Evaluation

The user configures their personal best Peak Flow value in l/min.

The application automatically calculates the traffic-light thresholds.

| Zone | Range | Description |
|---|---|---|
| Green | ≥ 80% | Within green zone |
| Yellow | ≥ 50% and < 80% | Within yellow zone |
| Red | < 50% | Within red zone |

Requirements:

- Personal best must be an integer between 1 and 800 l/min.
- Thresholds are calculated automatically.
- The user can modify the personal best at any time.

#### Mode B – Manually Configured Thresholds

The user can define individual thresholds, for example, based on recommendations from their physician.

Required settings:

- Green zone lower threshold.
- Yellow zone lower threshold.

Validation rules:

- Thresholds must be integers between 1 and 800 l/min.
- The green threshold must be greater than the yellow threshold.
- Values at or above the green threshold belong to the green zone.
- Values below the green threshold but at or above the yellow threshold belong to the yellow zone.
- Values below the yellow threshold belong to the red zone.

#### General Behavior

- The user can switch between evaluation modes.
- The active configuration is used for new measurements.
- Configuration changes must not modify historical measurement values or their original evaluation results.

### FR-002 – Measurement Entry

Each completed measurement session consists of exactly three individual readings.

Requirements:

- The user enters three readings consecutively.
- Values are entered in l/min.
- Valid input range: 1–800 l/min.
- Only positive integers are accepted.
- Invalid values cannot be confirmed.
- The application displays the current progress: 1/3, 2/3, and 3/3.
- Previously entered values can be corrected before completing the session.
- Incomplete sessions must not be saved as completed measurements.

#### Automatic Value Preselection

When starting a new measurement session:

- The highest reading from the most recently completed session is automatically preselected.
- This value is suggested for each of the three reading inputs.
- The user can modify the suggested value.
- Suggested values must be explicitly confirmed.
- If no previous session exists, the input starts without a preselected value.

### FR-003 – Peak Flow Result Calculation

After all three readings have been confirmed, the application determines the highest individual value.

This value represents the current Peak Flow result.

Example:

| Reading | Value |
|---|---:|
| Reading 1 | 450 l/min |
| Reading 2 | 480 l/min |
| Reading 3 | 465 l/min |
| **Current Peak Flow** | **480 l/min** |

Rules:

- The highest individual reading determines the result.
- No average is used for evaluation.
- All three readings must be preserved.
- The highest reading is evaluated against the active traffic-light configuration.

### FR-004 – Measurement Evaluation

After completing all three readings, the application displays a result screen.

The result screen must show:

- Highest Peak Flow value in l/min.
- Traffic-light zone.
- Clearly visible zone color.
- Short textual status message.
- Percentage of personal best when percentage-based evaluation is active.

#### Status Messages

| Zone | Message |
|---|---|
| Green | Peak Flow within green zone |
| Yellow | Peak Flow within yellow zone |
| Red | Peak Flow within red zone |

The application must not display general health statements such as "Everything is OK".

The traffic-light evaluation is informational and does not replace medical advice or an individualized asthma action plan.

### FR-005 – Local Measurement Storage

Every completed measurement session must be stored persistently on the device.

Each locally stored session contains:

- Unique measurement identifier.
- Measurement date and time.
- Reading 1 in l/min.
- Reading 2 in l/min.
- Reading 3 in l/min.
- Highest reading in l/min.
- Evaluation mode used.
- Effective traffic-light thresholds.
- Original traffic-light classification.
- Personal best used for evaluation, when applicable.

Requirements:

- All three readings must always be preserved.
- Data must survive application restarts.
- Measurements must be stored chronologically.
- Multiple measurements per day must be supported.
- Local measurement storage must not depend on successful Garmin activity recording.

### FR-006 – Historical Evaluation Integrity

Historical measurements must retain their original evaluation context.

Requirements:

- Original measurement values must never change when the traffic-light configuration is modified.
- The evaluation mode and effective thresholds used at measurement time must be preserved.
- The original traffic-light classification must remain available.
- Historical measurements must not be silently overwritten or reclassified.

#### Reevaluation Using Current Thresholds

The application may evaluate historical readings against the currently active traffic-light configuration for comparison.

However:

- The original classification must remain unchanged.
- The original evaluation configuration must remain accessible.
- Any classification calculated using current thresholds must be distinguishable from the original classification.

This ensures that historical measurements remain meaningful even when a physician changes the user's recommended thresholds.

### FR-007 – Measurement History and Graph

The application must provide a graphical representation of the Peak Flow measurement history.

#### Graph Requirements

- X-axis: Measurement date and time.
- Y-axis: Peak Flow value in l/min.
- Each completed session is represented by its highest individual reading.
- Measurements are displayed chronologically.
- Multiple measurements per day are supported.
- Traffic-light zones are visualized as colored background regions.
- Zone boundaries are determined by the currently active traffic-light configuration.
- Measurement points must be clearly visible within their corresponding zones.

#### Historical Classification

The graph uses the currently active thresholds for its colored background regions.

Historical measurement points can be classified using these current thresholds for visual comparison.

The original classification must remain preserved and accessible through the measurement details.

### FR-008 – Measurement History Details

The user must be able to browse previously completed measurement sessions.

Each history entry must provide:

- Measurement date and time.
- All three individual readings.
- Highest reading.
- Original traffic-light classification.
- Original evaluation configuration.

If the current traffic-light configuration differs from the original configuration, the application must distinguish between the original and current classifications.

### FR-009 – Garmin Activity Recording

Each completed measurement session must be recorded as a Garmin activity using the supported Garmin Connect IQ recording APIs.

#### Activity Requirements

- The requested activity title must always be exactly **"Peak Flow"**.
- Each activity represents exactly one completed measurement session.
- Each activity contains exactly three individual Peak Flow measurement values.
- The original order of the three readings must be preserved.
- No calculated average or additional derived Peak Flow value is stored as a measurement value.
- The highest reading can be reconstructed from the three stored values.
- An activity must only be created after all three readings have been confirmed.
- GPS or location tracking must not be required.
- Local measurement storage must remain independent of activity recording.

#### Example Garmin Activity

Activity title: `Peak Flow`

| Measurement | Value |
|---|---:|
| Reading 1 | 450 l/min |
| Reading 2 | 480 l/min |
| Reading 3 | 465 l/min |

Only these three Peak Flow values are stored as measurement data.

Mandatory Garmin activity metadata, such as timestamps, activity type, or other platform-required information, is permitted.

#### Platform Compatibility

The implementation must verify that the supported Garmin Connect IQ APIs allow the three individual PEF values to be recorded and retained as custom activity data.

The application must request the activity title "Peak Flow".

Any Garmin platform restrictions affecting the final activity name, activity type, custom data fields, or Garmin Connect visualization must be documented.

### FR-010 – User Interface

The application must provide a minimal, intuitive interface optimized for Garmin smartwatches.

#### Main Screen

- Last recorded Peak Flow result.
- Traffic-light status of the last measurement.
- Start new measurement.
- Measurement history and graph.
- Settings.

#### Measurement Workflow

1. Start a new measurement.
2. Enter or confirm Reading 1.
3. Enter or confirm Reading 2.
4. Enter or confirm Reading 3.
5. Display the calculated Peak Flow result and traffic-light evaluation.
6. Save the completed measurement session locally and record the Garmin activity.

#### UI Principles

- Minimize required user interactions.
- Use large and readable measurement values.
- Provide clear visual feedback.
- Support the input capabilities of the target Garmin device.
- Avoid unnecessary confirmation screens.
- Display zone names alongside colors for accessibility.

## 4. Acceptance Criteria

**AC-001 – Percentage-Based Configuration**

Given a configured personal best value, the application correctly calculates the traffic-light thresholds and assigns measurements to the corresponding zones.

**AC-002 – Manual Threshold Configuration**

The user can configure custom green and yellow thresholds. Invalid threshold configurations are rejected.

**AC-003 – Three-Reading Measurement**

A completed measurement session contains exactly three confirmed individual readings.

**AC-004 – Input Validation**

Only integer values between 1 and 800 l/min can be confirmed.

**AC-005 – Automatic Preselection**

The highest reading from the most recently completed measurement session is automatically suggested for each new reading input.

**AC-006 – Peak Flow Calculation**

The highest of the three individual readings is correctly identified as the current Peak Flow result.

**AC-007 – Result Evaluation**

After completing a measurement session, the application displays the highest reading, traffic-light zone, and corresponding status message.

**AC-008 – Complete Local Storage**

All three readings, highest value, timestamp, original evaluation configuration, and original classification are stored persistently.

**AC-009 – Historical Integrity**

Changing the traffic-light configuration does not modify historical measurement values, original thresholds, or original classifications.

**AC-010 – Graphical History**

The graph displays historical Peak Flow results and visually represents the traffic-light zones using the currently active configuration.

**AC-011 – Historical Classification**

When historical readings are evaluated using current thresholds, their original classifications remain accessible and distinguishable.

**AC-012 – Measurement Details**

The user can inspect all three readings and the original evaluation configuration of any stored measurement session.

**AC-013 – Garmin Activity Title**

The application requests the exact activity title "Peak Flow" for every recorded activity.

The displayed title must be verified on the target Garmin device and in Garmin Connect.

**AC-014 – Garmin Activity Measurement Data**

Each successfully recorded Garmin activity contains exactly three individual Peak Flow measurement values, preserving their original order.

No additional calculated Peak Flow values are stored as measurement data.

**AC-015 – Independent Local Persistence**

A Garmin activity recording failure must not cause the locally stored measurement session to be lost.

**AC-016 – Offline Operation**

Measurement entry, evaluation, local storage, history, and graph visualization work without an internet connection or paired smartphone.

**AC-017 – Data Persistence**

Measurements and configuration settings remain available after closing and restarting the application.

## 5. Out of Scope for MVP

- Automatic measurement acquisition from external Peak Flow meters.
- Cloud synchronization or a custom backend.
- Dedicated smartphone companion application.
- Native Garmin Connect health metric integration.
- Manual FIT, TCX, or CSV export.
- Automatic measurement reminders.
- Advanced statistical analysis.
- Medication tracking.
- Medical treatment recommendations.

## 6. Technical Constraints

| Area | Technology / Requirement |
|---|---|
| Platform | Garmin Connect IQ |
| Programming Language | Monkey C |
| Application Type | Watch App |
| Local Storage | Connect IQ persistent storage |
| Activity Recording | Garmin Connect IQ activity recording APIs |
| Connectivity | Offline-first |
| Target Devices | Compatible Garmin smartwatches |

### Architecture

The implementation should separate the following responsibilities:

- Measurement entry and validation.
- Measurement session management.
- Peak Flow result calculation.
- Traffic-light configuration and evaluation.
- Local persistence.
- Historical evaluation management.
- Graph visualization.
- Garmin activity recording.

## 7. Definition of Done

The MVP is considered complete when:

- All acceptance criteria are implemented and verified.
- The application runs successfully in the Garmin Connect IQ Simulator.
- The core functionality is tested on at least one compatible Garmin smartwatch.
- Both traffic-light configuration modes work correctly.
- Input validation and threshold boundary conditions are tested.
- All three individual readings are stored reliably.
- Historical measurements preserve their original evaluation context.
- The graph correctly displays Peak Flow results and traffic-light zones.
- Garmin activity recording is tested on the target device.
- Each Garmin activity contains exactly three Peak Flow measurement values.
- The activity title "Peak Flow" is verified, or any platform restriction is explicitly documented as an unresolved acceptance criterion.
- Local measurement storage works even if Garmin activity recording fails.
- The application is usable without an internet connection.
- Source code is version-controlled.
- Build and deployment instructions are documented.

## 8. Technical Validation Required

Before finalizing the Garmin activity integration, a technical proof of concept must verify:

1. Whether three individual PEF readings can be recorded using Connect IQ activity data fields.
2. Whether these values remain accessible after synchronization with Garmin Connect.
3. Whether the activity can be named exactly "Peak Flow".
4. Which activity type is supported without requiring GPS or other unrelated tracking.
5. Whether the target Garmin devices provide sufficient persistent storage and rendering capabilities for the required measurement history and graph.

Any identified limitations must be documented before the implementation is considered complete.</WritingBlock>
