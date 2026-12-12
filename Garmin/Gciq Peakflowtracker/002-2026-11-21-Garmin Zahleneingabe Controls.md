---
title: "Garmin Zahleneingabe Controls"
project: "Gciq Peakflowtracker"
project_id: "g-p-6afdddb8f3ec81919521df3ec33ab6ac"
conversation_id: "6b016c46-a6c8-83ed-a5b9-75c7b9782265"
created_at: "2026-11-21T10:02:47.812Z"
updated_at: "2026-11-21T17:28:20.706Z"
source: "https://chatgpt.com/g/g-p-6afdddb8f3ec81919521df3ec33ab6ac/c/6b016c46-a6c8-83ed-a5b9-75c7b9782265"
---

# Garmin Zahleneingabe Controls

## User

wie kann ich auf einer garmin warch zur eingabe eine dreistelligen zahl, die eingabe komplett auf einem screen anzeigen, welche controls gibts?

## Assistant

Für deine Garmin-Watch-App mit **Connect IQ / Monkey C** gibt es mehrere Möglichkeiten, eine dreistellige Zahl (z. B. einen Peak-Flow-Wert von 450) direkt auf einem einzigen Bildschirm einzugeben.

Wichtig ist die Unterscheidung zwischen den **nativen Connect-IQ-Eingabedialogen** und einer **eigenen Touch-Oberfläche**.

Für deine Peak-Flow-App würde ich eine eigene Eingabemaske bevorzugen, bei der alle drei Ziffern gleichzeitig sichtbar und veränderbar sind.

## 1. Mögliche Eingabekonzepte

<box gap={3}>
  <row align=start gap={3}>
    <box flex="1">
      **Variante A – Drei Ziffern-Spinner**

      <text color="secondary" size="xs">Jede Ziffer separat erhöhen oder verringern.</text>
      <box background="#151B27" theme="dark" radius="xl" padding={3} gap={2} align=center>
        <row justify=center align=center gap={2}>
          {#each ["4","5","0"] as digit,i}
            <box flex="1" align=center gap={1}>
              <icon name="chevron-up" color="#65D5F7" size="lg"/>
              <box background="#303D51" radius="md" padding={2} width="100%" align=center>
                <title size="2xl" color="#FFFFFF" tabularNums>{digit}</title>
              </box>
              <icon name="chevron-down" color="#65D5F7" size="lg"/>
            </box>
          {/each}
        </row>
        <box background="#177D53" radius="full" padding={{x:5,y:2}}>
          <text color="#FFFFFF" weight="medium">Bestätigen</text>
        </box>
      </box>
    </box>
    <box flex="1">
      **Variante B – Ziffernblock**

      <text color="secondary" size="xs">Direkte Eingabe über ein numerisches Tastenfeld.</text>
      <box background="#151B27" theme="dark" radius="xl" padding={3} gap={2} align=center>
        <title color="#FFFFFF" size="xl" tabularNums>450</title>
        <grid columns={3} gap="4px">
          {#each ["1","2","3","4","5","6","7","8","9","⌫","0","✓"] as key}
            <grid-item>
              <box background={key==="✓"?"#177D53":"#303D51"} radius="md" height="30px" align=center justify=center>
                <text color="#FFFFFF" weight="medium">{key}</text>
              </box>
            </grid-item>
          {/each}
        </grid>
      </box>
    </box>
  </row>
  <caption>Konzeptionelle Layouts, keine nativen Garmin-Controls.</caption>
</box>

Die Spinner-Variante ist auf kleinen runden Displays meist leichter zu bedienen. Der Ziffernblock ermöglicht dagegen eine schnellere direkte Eingabe, benötigt aber mehr Platz.

## 2. Welche Controls bietet Garmin tatsächlich?

| Connect-IQ-Control | Zweck | Für deine Eingabe |
|---|---|---|
| `WatchUi.Picker` | Generischer Auswahldialog | Gut, aber geräteabhängiges Layout |
| `WatchUi.NumberPicker` | Zahlen für vordefinierte Kategorien | Nicht empfohlen, veraltet |
| `WatchUi.TextPicker` | Texteingabe | Nicht ideal für drei Ziffern |
| `WatchUi.Selectable` | Interaktive Elemente | Gut für eigene Eingabemaske |
| `WatchUi.Button` | Anklickbare Schaltflächen | Gut für Ziffernblock |
| `WatchUi.View` | Vollständig eigene Oberfläche | Maximale Kontrolle |

Garmins `Picker` kann mehrere auswählbare Werte verwalten, garantiert aber nicht, dass drei Ziffern nebeneinander in deinem gewünschten Layout erscheinen. <Cite refs={["turn406255search0","turn406255search2"]}/>

## 3. Meine Empfehlung für deine Peak-Flow-App

Ich würde **Variante A mit drei Ziffern-Spinnern** implementieren, allerdings mit folgenden Anpassungen:

- Initialwert: Der beste Wert der letzten Messung, beispielsweise `450`.
- Alle drei Ziffern sind gleichzeitig sichtbar.
- Tippen auf die Pfeile verändert die jeweilige Ziffer.
- Nur Werte von `1–800` zulassen.
- Ein Bestätigungsbutton übernimmt die vollständige Zahl.
- Optional: Bedienung über die physischen Tasten.

Technisch würde ich eine eigene `WatchUi.View` mit `WatchUi.InputDelegate` und `onTap()` erstellen. Für Uhren ohne Touchscreen kann man zusätzlich `onKey()` oder die Selectable-Navigation verwenden. <Cite ref="turn406255search1"/>

**Eine wichtige Frage:** Für welche Garmin-Uhr entwickelst du konkret? Beispielsweise Fenix 8, Forerunner 965 oder Venu 3?

Davon hängt ab, ob wir einen Touch-Ziffernblock, drei nebeneinanderliegende Spinner oder eine kombinierte Touch-/Tastensteuerung sinnvoll umsetzen können.

## User

ich möchte möglichs alle uhren unterstützen

## Assistant

Dann würde ich die Eingabe für deine **Garmin Peak-Flow-App bewusst geräteunabhängig entwickeln**.

Das Ziel sollte sein, möglichst viele Connect-IQ-Uhren zu unterstützen – unabhängig davon, ob sie einen Touchscreen, physische Tasten oder beides besitzen.

## Meine Empfehlung: Ein eigener 3-Digit-Picker

Statt eines Garmin-Standarddialogs würde ich einen eigenen Picker auf Basis von `WatchUi.View` implementieren.

Das Bedienkonzept:

- **Drei Ziffern gleichzeitig sichtbar**, beispielsweise `4 5 0`.
- Die aktuell ausgewählte Ziffer wird hervorgehoben.
- Mit UP/DOWN verändert man die ausgewählte Ziffer.
- Mit Touch kann man direkt eine Ziffer auswählen oder verändern.
- Der letzte Messwert ist bereits vorausgewählt.
- Die Eingabe wird auf den erlaubten Bereich von `1–800` begrenzt.

Damit können Touch- und Tasten-Uhren dieselbe Eingabelogik verwenden.

## 1. So würde ich die Bedienung festlegen

{@body const [value,setValue] = DIL.useState(450)}
{@body const [selected,setSelected] = DIL.useState(1)}
{@body const digits = String(value).padStart(3,"0").split("")}
{@body const changeDigit = (i,delta) => {const d=[...digits];d[i]=String((Number(d[i])+delta+10)%10);const n=Number(d.join(""));if(n>=1&&n<=800)setValue(n)}}
<box background="#151B27" theme="dark" radius="2xl" padding={3} gap={2} align=center>
  <text color="#AAB7CA" weight="medium" size="xs">PEAK FLOW · MEASUREMENT 1/3</text>
  <row justify=center align=center gap={2}>
    {#each digits as digit,i}
      <col key={i} align=center gap={1}>
        <button size="sm" variant="ghost" color="secondary" onClick={()=>{setSelected(i);changeDigit(i,1)}}><icon name="chevron-up"/></button>
        <pressable onClick={()=>setSelected(i)} background={selected===i?"#176A90":"#344154"} radius="md" padding={{x:3,y:2}}>
          <title size="2xl" color="#FFFFFF" tabularNums>{digit}</title>
        </pressable>
        <button size="sm" variant="ghost" color="secondary" onClick={()=>{setSelected(i);changeDigit(i,-1)}}><icon name="chevron-down"/></button>
      </col>
    {/each}
  </row>
  <text color="#AAB7CA" size="xs">L/min · Valid range: 1–800</text>
  <box background="#147D56" radius="full" padding={{x:6,y:2}}>
    <text color="#FFFFFF" weight="medium">Confirm {value}</text>
  </box>
</box>
<caption>Interaktive Konzeptvorschau: Pfeile verändern die Ziffern. Die Auswahl simuliert die Navigation mit Uhrentasten.</caption>

| Bedienung | Aktion |
|---|---|
| UP / DOWN | Ausgewählte Ziffer ändern |
| START / SELECT | Nächste Ziffer bzw. bestätigen |
| BACK | Vorherige Ziffer bzw. abbrechen |
| Touch | Ziffer auswählen, Pfeile betätigen |

Die konkrete Tastenbelegung muss je nach Garmin-Gerätefamilie angepasst werden.

## 2. Technische Architektur

Ich würde drei Komponenten vorsehen:

- `NumericInputModel` – Zahlenwert, aktive Ziffer, Validierung und Initialwert.
- `NumericInputView` – zeichnet die drei Ziffern abhängig von Displaygröße und -form.
- `NumericInputDelegate` – verarbeitet `onKey()` und optional `onTap()`.

Garmin unterstützt diese Eingabeereignisse über `WatchUi.InputDelegate`. Außerdem gibt es `setKeyToSelectableInteraction()` als Unterstützung für die Tastenbedienung von Selectables. <Cite refs={["turn915962search0","turn915962search1"]}/>

## 3. Gerätekompatibilität

| Gerätetyp | Umsetzung |
|---|---|
| Fenix / Epix | Touch + Tasten |
| Forerunner | Tasten, Touch sofern vorhanden |
| Venu / vívoactive | Touch, ergänzende Tasten |
| Instinct | Tasten, monochromes Layout |
| Ältere Connect-IQ-Uhren | Reduziertes Layout, soweit API und Hardware geeignet |

**Wichtig:** Nicht jede Garmin-Uhr unterstützt Connect IQ, und nicht jede Connect-IQ-Uhr bietet dieselben Eingabeereignisse. Wir sollten daher die unterstützten Geräte anhand der SDK-Geräteliste und mit dem Garmin-Simulator prüfen.

Meine Empfehlung wäre, **die Tastenbedienung als Basis und Touch als optionale Erweiterung** zu implementieren. Damit erreichen wir eine breite Kompatibilität, ohne unterschiedliche Eingabemasken entwickeln zu müssen.

Offizielle Referenzen: <Link url="https://developer.garmin.com/connect-iq/articles/core-topics/Input_Handling.html" title="Garmin Input Handling"/> und <Link url="https://developer.garmin.com/connect-iq/articles/core-topics/Native_Controls.html" title="Garmin Native Controls"/>.

## User

lass uns eine neue user story erstellen (schreibe diese auf english und exakt, du bist softwarengineer) - rework ui&#x20;

- die eingabe sollte wie oben vorgeschlagen funktionieren für die peak flow werte, per bedienstasten, oder auch touch, wenn vorhanden
- wenn eine neue Messung eingegeben wird, steht oben als titel 1/3, dann die 3 eingabefelder, nächste page sieht genauso aus 2/3, usw. , nach der 3ten eingabe wird nur der bestwert angezeigt, mit überschrift Peak Flow, dann groß der bestwert, in der entsprechenden Ampelfarbe (grüner bereich grün, gelber bereich orange, roter breich rot), nach dieser page wird, beim drücken der start taste, die aktivität wie gehabt gespeichert und die app dann beendet
- das starten der app, soll immer im menu beginnen und new messung ausgewählt sein
- latest details - zeigt informationen der lettzen messung: Datum/Uhrzeit, die 3 gemessenen Peakflow, in der gemessen reihenfolge, in der jeweiligen bereichs farbe, der bestwert wird etwas dicker hervorgehobe, bzw. mit sternchen \* markiert, und eine kurze legende unten klein der aktuellen peakflow bereiche (grün, gelb, rot)
- die evlation mode müssen überarbeitet werden:
  - Personal best, soll keine eigene berchnung sein, sondern der nutzer kann dort seinen peakflow best wert eingeben, anhand diesem werden dann die 3 bereichen (grün, gelb, rot), errechnet, die immer als grundlage dienen, die eingabe dafür funktioniert genauso, wie wenn man einen peakflow messwert eingibt, nach der eingabe, wird eine detailseite angezeigt, wie die aktuellen bereiche aufgeteilt sind (grün, gelb, rot), erneute start taste, kommt man zurück ins settings menü. ruf man die personal best funktion erneut auf wird der letzte eingegeben wert schon vor ausgefüllt angzeigt
  - Manual thresholds - zu erst gibt man die schwelle für den gelben bereich ein damit ergibt sich roter bereich 0 - < diesen eingegeben wert, dann gibt man die schwelle für grün ein, damit ergibt sich gelber bereiche >= schwelle gelb und < schwelle grüner bereich, somit ergibt sich >= grüne schwelle bis 800 grüner bereich, für die eingabe der schwellen werte wird wieder exakt die selbe peak flow wert eingabe benutzt, nach eingabe der letzten schwelle wird exakt der selbe detail screen wie bein Personal best eingabe verwendet, der noch mal die schwellen entsprechend darstellt, start danach dann wieder zurück ins settings menü. Wurde schon mal die schwellen eingebeben, werden die eingabe felder vorausgefüllt angzeigt (d.h auch, wenn bspw. über Personal best eingegeben wurde, werden dann die errechneten schwellen dann angezeigt)
  - um das mit beim aller ersten start der app zu vereinfachen, werden die schwellen vorbelegt, dabei wird ein peakflow von 400 angeommen und mit der personal best method die bereiche berechnet
  - es soll deutsch englsih unterstützt sein von der sprache
  - beim eingabe control der peakflow werte, sowie bereiche achte darauf das 800 insgesammt der maximal wert ist, das heißt, wenn man schon eine 8 im ersten ausgewählt hat, werden die anderen zwei automatisch auf 0 gestellt und lassen keinen anderen wert zu, beim ersten spinner ist auch 8 die maximale zahl die ausgewählt werden kann
  - das hauptmenu ist sortiert zu erste Measure, Setting, About
  - Füge noch einen kleinen Aboutscreen hinzu. In dem soll die App version angezeigt werden, dann `♠`5  (also spade 5 als symbole) und flatphormesmedia.de

## Assistant

<WritingBlock id="58321" variant="document"># User Story: Rework Peak Flow Application UI and Navigation

**Title:** Rework UI, Measurement Workflow, Evaluation Settings, and Navigation  
**Type:** Feature / UI Refactoring  
**Priority:** High  
**Platform:** Garmin Connect IQ / Monkey C  
**Scope:** Application UI, Input Handling, Navigation, Localization, and Evaluation Configuration

---

## 1. User Story

**As a** Garmin smartwatch user,  
**I want** a consistent, intuitive, and device-independent interface for recording Peak Flow measurements and configuring evaluation thresholds,  
**so that** I can quickly record measurements, review my latest results, and configure my personal evaluation zones using either physical watch buttons or touchscreen input.

The application must support the widest practical range of Garmin Connect IQ devices, including watches without touchscreens.

## 2. General Requirements

### 2.1 Device Compatibility

The UI must:

- Support physical button navigation as the primary interaction method.
- Additionally support touchscreen interaction when available.
- Work on round, rectangular, and monochrome displays.
- Adapt to different display sizes and resolutions.
- Avoid relying on touchscreen-specific functionality.
- Use shared input and navigation logic across supported devices.
- Avoid requiring APIs that unnecessarily exclude older compatible Connect IQ devices.

### 2.2 Navigation Principles

- The `START/SELECT` action confirms the current selection or advances to the next screen.
- `UP/DOWN` actions navigate through menu items or modify numeric values.
- `BACK` returns to the previous screen or cancels an unfinished operation.
- Touch interaction must provide equivalent functionality wherever supported.
- Navigation must not depend on a specific physical button layout.
- The application must use the appropriate Connect IQ input events for each supported device.
- Input handling must prevent accidental double confirmations or unintended navigation.

### 2.3 Language Support

The application must support:

- English (`en`)
- German (`de`)

All user-facing text must be localized using Connect IQ resource strings.

The application must follow the language selected on the Garmin device, with English as the fallback language.

Numeric values, units, and measurement data must remain consistent across languages.

## 3. Main Menu

### 3.1 Initial Application State

Whenever the application is launched, it must open directly into the main menu.

The main menu must always contain the following items in this exact order:

1. **Measure**
2. **Settings**
3. **About**

**Measure** must be selected by default on every application launch.

The application must not automatically open the measurement screen.

### 3.2 Menu Navigation

- Physical buttons must support navigating and selecting menu items.
- Touchscreen users must be able to select menu items directly.
- `START/SELECT` opens the selected menu item.
- The selected menu item must be visually distinguishable.

## 4. Reusable Three-Digit Numeric Input

### 4.1 General Concept

Implement a reusable numeric input component for entering Peak Flow values.

The same component must be used for:

- Peak Flow measurements.
- Personal Best configuration.
- Yellow threshold configuration.
- Green threshold configuration.

The component must display all three digits simultaneously on a single screen.

Example:

`[ 4 ] [ 5 ] [ 0 ]`

Each digit must be individually selectable and adjustable.

### 4.2 Input Behavior

The component must support:

- Physical button navigation.
- Touchscreen interaction where available.
- An initial value supplied by the calling screen.
- Individual digit selection.
- Increasing and decreasing the selected digit.
- Confirming the complete value.
- Cancelling the current input.

The currently selected digit must be visually highlighted.

The input must not require opening additional dialogs or separate screens for individual digits.

### 4.3 Physical Button Interaction

The input component must provide the following logical interactions:

| Action | Behavior |
|---|---|
| UP | Increase the selected digit |
| DOWN | Decrease the selected digit |
| NEXT DIGIT | Move to the next digit |
| PREVIOUS DIGIT | Move to the previous digit |
| CONFIRM | Accept the complete value |
| CANCEL | Cancel input and return |

The mapping to physical buttons must be adapted to the capabilities of the target device.

For devices with limited buttons, digit navigation and confirmation may use context-dependent actions, provided that all functionality remains accessible.

A short press of `START/SELECT` must not accidentally both change the selected digit and confirm the entire value.

### 4.4 Touchscreen Interaction

Where touch is supported:

- Users must be able to select a digit by tapping it.
- Each digit must provide an increase and decrease interaction.
- The interface must provide an accessible confirmation action.
- Touch targets must be sufficiently large for smartwatch displays.

Touch and button interaction must operate on the same input state.

### 4.5 Numeric Validation

Valid numeric values are:

**Minimum: 1 L/min**  
**Maximum: 800 L/min**

The component must enforce these constraints during editing, not only after confirmation.

Specific rules:

1. The hundreds digit must never exceed `8`.
2. When the hundreds digit becomes `8`, the tens and units digits must automatically become `0`.
3. While the hundreds digit is `8`, the tens and units digits must remain locked to `0`.
4. Values greater than `800` must never be generated.
5. The value `000` must not be accepted.
6. Leading zeros must be displayed where required, e.g. `085`.
7. Invalid values must not be persisted.
8. The value must remain valid after every digit modification, except that `000` may be displayed temporarily during editing but must not be confirmed.

For other hundreds digits, the remaining digits can be adjusted independently, provided that the resulting value remains within the allowed range.

The numeric input component must not silently clamp an invalid value at confirmation time.

### 4.6 Component Design

Separate the input logic from the visual representation.

Suggested responsibilities:

- `NumericInputModel`: Value, digit selection, constraints, and validation.
- `NumericInputView`: Responsive rendering of the three digits and visual controls.
- `NumericInputDelegate`: Physical button and touchscreen interaction.

The component must be reusable without duplicating its validation or input-handling logic.

## 5. Measurement Workflow

### 5.1 Workflow Overview

A complete Peak Flow measurement always consists of exactly three individual readings.

The workflow is:

`Main Menu → Measurement 1/3 → Measurement 2/3 → Measurement 3/3 → Peak Flow Result → Save Activity → Exit`

### 5.2 Measurement Input Screens

All three measurement screens must use the same layout and reusable numeric input component.

The only differences are:

- The measurement index in the title.
- The currently entered numeric value.

Screen titles must be exactly:

- `1/3`
- `2/3`
- `3/3`

The title must be displayed at the top of the screen.

Below the title, the three-digit input component must be displayed prominently.

The current measurement must not be saved as a Garmin activity before all three readings have been completed and the result has been confirmed.

### 5.3 Initial Input Values

For a new measurement session:

- The first input must be prefilled with the best Peak Flow value from the latest completed measurement session.
- If no previous measurement exists, use a valid default value of `400 L/min`.
- The second measurement must be prefilled with the first reading from the current session.
- The third measurement must be prefilled with the second reading from the current session.

Prefilling must never automatically confirm a measurement.

Each of the three readings must be explicitly confirmed by the user.

### 5.4 Measurement Result

After confirming the third measurement, the application must display a dedicated result screen.

The screen must contain only the essential measurement result information.

**Title:** `Peak Flow`

**Primary value:** The highest of the three recorded readings.

The primary value must be displayed prominently using a large font.

The value must be displayed in the color of its evaluated Peak Flow zone:

| Zone | Display Color |
|---|---|
| Green | Green |
| Yellow | Orange |
| Red | Red |

The result screen must use the currently active evaluation thresholds.

Example:

**Peak Flow**

**450 L/min** (displayed in the corresponding zone color)

The result screen must not display all three individual readings.

### 5.5 Activity Saving and Exit

When the user presses `START/SELECT` on the result screen:

1. The application must create and save the Garmin activity using the existing activity-saving implementation.
2. The activity title must be exactly `Peak Flow`.
3. The activity must contain exactly the three confirmed Peak Flow readings as measurement values.
4. The best value must be derived from those three readings and must not be stored as an additional fourth measurement.
5. The application must exit after the save operation completes successfully.

The save action must not be triggered more than once.

If saving fails:

- The application must not silently discard the measurements.
- The user must receive a localized error message.
- The user must be able to retry saving.
- The application must not exit as though saving had succeeded.

The existing Garmin activity data format and storage behavior must otherwise remain unchanged.

### 5.6 Cancelling a Measurement

Pressing `BACK` during measurement entry must navigate to the previous logical screen without saving an activity.

Previously confirmed readings within the current session must be retained when navigating backward.

If the user cancels the entire measurement workflow, the incomplete session must be discarded without creating an activity.

## 6. Latest Measurement Details

### 6.1 Access

The application must provide a **Latest Details** screen accessible through the existing measurement-history or latest-result navigation.

This story does not require introducing a new top-level menu item.

### 6.2 Displayed Information

The screen must show the latest successfully completed and saved measurement session.

Required information:

- Measurement date.
- Measurement time.
- First Peak Flow reading.
- Second Peak Flow reading.
- Third Peak Flow reading.
- Visual identification of the highest reading.
- A compact legend of the current Peak Flow evaluation zones.

The three readings must be displayed in their original measurement order.

### 6.3 Reading Visualization

Each reading must use the color of its evaluation zone:

- Green zone → Green.
- Yellow zone → Orange.
- Red zone → Red.

The highest reading must be visually emphasized using:

- A slightly bolder font, and/or
- An asterisk (`*`).

If multiple readings share the highest value, all matching highest readings must be marked consistently.

### 6.4 Zone Legend

A compact legend must be displayed at the bottom of the screen.

It must show the currently active evaluation ranges:

- Green range.
- Yellow range.
- Red range.

The legend must use the corresponding zone colors.

The legend must be readable without obscuring the recorded values.

### 6.5 Missing Measurement Data

If no completed measurement exists, display a localized message indicating that no measurements are available.

The screen must not display fabricated or default measurement data as a historical result.

### 6.6 Current Threshold Evaluation

The latest measurement values must be evaluated against the currently active thresholds when the screen is displayed.

If thresholds have changed since the measurement was recorded, the displayed colors must reflect the current configuration.

The original recorded numeric values must remain unchanged.

## 7. Evaluation Settings

### 7.1 General Requirements

The application must support two evaluation configuration methods:

1. **Personal Best**
2. **Manual Thresholds**

Both methods must produce the same internal threshold representation.

The application must use a single active set of evaluation thresholds for:

- Measurement result evaluation.
- Latest Details reading colors.
- Zone legends.
- Threshold overview screens.

There must not be separate, conflicting evaluation calculations for different screens.

### 7.2 Zone Definitions

Let:

- `Y` = Yellow threshold.
- `G` = Green threshold.
- `P` = Measured Peak Flow value.

The zones must be defined as:

| Zone | Condition |
|---|---|
| Red | `0 ≤ P < Y` |
| Yellow | `Y ≤ P < G` |
| Green | `G ≤ P ≤ 800` |

For valid measurements, `P` is restricted to `1–800`.

The value `0` is included only in the mathematical definition of the red zone and must not be accepted as a measurement.

Thresholds must satisfy:

`1 ≤ Y < G ≤ 800`

Threshold boundaries must be inclusive at the lower bound of the yellow and green zones.

## 8. Personal Best Configuration

### 8.1 Purpose

Personal Best must no longer calculate or automatically determine the user's personal best from recorded measurements.

Instead, the user must manually enter their known Personal Best Peak Flow value.

The entered value is used to calculate the evaluation thresholds.

### 8.2 Input

Selecting **Personal Best** opens the reusable three-digit numeric input component.

Requirements:

- Valid range: `1–800 L/min`.
- The previously entered Personal Best value must be prefilled.
- If no Personal Best has previously been entered, use `400 L/min`.
- Input behavior must be identical to measurement entry.
- The entered value must not be interpreted as a new Peak Flow measurement.
- No Garmin activity must be created.

### 8.3 Threshold Calculation

Use the standard percentage-based Peak Flow zone model:

- Green: At least 80% of Personal Best.
- Yellow: At least 50% but less than 80% of Personal Best.
- Red: Below 50% of Personal Best.

Given a Personal Best value `PB`:

`Y = ceil(PB × 0.50)`

`G = ceil(PB × 0.80)`

Rounding must use the mathematical ceiling function to obtain integer thresholds.

The thresholds must satisfy the general threshold constraints.

For Personal Best values where percentage-derived thresholds would be equal, the application must reject the configuration with a localized validation message rather than create overlapping or empty zones.

### 8.4 Threshold Overview

After confirming a valid Personal Best value:

1. Calculate the thresholds.
2. Persist the Personal Best value.
3. Set the calculated thresholds as the active thresholds.
4. Display the shared threshold overview screen.

The overview must display:

- Green range.
- Yellow range.
- Red range.

Each range must use its corresponding color.

Pressing `START/SELECT` on the overview screen must return to the **Settings** menu.

### 8.5 Reopening Personal Best

When the Personal Best configuration is opened again:

- The last explicitly entered Personal Best value must be prefilled.
- The application must not derive or overwrite that Personal Best value from manual thresholds.
- The current active thresholds must remain unchanged until the new Personal Best input is confirmed.

## 9. Manual Threshold Configuration

### 9.1 Purpose

Manual Thresholds allows the user to define the yellow and green zone boundaries directly.

### 9.2 Workflow

The configuration workflow must be:

`Settings → Manual Thresholds → Yellow Threshold → Green Threshold → Threshold Overview → Settings`

### 9.3 Yellow Threshold

The first screen must request the lower boundary of the yellow zone.

Use the reusable three-digit numeric input component.

The title must clearly identify the value as the yellow threshold.

The entered value defines:

`Red: 0 to Y - 1`

### 9.4 Green Threshold

After confirming the yellow threshold, open the green threshold input screen.

Use the same reusable numeric input component.

The title must clearly identify the value as the green threshold.

The entered value defines:

`Yellow: Y to G - 1`

`Green: G to 800`

### 9.5 Validation

The application must enforce:

`1 ≤ Y < G ≤ 800`

Additional requirements:

- The yellow threshold cannot be `800`.
- The green threshold must be greater than the yellow threshold.
- The user must not be able to confirm a threshold configuration with overlapping or empty zones.
- Invalid configurations must display localized validation feedback.
- The user must be able to correct invalid input without restarting the entire configuration workflow.

Both thresholds must be validated together before the configuration is committed.

### 9.6 Prefilled Values

When opening Manual Thresholds, both input screens must be prefilled with the currently active thresholds.

This must also apply when the thresholds were previously calculated using Personal Best.

Example:

If the active configuration was calculated from a Personal Best of `400 L/min`:

- Yellow threshold input must initially display `200`.
- Green threshold input must initially display `320`.

The user must not be required to re-enter existing values.

### 9.7 Threshold Overview

After confirming a valid green threshold:

1. Persist both manually entered thresholds.
2. Activate the manual threshold configuration.
3. Display the same threshold overview screen used by Personal Best.

The overview must display the resulting red, yellow, and green ranges.

Pressing `START/SELECT` must return to the **Settings** menu.

### 9.8 Configuration Persistence

The application must persist:

- The active evaluation method.
- The active yellow threshold.
- The active green threshold.
- The last explicitly entered Personal Best value, if available.

Switching between Personal Best and Manual Thresholds must not erase the previously entered Personal Best value.

Manual threshold entry must not automatically recalculate or replace the saved Personal Best.

## 10. Default Evaluation Configuration

### 10.1 First Application Launch

To simplify initial setup, the application must provide valid default evaluation thresholds.

The defaults must be calculated using the Personal Best method with an assumed value of:

`PB = 400 L/min`

This results in:

| Zone | Default Range |
|---|---|
| Red | 0–199 L/min |
| Yellow | 200–319 L/min |
| Green | 320–800 L/min |

The default evaluation method must be Personal Best.

The default Personal Best value must be `400 L/min`.

### 10.2 Initialization Behavior

Default settings must be initialized only when no valid configuration exists.

Subsequent application launches must reuse the persisted configuration.

An application update must not overwrite existing valid user settings.

If stored configuration data is invalid or incomplete, the application must restore a consistent valid configuration without producing overlapping thresholds.

## 11. Shared Threshold Overview Screen

The Personal Best and Manual Thresholds workflows must use exactly the same overview screen implementation.

The screen must:

- Display the currently configured green range.
- Display the currently configured yellow range.
- Display the currently configured red range.
- Use the corresponding zone colors.
- Show integer boundary values and `L/min`.
- Adapt to the available screen size.
- Remain readable on monochrome devices.

The overview must be informational and must not contain additional editable controls.

Pressing `START/SELECT` returns to the Settings menu.

## 12. About Screen

### 12.1 Access

The About screen must be accessible through the third item in the main menu.

### 12.2 Content

The screen must display:

- Application name: `Peak Flow`
- Application version.
- Brand mark: `♠5`
- Website: `flatphormesmedia.de`

The version must be obtained from the application's actual version metadata and must not be duplicated as a hard-coded UI string.

### 12.3 Layout

The About screen must use a minimal layout.

Suggested visual hierarchy:

**Peak Flow**

`Version x.y.z`

`♠5`

`flatphormesmedia.de`

The spade symbol must be rendered correctly on supported devices.

If the device font does not provide the required glyph, a bundled graphical representation must be used.

The screen must remain usable on small and monochrome displays.

Pressing `BACK` returns to the main menu.

## 13. Persistence and Data Integrity

The UI refactoring must not break existing measurement data or Garmin activity-saving behavior.

Requirements:

- Every completed measurement session consists of exactly three readings.
- All three readings must be preserved in their original order.
- The best value must be calculated as `max(reading1, reading2, reading3)`.
- Incomplete sessions must not create Garmin activities.
- Threshold changes must not modify historical numeric readings.
- Personal Best and manual thresholds must persist across application restarts.
- No duplicate Garmin activity may be created from repeated confirmation events.
- Existing valid stored measurements and settings must remain accessible after an application update.

## 14. Acceptance Criteria

### AC-01: Application Startup

**Given** the application is launched,  
**When** initialization completes,  
**Then** the main menu is displayed with Measure, Settings, and About in that order, and Measure is selected.

### AC-02: Button-Only Operation

**Given** a supported Garmin watch without touchscreen functionality,  
**When** the user navigates through the application,  
**Then** all measurement, configuration, and navigation workflows can be completed using physical buttons.

### AC-03: Touchscreen Operation

**Given** a supported Garmin watch with touchscreen functionality,  
**When** the user interacts with numeric input fields,  
**Then** the user can select and adjust individual digits through touch interaction.

### AC-04: Three-Digit Input

**Given** any Peak Flow numeric input screen,  
**When** the screen is displayed,  
**Then** all three digits are visible simultaneously and can be edited independently within the allowed numeric range.

### AC-05: Maximum Value Constraint

**Given** the hundreds digit is changed to `8`,  
**When** the input component updates,  
**Then** the tens and units digits automatically become `0` and cannot be changed while the hundreds digit remains `8`.

### AC-06: Measurement Sequence

**Given** the user selects Measure,  
**When** the measurement workflow begins,  
**Then** three consecutive input screens appear with the titles `1/3`, `2/3`, and `3/3`.

### AC-07: Measurement Result

**Given** three valid readings have been confirmed,  
**When** the result screen is displayed,  
**Then** the title is Peak Flow and the highest reading is shown prominently in its current evaluation-zone color.

### AC-08: Save and Exit

**Given** the result screen is displayed,  
**When** the user presses `START/SELECT`,  
**Then** exactly one Garmin activity titled `Peak Flow` is saved with exactly the three recorded readings, and the application exits after successful saving.

### AC-09: Latest Details

**Given** a successfully saved measurement exists,  
**When** Latest Details is opened,  
**Then** the measurement date, time, three readings in original order, highlighted best reading, and current evaluation-zone legend are displayed.

### AC-10: Personal Best

**Given** the user opens Personal Best,  
**When** a valid value is confirmed,  
**Then** the evaluation thresholds are calculated using 50% and 80%, saved, activated, and displayed on the shared threshold overview screen.

### AC-11: Manual Thresholds

**Given** the user opens Manual Thresholds,  
**When** valid yellow and green thresholds are confirmed,  
**Then** the resulting zones are activated and displayed on the shared threshold overview screen.

### AC-12: Cross-Method Prefilling

**Given** the active thresholds were calculated using Personal Best,  
**When** Manual Thresholds is opened,  
**Then** the calculated yellow and green boundaries are prefilled.

### AC-13: Default Configuration

**Given** the application starts without a stored evaluation configuration,  
**When** initialization completes,  
**Then** Personal Best is initialized to 400 and the active zones are red 0–199, yellow 200–319, and green 320–800 L/min.

### AC-14: Localization

**Given** the device language is German or English,  
**When** the application displays user-facing text,  
**Then** the corresponding localized strings are used, with English as fallback.

### AC-15: About Screen

**Given** the user selects About,  
**When** the screen opens,  
**Then** the application name, actual version, `♠5` brand mark, and `flatphormesmedia.de` are displayed.

### AC-16: Persistence

**Given** the user modifies evaluation settings,  
**When** the application is closed and restarted,  
**Then** the last valid configuration is restored without reverting to defaults.

### AC-17: No Duplicate Activities

**Given** the user confirms saving a completed measurement,  
**When** additional input events occur before the save completes,  
**Then** no additional Garmin activity is created.

### AC-18: Shared Input Component

**Given** the user enters a measurement, Personal Best, or a manual threshold,  
**When** the numeric input screen is displayed,  
**Then** the same reusable input component, validation rules, and device-independent interaction model are used.

## 15. Implementation Guidelines

### Architecture

- Keep evaluation logic independent from UI rendering.
- Implement a reusable numeric input component.
- Use a single source of truth for active evaluation thresholds.
- Separate physical button and touchscreen input mapping from application workflow logic.
- Reuse the threshold overview screen across both evaluation methods.
- Use centralized navigation state management.
- Centralize localization resources.
- Keep activity persistence separate from measurement UI state.

### Compatibility

- Prefer Connect IQ APIs available across the intended device range.
- Do not assume touchscreen support.
- Do not assume color display support.
- Do not assume fixed screen dimensions.
- Provide non-color visual differentiation where necessary.
- Use the Connect IQ simulator to test representative device families.

### Testing

Unit tests should cover:

- Numeric input validation and digit constraints.
- Threshold calculation and rounding.
- Threshold boundary evaluation.
- Configuration persistence and initialization.
- Measurement best-value calculation.
- Measurement navigation state.
- Duplicate save prevention.
- Cross-method threshold prefilling.

Simulator tests should cover:

- Button-only navigation.
- Touchscreen input.
- Small and large displays.
- Monochrome displays.
- English and German localization.
- Successful activity saving and application exit.
- Error handling when activity saving fails.

## 16. Definition of Done

The story is complete when:

- [ ] The application always starts in the main menu with Measure selected.
- [ ] The main menu contains Measure, Settings, and About in the specified order.
- [ ] The reusable three-digit input component is implemented.
- [ ] Numeric input works with physical buttons and touch where supported.
- [ ] All input values are constrained to 1–800 L/min.
- [ ] The three-step measurement workflow is implemented.
- [ ] The result screen shows only the color-coded best value.
- [ ] Confirming the result saves exactly three readings in one Garmin activity and exits the application.
- [ ] Latest Details displays all required measurement information and the current zone legend.
- [ ] Personal Best supports manual entry and percentage-derived thresholds.
- [ ] Manual Thresholds supports yellow and green boundary entry.
- [ ] Both configuration methods use the same threshold overview screen.
- [ ] Cross-method threshold prefilling works correctly.
- [ ] Default thresholds are initialized using a Personal Best of 400 L/min.
- [ ] Configuration changes persist across restarts.
- [ ] English and German localization is implemented.
- [ ] The About screen displays the application version, `♠5`, and `flatphormesmedia.de`.
- [ ] Existing measurement persistence and Garmin activity-saving behavior remain compatible.
- [ ] Representative touch, button-only, color, and monochrome Garmin devices have been tested.
- [ ] All acceptance criteria pass.

---

## 17. Out of Scope

The following features are not part of this story:

- Automatic Personal Best detection from historical measurements.
- Cloud synchronization beyond the existing Garmin activity-saving behavior.
- Additional evaluation models.
- Historical trend graphs or new analytics.
- Editing previously saved measurement sessions.
- Changing the existing Garmin activity data format.
- Adding new measurements to an already saved activity.
- Additional languages beyond German and English.</WritingBlock>

**Engineering note:** The story deliberately keeps measurement persistence and threshold evaluation separate. One point to verify during implementation is the existing navigation path to *Latest Details*, since the requested main menu contains only Measure, Settings, and About. Also, the exact button mapping should be finalized per supported Garmin device family rather than assumed to be identical on every watch.

## User

wie empfiehlst du mir dafür einen plan erstellen zu lassen, welchen prompt. wir haben ja auch schon eine code basis

## Assistant

Ich würde dir empfehlen, **keinen Implementierungsplan allein aus der User Story generieren zu lassen**, sondern den Coding Agent zuerst die bestehende Codebasis analysieren zu lassen.

Gerade bei deiner Garmin Connect IQ App ist wichtig, dass bestehende Funktionen wie Activity Recording, FIT-Datenspeicherung und Settings nicht unnötig neu implementiert werden.

Mein Vorschlag: **Ein zweistufiger Spec-Driven-Development-Workflow mit GitHub Copilot oder Codex im Plan Mode.**

## 1. Phase: Codebase Analysis & Implementation Plan

Diesen Prompt würde ich direkt in **Codex oder GitHub Copilot im Plan Mode** verwenden, zusammen mit der neuen User Story.

<WritingBlock id="62481" variant="standard"># Task: Analyze Existing Codebase and Create an Implementation Plan

You are a senior software engineer and software architect specializing in Garmin Connect IQ, Monkey C, embedded UI development, and maintainable software architecture.

Your task is to analyze the existing application and create a detailed, actionable implementation plan for the attached user story:

**"Rework Peak Flow Application UI and Navigation"**

The repository already contains a working implementation. This is a refactoring and feature enhancement task, not a greenfield project.

## Step 1: Analyze the Existing Codebase

Before proposing any changes, inspect the actual repository.

Identify and document:

- Application entry point and lifecycle.
- Existing views, menus, delegates, and navigation handling.
- Current measurement workflow and input controls.
- Physical button and touchscreen support.
- Peak Flow evaluation and threshold calculations.
- Personal Best and manual threshold settings.
- Settings persistence and initialization.
- Measurement history and Latest Details implementation.
- Garmin activity recording, FIT data fields, and save/exit behavior.
- Localization and resource files.
- Manifest, minimum API level, and supported devices.
- Existing tests, build scripts, and simulator configuration.

For every relevant finding, reference the actual source files, classes, and methods.

Do not assume functionality exists without verifying it.

## Step 2: Compare Implementation Against Requirements

Compare the existing implementation with the user story.

Classify each requirement as:

- **Existing:** Already implemented correctly.
- **Modify:** Existing functionality requires changes.
- **New:** Functionality must be implemented.
- **Remove:** Existing functionality is obsolete.
- **Unclear:** Requires a decision or further investigation.

Identify opportunities to reuse existing components.

Pay particular attention to preserving existing activity recording and data persistence.

## Step 3: Validate Technical Feasibility

Review the proposed implementation against the Garmin Connect IQ SDK and the devices supported by the project.

Investigate:

- `WatchUi.View`, `InputDelegate`, `Menu2`, and relevant input APIs.
- Physical button navigation on different Garmin watch families.
- Touchscreen support and event handling.
- Three-digit numeric input on small displays.
- Monochrome display compatibility.
- Memory and performance constraints.
- Available font sizes and symbol rendering.
- Application exit and activity recording lifecycle.

Do not assume APIs are available on every device.

If necessary, recommend adjustments to the manifest or minimum API level, but explain their compatibility impact.

## Step 4: Design the Target Architecture

Propose a maintainable architecture that integrates with the existing project.

Focus on:

1. Reusable three-digit numeric input component.
2. Measurement workflow and navigation state.
3. Shared threshold calculation and evaluation logic.
4. Personal Best and manual threshold configuration.
5. Shared threshold overview screen.
6. Latest measurement details.
7. Localization.
8. About screen.
9. Activity recording integration.

Prefer extending existing abstractions over introducing unnecessary layers, frameworks, or dependencies.

Keep the architecture appropriate for a resource-constrained Garmin Connect IQ application.

## Step 5: Create a Phased Implementation Plan

Divide the implementation into small, independently verifiable phases.

For each phase, provide:

- Objective.
- Existing files to modify.
- New files to create, if necessary.
- Concrete implementation tasks.
- Dependencies on previous phases.
- Relevant acceptance criteria from the user story.
- Unit and simulator tests.
- Expected result.
- Definition of Done.

Order the phases to minimize regressions and allow incremental validation.

Each phase should ideally be small enough to implement and review in a single focused coding-agent session.

## Step 6: Identify Risks and Open Decisions

Document:

- Compatibility risks.
- Potential regressions.
- Technical limitations of Connect IQ.
- Missing or ambiguous requirements.
- Decisions requiring user confirmation.

Distinguish verified findings from assumptions.

Do not invent existing classes, APIs, or project conventions.

## Step 7: Produce the Plan

Create the following Markdown documents:

### `docs/plans/peak-flow-ui-rework-analysis.md`

Include:

- Existing architecture.
- Codebase findings with file references.
- Requirements gap analysis.
- Reuse opportunities.
- Technical constraints.
- Risks and open questions.

### `docs/plans/peak-flow-ui-rework-plan.md`

Include:

- Target architecture.
- Implementation phases.
- File-level changes.
- Dependencies.
- Acceptance criteria mapping.
- Testing strategy.
- Definition of Done for each phase.

### Important Constraints

- **Do not modify application source code during this task.**
- Do not implement any features yet.
- Do not refactor unrelated functionality.
- Preserve existing activity recording behavior.
- Prefer existing project conventions and architecture.
- Do not introduce speculative abstractions.
- Do not silently change the requirements.
- Ask for clarification only when a decision materially affects the implementation.

Finish with a concise summary of the proposed phases, major risks, and decisions that must be resolved before implementation.</WritingBlock>

## 2. Phase: Implementierung anhand des Plans

Sobald du den Plan geprüft hast, würde ich nicht einfach „Implement everything“ schreiben. Besser ist eine kontrollierte Umsetzung pro Phase.

<WritingBlock id="62482" variant="standard"># Task: Implement the Next Phase of the Approved Plan

You are implementing the Peak Flow UI Rework in the existing Garmin Connect IQ / Monkey C repository.

Use the following documents as the authoritative references:

- The approved Peak Flow UI Rework user story.
- `docs/plans/peak-flow-ui-rework-analysis.md`
- `docs/plans/peak-flow-ui-rework-plan.md`
- Existing repository instructions and coding conventions.

## Instructions

1. Identify the next incomplete implementation phase.
2. Review its dependencies and acceptance criteria.
3. Inspect the relevant existing code before making changes.
4. Implement only the tasks belonging to that phase.
5. Preserve existing functionality outside the phase scope.
6. Reuse existing components and conventions wherever practical.
7. Add or update tests for the implemented behavior.
8. Run available build, test, and validation commands.
9. Verify the relevant acceptance criteria.
10. Update the implementation plan with the actual completion status.

Do not continue automatically to the next phase.

## Required Final Report

After implementation, provide:

- Summary of changes.
- Files created or modified.
- Acceptance criteria completed.
- Tests executed and their results.
- Any deviations from the approved plan.
- Remaining issues or risks.
- Recommended next phase.

If a technical limitation or unexpected architectural issue is discovered, stop and explain it before making significant deviations from the plan.</WritingBlock>

## 3. Meine Empfehlung für die Aufteilung

Ich würde dem Agenten keine feste Architektur vorschreiben, aber folgende Phasen als Ausgangspunkt empfehlen:

| Phase | Inhalt |
|---|---|
| 1 | Codebase-Analyse, Architektur und Kompatibilität |
| 2 | Reusable Numeric Input (Touch + Buttons) |
| 3 | Navigation und Main Menu |
| 4 | Measurement Workflow 1/3 bis 3/3 |
| 5 | Result Screen, Activity Save & Exit |
| 6 | Evaluation Engine, Personal Best, Manual Thresholds |
| 7 | Latest Details und Threshold Overview |
| 8 | Localization DE/EN und About |
| 9 | Regression Tests und Device Compatibility |

Die tatsächliche Reihenfolge sollte der Agent anhand der Abhängigkeiten im Code festlegen.

## 4. Ein wichtiger Zusatz für deine Codebasis

Da du bereits eine funktionierende App hast, würde ich im Plan besonders auf **Regression Safety** achten:

- Die FIT-/Activity-Speicherung sollte möglichst unangetastet bleiben.
- Das neue Numeric Input Control sollte isoliert getestet werden können.
- Die Evaluation Engine sollte keine UI-Abhängigkeiten besitzen.
- Bestehende Einstellungen müssen bei Updates erhalten bleiben.
- Die Gerätekompatibilität darf nicht unbemerkt eingeschränkt werden.

Außerdem würde ich den Agenten bitten, die **User Story als unveränderliche Anforderung** und den Implementation Plan als fortlaufend aktualisierbares Arbeitsdokument zu behandeln.

So kannst du die Story später auch für Reviews und Abnahmetests verwenden.

**Mein bevorzugter Ablauf für dein Projekt:** Codex Plan Mode → Plan Review → einzelne Implementierungsphasen im Agent Mode → Build/Tests → Review → nächste Phase. Damit bleibt die Entwicklung nachvollziehbar und du verhinderst, dass der Agent bei einer größeren UI-Überarbeitung unkontrolliert die funktionierende Codebasis umbaut.

## User

dann stelle mir noch mal den prompt zu erstellen für den plan so zusammen, er soll am ende den plan rauswerfen (das kann er im reinen plan modus nicht), aber soll natürlich nichts verändern

## Assistant

Diesen Prompt kannst du direkt im **Codex Agent Mode oder GitHub Copilot Agent Mode** verwenden. Er darf ausschließlich den Plan und die Analyse als Markdown-Dateien erstellen. Der Anwendungscode bleibt vollständig unverändert.

<WritingBlock id="73521" variant="standard"># Task: Analyze Existing Codebase and Generate an Implementation Plan

You are a senior software engineer and software architect specializing in Garmin Connect IQ, Monkey C, embedded UI development, and maintainable software architecture.

Your task is to analyze the existing Peak Flow application and produce a comprehensive, actionable implementation plan for the user story:

**"Rework Peak Flow Application UI and Navigation"**

The repository already contains a working application. This task concerns an existing codebase, not a greenfield implementation.

**IMPORTANT: This is a planning-only task, even though you are running in Agent Mode.**

You are explicitly authorized to create planning documentation, but NOT to implement any changes to the application.

## 1. Strict Execution Rules

You MUST follow these rules:

- Do NOT modify application source code.
- Do NOT modify existing configuration files, resources, manifests, or tests.
- Do NOT implement, refactor, or fix any functionality.
- Do NOT install or update dependencies.
- Do NOT change the supported device list or minimum API level.
- Do NOT create commits or branches.
- Do NOT modify existing documentation unless explicitly required by this task.
- Do NOT execute commands that modify the repository or its configuration.
- Read-only inspection and validation commands are permitted.
- You MAY create the two Markdown planning documents specified below.
- You MAY create the `docs/plans/` directory if it does not exist.

**The only permitted repository changes are the two requested Markdown files.**

If the planning documents already exist, inspect them before overwriting and preserve any relevant existing decisions.

## 2. Analyze the Existing Codebase

Before proposing changes, inspect the actual repository structure and implementation.

Identify:

- Application entry point and lifecycle.
- Existing UI architecture, views, menus, and delegates.
- Navigation and input handling.
- Existing Peak Flow measurement workflow.
- Numeric input controls.
- Touchscreen and physical button support.
- Peak Flow evaluation and threshold calculations.
- Personal Best and manual threshold settings.
- Configuration persistence and initialization.
- Measurement history and Latest Details functionality.
- Garmin activity recording and FIT data handling.
- Activity saving and application termination.
- Localization and resource management.
- Connect IQ manifest, API level, and supported devices.
- Existing tests, build configuration, and simulator support.

Reference actual files, classes, methods, and relevant code locations.

Do not invent existing functionality or architectural components.

## 3. Perform a Requirements Gap Analysis

Compare the current implementation against the complete user story.

For each requirement, determine whether it is:

- **Existing** — Already implemented correctly.
- **Modify** — Existing functionality requires changes.
- **New** — New functionality must be implemented.
- **Remove** — Existing functionality becomes obsolete.
- **Unclear** — Additional investigation or a decision is required.

Map findings to the acceptance criteria defined in the user story.

Identify reusable components and functionality that must remain unchanged.

## 4. Validate Garmin Connect IQ Feasibility

Investigate the technical feasibility of the proposed changes.

Pay particular attention to:

- Garmin Connect IQ SDK and Monkey C API compatibility.
- Physical button handling across device families.
- Touchscreen event support.
- Reusable three-digit numeric input.
- Display sizes, shapes, and resolutions.
- Monochrome versus color displays.
- Available fonts and Unicode symbol support.
- Memory and performance constraints.
- Activity recording and FIT data limitations.
- Application lifecycle and exit behavior.
- Localization capabilities.

Use the existing SDK, project configuration, and available documentation as primary references.

Clearly distinguish verified SDK behavior from assumptions.

Do not recommend unsupported APIs without identifying their compatibility implications.

## 5. Propose the Target Architecture

Design an implementation approach that integrates naturally with the existing codebase.

Address:

1. Reusable numeric input component with button and touch support.
2. Application navigation and main menu.
3. Three-step measurement workflow.
4. Peak Flow result screen.
5. Activity saving and application exit.
6. Shared evaluation and threshold logic.
7. Personal Best configuration.
8. Manual threshold configuration.
9. Shared threshold overview.
10. Latest measurement details.
11. German and English localization.
12. About screen.

Prefer extending existing components rather than introducing unnecessary abstractions.

Keep the design appropriate for a resource-constrained embedded application.

Explicitly identify existing code that should be preserved.

## 6. Create a Detailed Implementation Plan

Break the work into small, independently verifiable implementation phases.

Determine the optimal phase order based on the actual codebase and technical dependencies.

For each phase, document:

- Phase ID and title.
- Objective.
- Prerequisites and dependencies.
- Existing files to modify.
- New files to create, if necessary.
- Concrete implementation tasks.
- Architectural considerations.
- Relevant user story requirements and acceptance criteria.
- Unit tests and simulator tests.
- Verification commands.
- Expected outcome.
- Definition of Done.

Each phase should be sufficiently detailed that a coding agent can implement it without needing to redesign the solution.

Prefer phases that can be completed and reviewed independently.

Include explicit regression checkpoints for existing activity recording, persistence, and navigation.

## 7. Identify Risks and Open Decisions

Document:

- Device compatibility risks.
- SDK limitations.
- UI and input-handling constraints.
- Data migration or persistence risks.
- Potential regressions.
- Architectural trade-offs.
- Missing or ambiguous requirements.
- Decisions that require user approval.

For each risk, provide a mitigation strategy.

Do not silently resolve ambiguities that materially change the user story.

Where reasonable, provide a recommended decision with justification.

## 8. Generate Planning Documents

Create exactly these two Markdown files:

### `docs/plans/peak-flow-ui-rework-analysis.md`

Include:

1. Executive summary.
2. Existing architecture and codebase findings.
3. Relevant source file references.
4. Requirements gap analysis.
5. Existing functionality to preserve.
6. Connect IQ technical feasibility.
7. Compatibility constraints.
8. Risks and open decisions.

### `docs/plans/peak-flow-ui-rework-plan.md`

Include:

1. Goal and scope.
2. References to the user story and analysis.
3. Proposed target architecture.
4. Ordered implementation phases.
5. Detailed tasks for each phase.
6. File-level change plan.
7. Phase dependencies.
8. Acceptance criteria mapping.
9. Testing and verification strategy.
10. Regression prevention strategy.
11. Implementation checklist with unchecked tasks.
12. Overall Definition of Done.

The implementation plan must be sufficiently precise to serve as the primary execution guide for subsequent coding-agent sessions.

Use Markdown checkboxes (`- [ ]`) to track implementation tasks.

Do not mark implementation tasks as completed.

## 9. Final Verification

Before finishing:

1. Verify both Markdown documents exist.
2. Verify the plan covers all requirements and acceptance criteria.
3. Verify the phases have a logical implementation order.
4. Verify file references correspond to the actual repository.
5. Verify no application source code, configuration, resources, manifests, or tests were modified.
6. Inspect the repository diff/status to confirm that only the two authorized Markdown documents were created or updated.
7. Do not revert or modify unrelated pre-existing working-tree changes.

If any unauthorized modification occurred, report it explicitly.

## 10. Final Response

After generating the documents, provide:

- Links or paths to both generated Markdown files.
- A concise summary of the existing architecture.
- The proposed implementation phases.
- Major technical risks.
- Open decisions requiring approval.
- Confirmation of which repository files were modified.

**Do not begin implementation.**

**Do not ask for permission to implement.**

**The task is complete when the two planning documents have been generated and verified, and the application codebase remains unchanged.**</WritingBlock>

**Wichtig:** Lege die finale User Story im Repository ab, beispielsweise unter `docs/specs/peak-flow-ui-rework.md`, und ergänze im Prompt bei Bedarf den exakten Pfad. So kann der Agent die Anforderungen direkt mit der bestehenden Implementierung vergleichen, ohne dass du die gesamte Story erneut in den Chat kopieren musst.

## User

so die dateien sind jetzt erstellt wie weiter?

## Assistant

Jetzt würde ich **nicht sofort mit der Implementierung beginnen**, sondern zuerst den erzeugten Plan prüfen und anschließend Phase für Phase mit Codex oder GitHub Copilot umsetzen.

Für deine Peak-Flow-App empfehle ich diesen Ablauf:

<box gap={2}>
  <row align=center gap={2}>
    <icon name="check-circle-2" color="success"/>
    **1. Codebase Analysis & Implementation Plan**
    <badge color="success">Erledigt</badge>
  </row>
  <box padding={{left:3}}>
    <icon name="arrow-down" color="tertiary"/>
  </box>
  <row align=center gap={2}>
    <icon name="clipboard-check" color="info"/>
    **2. Plan Review & Approval**
    <badge>Jetzt</badge>
  </row>
  <box padding={{left:3}}>
    <icon name="arrow-down" color="tertiary"/>
  </box>
  <row align=center gap={2}>
    <icon name="code-2"/>
    **3. Implementierung pro Phase**
  </row>
  <box padding={{left:3}}>
    <icon name="arrow-down" color="tertiary"/>
  </box>
  <row align=center gap={2}>
    <icon name="shield-check"/>
    **4. Build, Tests & Review**
  </row>
  <box padding={{left:3}}>
    <icon name="arrow-down" color="tertiary"/>
  </box>
  <row align=center gap={2}>
    <icon name="repeat"/>
    **5. Nächste Phase**
  </row>
</box>

## Schritt 1: Den Plan überprüfen lassen

Idealerweise lässt du den Plan zunächst in einer separaten Agent-Session kritisch prüfen. Dadurch vermeidest du, dass derselbe Agent seine eigenen Annahmen ungeprüft übernimmt.

Dafür würde ich diesen Prompt verwenden:

<WritingBlock id="74182" variant="standard"># Task: Review and Validate the Peak Flow UI Rework Implementation Plan

Act as a senior software architect and independent code reviewer with expertise in Garmin Connect IQ and Monkey C.

Review the following documents against the actual repository:

- `docs/plans/peak-flow-ui-rework-analysis.md`
- `docs/plans/peak-flow-ui-rework-plan.md`
- The original Peak Flow UI Rework user story.

Your objective is to determine whether the implementation plan is complete, technically feasible, and ready for execution.

## Review Requirements

1. Verify that every user story requirement and acceptance criterion is covered.
2. Validate proposed classes, methods, and file changes against the actual codebase.
3. Identify unnecessary abstractions, duplicated functionality, and overengineering.
4. Check the implementation phase order and dependencies.
5. Evaluate Garmin Connect IQ device compatibility, including button-only devices, touchscreen devices, and monochrome displays.
6. Verify that existing Garmin activity recording, FIT data handling, and settings persistence are preserved.
7. Identify potential regressions and missing tests.
8. Check whether each phase is independently implementable and verifiable.
9. Identify unresolved architectural decisions and ambiguities.

Classify findings as:

- **Blocker:** Must be resolved before implementation.
- **Major:** Should be resolved before implementation.
- **Minor:** Can be addressed during implementation.

For each finding, provide the affected plan section, technical explanation, and recommended correction.

## Output

Provide:

- Overall assessment: READY / READY WITH CHANGES / NOT READY.
- Findings ordered by severity.
- Missing acceptance criteria or tests.
- Recommended improvements.
- Final recommendation on whether implementation can begin.

## Constraints

- Read-only review.
- Do not modify any files.
- Do not implement anything.
- Do not automatically approve the plan.
- Base conclusions on the actual repository, not assumptions.</WritingBlock>

## Schritt 2: Plan freigeben und Phase 1 implementieren

Wenn keine Blocker mehr bestehen, würde ich einen eigenen Git-Branch für die Umsetzung verwenden, beispielsweise `feature/peak-flow-ui-rework`.

Danach kannst du diesen wiederverwendbaren Prompt für jede Phase verwenden:

<WritingBlock id="74183" variant="standard"># Task: Implement the Next Approved Phase

Act as a senior Garmin Connect IQ / Monkey C software engineer.

Implement exactly one phase of the approved Peak Flow UI Rework plan.

## Authoritative References

- `docs/plans/peak-flow-ui-rework-analysis.md`
- `docs/plans/peak-flow-ui-rework-plan.md`
- Original Peak Flow UI Rework user story.
- Existing repository conventions and instructions.

## Execution

1. Read the implementation plan and identify the first incomplete phase whose dependencies are satisfied.
2. Inspect the relevant existing code.
3. Implement only the selected phase.
4. Preserve existing behavior outside the phase scope.
5. Reuse existing functionality and abstractions.
6. Add or update relevant tests.
7. Run the available build and validation commands.
8. Verify the phase's acceptance criteria.
9. Update the plan checklist to reflect only verified completed tasks.

## Important Rules

- Do not implement subsequent phases.
- Do not refactor unrelated code.
- Do not introduce unnecessary dependencies.
- Do not change Garmin device compatibility without approval.
- Do not modify the existing FIT activity format unless explicitly required.
- Do not overwrite unrelated working-tree changes.
- If an architectural blocker is discovered, stop and report it before proceeding.
- Do not mark tasks complete unless they have been implemented and verified.

## Final Report

Provide:

1. Implemented phase ID and title.
2. Summary of code changes.
3. Modified and created files.
4. Acceptance criteria addressed.
5. Build and test results.
6. Remaining issues or risks.
7. Updated plan status.

Stop after completing this phase. Wait for explicit approval before continuing.</WritingBlock>

## Schritt 3: Nach jeder Phase prüfen

Ich würde den Agenten nach jeder Implementierungsphase den Git-Diff prüfen lassen, insbesondere auf unbeabsichtigte Änderungen an der FIT-Speicherung und an den bestehenden Settings.

Wichtig ist dabei: **Ein erfolgreicher Build ist noch kein erfolgreicher UI-Test.** Die dreistellige Eingabe solltest du zusätzlich im Garmin-Simulator mit einer reinen Tasten-Uhr und einer Touch-Uhr testen.

---

## Mein Vorschlag für den nächsten konkreten Schritt

**Lade mir die beiden erzeugten Dateien hoch:**

- `peak-flow-ui-rework-analysis.md`
- `peak-flow-ui-rework-plan.md`

Dann kann ich sie gemeinsam mit dir prüfen, insbesondere hinsichtlich der Architektur, der Garmin-spezifischen Einschränkungen und der sinnvollen Reihenfolge.

Anschließend können wir einen **konkret auf deinen tatsächlichen Implementierungsplan abgestimmten Prompt für Phase 1** erstellen, statt mit einem generischen Agent-Prompt zu arbeiten.

## User

das ist doch alles mega umständlich und haufen texte

## Assistant

Stimmt, das ist unnötig kompliziert. 😄

Du hast eine User Story, eine Codebase-Analyse und einen Implementierungsplan. **Jetzt soll der Agent einfach loslegen – eine Phase nach der anderen.**

Dafür reicht ein einziger Prompt:

<WritingBlock id="85241" variant="standard">Implement the next incomplete phase from `docs/plans/peak-flow-ui-rework-plan.md`.

Follow the existing architecture, project conventions, and user story.

- Implement only one phase at a time.
- Preserve existing functionality.
- Build and test your changes.
- Update the plan checklist.
- Stop if a critical decision is required.

When finished, summarize the changes and test results. Do not start the next phase.</WritingBlock>

**Das war's.** Nach jeder Phase prüfst du das Ergebnis und schreibst einfach **„Continue with the next phase“**.

Du brauchst dafür keine weiteren Review-Dokumente oder riesigen Prompts.
