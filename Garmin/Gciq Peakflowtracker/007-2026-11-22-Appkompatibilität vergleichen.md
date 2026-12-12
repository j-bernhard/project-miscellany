---
title: "Appkompatibilität vergleichen"
project: "Gciq Peakflowtracker"
project_id: "g-p-6afdddb8f3ec81919521df3ec33ab6ac"
conversation_id: "6b02d53a-2238-83ed-ade5-40f635876a87"
created_at: "2026-11-22T11:42:51.195Z"
updated_at: "2026-11-22T11:44:29.738Z"
source: "https://chatgpt.com/g/g-p-6afdddb8f3ec81919521df3ec33ab6ac/c/6b02d53a-2238-83ed-ade5-40f635876a87"
---

# Appkompatibilität vergleichen

## User

Wo von hängt es ab das eine app auf einem.gerat läuft

## Assistant

Ob eine **Garmin Connect IQ App** auf einer bestimmten Garmin-Uhr läuft, hängt von mehreren Faktoren ab.

## Die 5 wichtigsten Faktoren

1. **Connect IQ API Level**  
   Jedes Garmin-Gerät unterstützt ein bestimmtes maximales API-Level. Verwendet deine App Funktionen eines höheren Levels, kann sie auf älteren Geräten nicht ausgeführt werden.

2. **Gerätekompatibilität (`manifest.xml`)**  
   In deinem Monkey-C-Projekt legst du fest, welche Geräte unterstützt werden. Nur diese Geräte können die App regulär über den Connect IQ Store installieren.

3. **Verwendete APIs und Features**  
   Nicht jede Uhr unterstützt dieselben Funktionen, beispielsweise Touchscreen, Vibration, Sensoren oder bestimmte Eingabemethoden.

4. **Speicherbeschränkungen**  
   Garmin-Geräte haben unterschiedliche Limits für Anwendungsspeicher. Eine App kann auf einer neueren Uhr funktionieren, aber auf einer älteren wegen zu hohen Speicherverbrauchs scheitern.

5. **App-Typ**  
   Watch App, Widget, Data Field und andere Connect-IQ-App-Typen werden nicht von jedem Gerät gleichermaßen unterstützt.

## Beispiel für deinen Peak Flow Tracker

| Funktion | Voraussetzung |
|---|---|
| Drei Peak-Flow-Werte eingeben | Passende Eingabesteuerung |
| Touchscreen-Eingabe | Touchscreen vorhanden |
| Tasten-Eingabe | Passende Tastensteuerung implementiert |
| Aktivität als FIT speichern | ActivityRecording-Unterstützung |
| Messwerte in FIT speichern | Unterstützte FIT-/Developer-Field-Funktionen |
| Ampelschema anzeigen | Unterstützte Grafikfunktionen |

## Wichtig: API-Level vs. unterstützte Geräte

Das API-Level ist **keine automatische Garantie für Kompatibilität**.

Beispielsweise kann eine Uhr API-Level 5 unterstützen, aber trotzdem eine bestimmte Sensorfunktion nicht besitzen.

Außerdem gilt:

- Das API-Level definiert, welche Schnittstellen grundsätzlich verfügbar sind.
- Das Manifest bestimmt, für welche Geräte du deine App freigibst.
- Der Compiler prüft bestimmte Kompatibilitätsprobleme.
- Der Simulator ermöglicht Tests für einzelne Gerätemodelle.

## Meine Empfehlung für deine Garmin-Apps

Für **Peak Flow Tracker** und **Magic 8 Ball** würde ich möglichst viele Garmin-Geräte unterstützen.

Dafür sollten wir:

- Das minimale API-Level so niedrig wie sinnvoll wählen.
- Touchscreen niemals zwingend voraussetzen.
- Tastenbedienung als Standard unterstützen.
- Geräteabhängige Funktionen optional implementieren.
- Die App auf verschiedenen Displaygrößen testen.

**Eine wichtige Frage:** Möchtest du wissen, wie du in deinem bestehenden Monkey-C-Projekt automatisch möglichst viele kompatible Garmin-Geräte unterstützen kannst, ohne jedes Gerät einzeln ins Manifest einzutragen?

## User

Ja möchte ich wissen

## Assistant

Bei deinen Garmin Connect IQ Apps (**Peak Flow Tracker** und **Magic 8 Ball**) kannst du die Geräteunterstützung weitgehend automatisieren.

Allerdings gibt es eine wichtige Einschränkung:

**Connect IQ unterstützt keine automatische Freigabe für alle kompatiblen Geräte über einen Wildcard-Eintrag im Manifest.**

Du musst die unterstützten Geräte weiterhin explizit angeben. Du kannst diese Liste aber automatisch generieren und pflegen.

## 1. So funktioniert die Geräteauswahl

In deiner `manifest.xml` findest du beispielsweise:

```xml
<iq:products>
    <iq:product id="fenix7"/>
    <iq:product id="fr965"/>
    <iq:product id="venu3"/>
</iq:products>
```

Diese Liste bestimmt, für welche Geräte deine App gebaut und im Connect IQ Store angeboten werden kann.

Du musst also nicht jede Uhr individuell programmieren, aber sie muss als unterstütztes Gerät eingetragen sein.

## 2. Die einfachste Lösung in VS Code

Garmin bietet dafür bereits eine Funktion an. Du brauchst kein eigenes Skript.

1. Öffne dein Monkey-C-Projekt in VS Code.
2. Drücke `Ctrl + Shift + P`.
3. Suche nach `Monkey C: Set Products by Connect IQ Version`.
4. Wähle die gewünschte minimale Connect-IQ-Version.
5. Die Extension übernimmt die passenden Geräte in deine `manifest.xml`.

Alternativ kannst du über `Monkey C: Edit Products` alle angezeigten Geräte auf einmal auswählen. <Cite refs={["turn229110search8","turn229110search0"]}/>

## 3. Was passiert bei neuen Garmin-Geräten?

Neue Geräte werden nicht automatisch dauerhaft hinzugefügt.

Wenn Garmin neue Uhren veröffentlicht:

1. Aktualisierst du die Gerätebibliothek im Connect IQ SDK Manager.
2. Führst die Produktauswahl erneut aus.
3. Testest die zusätzlichen Geräte.
4. Exportierst eine neue `.iq`-Datei für den Store.

Die `.iq`-Datei enthält die gerätespezifischen Builds. <Cite refs={["turn229110search5","turn229110search4"]}/>

## 4. Meine Empfehlung

Für deine beiden Apps würde ich unterschiedlich vorgehen:

| | Magic 8 Ball | Peak Flow Tracker |
|---|---|---|
| Ziel | Möglichst alle Uhren | Möglichst alle geeigneten Uhren |
| API-Level | Möglichst niedrig | Nach benötigten FIT-Funktionen |
| Touchscreen | Optional | Optional |
| FIT-Aufzeichnung | Nicht erforderlich | Erforderlich |
| Geräteauswahl | Breite Auswahl | Breite, geprüfte Auswahl |

**Wichtig:** Die Geräteauswahl nach API-Level prüft nicht automatisch, ob alle Funktionen deiner App tatsächlich auf jedem Gerät funktionieren.

Ich würde daher zunächst die niedrigste tatsächlich benötigte API-Version bestimmen und anschließend alle passenden Geräte auswählen.

So erreichst du eine große Geräteabdeckung, ohne Hunderte Einträge manuell pflegen zu müssen.
