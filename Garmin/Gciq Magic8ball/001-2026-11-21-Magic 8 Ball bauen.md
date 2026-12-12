---
title: "Magic 8 Ball bauen"
project: "Gciq Magic8ball"
project_id: "g-p-6b0292d065cc8191af7b1f4574cbe3f6"
conversation_id: "6b01f48f-8af4-83eb-bb53-0ce4abf3cf6c"
created_at: "2026-11-21T19:44:16.535Z"
updated_at: "2026-11-22T07:34:27.464Z"
source: "https://chatgpt.com/g/g-p-6b0292d065cc8191af7b1f4574cbe3f6/c/6b01f48f-8af4-83eb-bb53-0ce4abf3cf6c"
---

# Magic 8 Ball bauen

## User

Wie würdest du einen magic8 ball fier Garmin Connect IQ bauen ?

## Assistant

Ich würde den **Magic 8 Ball für Garmin Connect IQ** als kleine, humorvolle **Watch-App in Monkey C** entwickeln. Mit einem besonderen Feature: Du schüttelst deine Garmin-Uhr, und die magische Kugel beantwortet deine Frage. 🎱

Das Ganze sollte bewusst simpel, aber mit schönen Animationen und etwas Retro-Charme umgesetzt werden.

## 1. Das Konzept

<box gap={2}>
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="lg" padding={2} align="center" gap={1}>
        <svg viewBox="0 0 120 120" width="100%">
          <circle cx="60" cy="60" r="55" fill="#111827" stroke="#555d70" strokeWidth="3"/>
          <circle cx="60" cy="60" r="41" fill="#222a39"/>
          <circle cx="60" cy="60" r="29" fill="#f8fafc"/>
          <text x="60" y="76" textAnchor="middle" fontSize="44" fontWeight="bold" fill="#111827">8</text>
        </svg>
        <text weight="medium" size="xs">1. Frage stellen</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="lg" padding={2} align="center" gap={1}>
        <svg viewBox="0 0 120 120" width="100%">
          <circle cx="60" cy="60" r="55" fill="#111827" stroke="#555d70" strokeWidth="3"/>
          <circle cx="60" cy="60" r="42" fill="#0a1025"/>
          <path d="M60 29 L96 89 L24 89 Z" fill="#355ce5" opacity=".8"/>
          <text x="60" y="64" fontSize="15" fill="white" textAnchor="middle" fontWeight="bold">???</text>
          <path d="M10 15 L30 8 M90 8 L110 20 M10 105 L30 112" stroke="#f59e0b" strokeWidth="4" strokeLinecap="round"/>
        </svg>
        <text weight="medium" size="xs">2. Schütteln</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="lg" padding={2} align="center" gap={1}>
        <svg viewBox="0 0 120 120" width="100%">
          <circle cx="60" cy="60" r="55" fill="#111827" stroke="#555d70" strokeWidth="3"/>
          <circle cx="60" cy="60" r="42" fill="#080d25"/>
          <path d="M60 27 L99 92 L21 92 Z" fill="#2545d6"/>
          <text x="60" y="61" fontSize="12" fill="white" textAnchor="middle" fontWeight="bold">YES</text>
          <text x="60" y="75" fontSize="11" fill="white" textAnchor="middle">IT IS!</text>
        </svg>
        <text weight="medium" size="xs">3. Antwort</text>
      </box>
    </grid-item>
  </grid>
  <caption>Konzeptionelle Darstellung der drei App-Zustände, nicht die finale Grafik.</caption>
</box>

Der Ablauf wäre:

1. App starten: Eine klassische schwarze 8-Ball-Kugel erscheint.
2. Nutzer denkt sich eine Ja/Nein-Frage aus.
3. Uhr schütteln oder alternativ START drücken.
4. Kugel wackelt, optional mit kurzer Vibration.
5. Die Antwort erscheint im typischen blauen Dreieck.
6. Erneutes Schütteln startet die nächste Runde.

## 2. Antworten des Magic 8 Ball

Ich würde die klassischen 20 Antworten verwenden, aufgeteilt in drei Kategorien.

{@body const answers = [{type:"Positiv",color:"#16a34a",items:["It is certain","Without a doubt","Yes definitely","You may rely on it","As I see it, yes","Most likely","Outlook good","Yes","Signs point to yes","It is decidedly so"]},{type:"Neutral",color:"#d97706",items:["Reply hazy, try again","Ask again later","Better not tell you now","Cannot predict now","Concentrate and ask again"]},{type:"Negativ",color:"#dc2626",items:["Don't count on it","My reply is no","My sources say no","Outlook not so good","Very doubtful"]}]}
{@body const [picked,setPicked] = DIL.useState(null)}
<box border radius="xl" padding={3} gap={3}>
  <row align="center" justify="between">
    **Magic 8 Ball – Antwortgenerator**
    <badge color="secondary">Demo</badge>
  </row>
  <box align="center" gap={2}>
    <box width="190px" aspectRatio="1/1">
      <svg viewBox="0 0 200 200" width="100%">
        <defs>
          <radialGradient id="ballShade" cx="30%" cy="22%" r="85%">
            <stop offset="0%" stopColor="#424956"/>
            <stop offset="48%" stopColor="#141821"/>
            <stop offset="100%" stopColor="#030407"/>
          </radialGradient>
        </defs>
        <circle cx="100" cy="100" r="97" fill="url(#ballShade)" stroke="#4b5563" strokeWidth="2"/>
        <circle cx="100" cy="100" r="70" fill="#050b22" stroke="#242b40" strokeWidth="3"/>
        {#if picked===null}
          <circle cx="100" cy="100" r="48" fill="#f8fafc"/>
          <text x="100" y="124" textAnchor="middle" fill="#111827" fontSize="73" fontWeight="bold">8</text>
        {:else}
          <path d="M100 47 L155 143 L45 143 Z" fill="#284ce0" stroke="#637aff" strokeWidth="2"/>
          {#each picked.lines as line,i}
            <text x="100" y={101+(i-(picked.lines.length-1)/2)*14} fill="white" textAnchor="middle" fontSize="11" fontWeight="bold">{line}</text>
          {/each}
        {/if}
      </svg>
    </box>
    <text color="secondary" size="sm" textAlign="center">{picked===null?"Think of a question...":picked.type+" answer"}</text>
    <button block onClick={()=>{const group=answers[Math.floor(Math.random()*answers.reduce((s,a)=>s+a.items.length,0))];let idx=Math.floor(Math.random()*20);let item;for(const a of answers){if(idx<a.items.length){item={type:a.type,text:a.items[idx]};break;}idx-=a.items.length;}const words=item.text.split(" ");const lines=[];let line="";for(const word of words){if((line+" "+word).trim().length>12&&line){lines.push(line);line=word;}else{line=(line+" "+word).trim();}}if(line)lines.push(line);setPicked({...item,lines});}}><icon name="shuffle" size="sm"/> Shake the Ball</button>
  </box>
</box>

Für die eigentliche Garmin-App würde ich zusätzlich **Deutsch und Englisch** unterstützen, mit möglichst kurzen Antworten, damit sie auf kleinen Displays lesbar bleiben.

## 3. Technische Umsetzung in Connect IQ

| Bereich | Meine Empfehlung |
|---|---|
| Projekttyp | Watch App |
| Sprache | Monkey C |
| UI | Custom `WatchUi.View` |
| Darstellung | `Dc`-Zeichenfunktionen und Bitmap-Ressourcen |
| Schütteln | `Toybox.Sensor` / Beschleunigungssensor, soweit vom Gerät unterstützt |
| Alternative | START-/SELECT-Taste oder Touch |
| Animation | Timerbasierte Frames |
| Feedback | `Toybox.Attention` für Vibration |
| Einstellungen | Sprache, Vibration, Animation |
| Internet | Nicht erforderlich |

### Schüttelerkennung

Das wäre für mich der spannendste Teil.

Anhand der Beschleunigungswerte würde ich erkennen, ob die Uhr mehrfach schnell hin- und herbewegt wird.

Wichtig dabei:

- Mindestens zwei bis drei deutliche Bewegungsimpulse innerhalb eines kurzen Zeitfensters.
- Ein einzelner Armruck darf keine Antwort auslösen.
- Während der Animation wird die Erkennung deaktiviert.
- Nach der Antwort gilt eine kurze Cooldown-Zeit.

**Wichtige Einschränkung:** Die Verfügbarkeit kontinuierlicher Beschleunigungsdaten hängt vom Garmin-Gerät und den Connect-IQ-APIs ab. Deshalb würde ich Schütteln als optionales Feature implementieren und die Bedienung über Tasten/Touch auf allen unterstützten Geräten sicherstellen.

## 4. Die Animation

Ich würde keine aufwendigen Videos oder Bildsequenzen verwenden, sondern die Animation direkt zeichnen.

<box gap={2}>
  <grid columns={3} gap={2}>
    {#each [{label:"Idle",angle:0,scale:1},{label:"Shaking",angle:-12,scale:.94},{label:"Reveal",angle:0,scale:1}] as phase,i}
      <grid-item>
        <box background="surface-secondary" radius="lg" padding={2} align="center" gap={1}>
          <svg viewBox="0 0 100 100" width="100%">
            <g transform={`rotate(${phase.angle} 50 50)`}>
              <circle cx="50" cy="50" r="46" fill="#111827" stroke="#626a78" strokeWidth="2"/>
              <circle cx="50" cy="50" r="34" fill="#060c25"/>
              {#if i===0}
                <circle cx="50" cy="50" r="24" fill="#f8fafc"/>
                <text x="50" y="61" fontSize="34" fontWeight="bold" fill="#111827" textAnchor="middle">8</text>
              {:else if i===1}
                <path d="M50 24 L77 72 L23 72 Z" fill="#233a9c" opacity=".5"/>
                <text x="50" y="55" textAnchor="middle" fontSize="17" fill="white">?</text>
              {:else}
                <path d="M50 22 L79 75 L21 75 Z" fill="#2c50d9"/>
                <text x="50" y="56" textAnchor="middle" fontSize="12" fill="white">YES!</text>
              {/if}
            </g>
          </svg>
          <text size="xs" weight="medium">{phase.label}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

Die Animation sollte nur etwa 1–1,5 Sekunden dauern. Ein kleines Wackeln, das Erscheinen des Dreiecks und eine kurze Vibration reichen aus.

## 5. Projektstruktur

```text
Magic8Ball/
├── source/
│   ├── Magic8BallApp.mc
│   ├── Magic8BallView.mc
│   ├── Magic8BallDelegate.mc
│   ├── ShakeDetector.mc
│   ├── AnswerProvider.mc
│   └── AnimationController.mc
├── resources/
│   ├── drawables/
│   ├── strings/
│   └── settings/
└── manifest.xml
```

Die Architektur würde ich bewusst schlank halten. Keine Datenbank, keine Netzwerkverbindung, keine komplexe Persistenz.

## 6. Was ich für Version 1.0 festlegen würde

**MVP:**

- Klassische schwarze Magic-8-Ball-Optik
- 20 Antworten
- Deutsch/Englisch
- Schüttelerkennung auf kompatiblen Geräten
- Bedienung über Taste und Touch
- Kleine Reveal-Animation
- Optionales Vibrationsfeedback
- Unterstützung für runde und rechteckige Garmin-Displays

Später könnte man noch einen **Sarcastic Mode** ergänzen, mit Antworten wie „Ask your legs“, „Computer says no“ oder „Go ride your bike“.

Mein wichtigster Designentscheid wäre: **Die App muss sich wie ein echtes kleines Spielzeug anfühlen, nicht wie ein Formular auf einer Sportuhr.** Deshalb würde ich möglichst alles auf einem einzigen Screen realisieren.

Und gerade weil du bereits mit Monkey C und deinem Peak Flow Tracker arbeitest, wäre das ein schönes kleines Nebenprojekt, um Animationen, Sensorik und gerätespezifische Eingaben auszuprobieren.

## User

Ist watch App der richtige Projekt Type ?

## Assistant

Ja, **Watch App ist der richtige Projekttyp** für deinen Magic 8 Ball in Garmin Connect IQ.

Eine Watch App bietet genau die Funktionen, die wir brauchen:

- **Vollbild-UI** für die Magic-8-Ball-Kugel und Animationen.
- **Tasten- und Touchbedienung** zum Auslösen einer Antwort.
- **Beschleunigungssensor** zur Schüttelerkennung, sofern vom Gerät und der API unterstützt.
- **Vibrationsfeedback** bei der Antwort.
- **Keine Aktivitätsaufzeichnung** – anders als bei deinem Peak Flow Tracker benötigen wir keine FIT-Datei oder Garmin-Connect-Aktivität.

### Warum nicht die anderen Projekttypen?

| Projekttyp | Eignung |
|---|---|
| **Watch App** | <icon name="check-circle" color="success" inline/> Ideal |
| Widget / Glance | Eher für kurze Informationsanzeigen |
| Watch Face | Für dauerhaft angezeigte Zifferblätter |
| Data Field | Für Daten während einer Sportaktivität |

**Meine Empfehlung:** Erstelle eine `Watch App` mit einer eigenen `WatchUi.View` und einem `WatchUi.InputDelegate`.

Ein technisches Detail sollten wir früh prüfen: Ob die gewünschten Garmin-Geräte die Beschleunigungsdaten innerhalb einer Watch App für die Schüttelerkennung bereitstellen. Die START-Taste sollte deshalb immer als Alternative funktionieren.

## User

wie würdest du ein du ein about screen mit einbauen - oder lassen?

## Assistant

Ich würde **einen About-Screen einbauen, aber bewusst minimalistisch halten**. Beim Magic 8 Ball soll die eigentliche Bedienung möglichst einfach bleiben.

### Mein Vorschlag

**Hauptscreen:** Ausschließlich der Magic 8 Ball. Keine sichtbaren Menüs oder zusätzlichen Buttons.

**About-Screen:** Über das Garmin-Systemmenü (MENU-Taste lange drücken, sofern unterstützt) erreichbar.

<box background="surface-secondary" radius="xl" padding={3} align="center" gap={2}>
  <box background="#080b13" radius={{topLeft:"full",topRight:"full",bottomLeft:"full",bottomRight:"full"}} width="220px" height="220px" align="center" justify="center" gap={1} theme="dark">
    <title size="lg" color="#FFFFFF">MAGIC 8 BALL</title>
    <text color="#A5B4FC" size="xs">Version 1.0.0</text>
    <box padding={2}>
      <svg viewBox="0 0 100 100" width="64px" height="64px">
        <circle cx="50" cy="50" r="47" fill="#242a37" stroke="#717b91" strokeWidth="2"/>
        <circle cx="50" cy="50" r="29" fill="#f8fafc"/>
        <text x="50" y="63" textAnchor="middle" fontSize="39" fontWeight="bold" fill="#111827">8</text>
      </svg>
    </box>
    <text color="#FFFFFF" weight="medium" size="sm">by PeakAce5</text>
    <text color="#9CA3AF" size="3xs">Ask. Shake. Believe.</text>
  </box>
  <caption>Konzept für einen kompakten About-Screen auf einer runden Garmin-Uhr.</caption>
</box>

### Technische Umsetzung

Ich würde dafür **keinen eigenen Menüpunkt im Hauptscreen** anzeigen, sondern das native Connect-IQ-Menü verwenden:

```text
Magic 8 Ball
    │
    ├── Shake / START → Answer
    │
    └── MENU (long press)
           ├── About
           └── Settings (optional)
```

Den About-Screen würde ich als eigene `WatchUi.View` implementieren und über `WatchUi.pushView()` öffnen. Zurück geht es über die BACK-Taste.

### Was gehört hinein?

- App-Name: Magic 8 Ball
- Version (aus der App-Konfiguration)
- Entwickler/Brand: PeakAce5
- Kleiner Claim: *Ask. Shake. Believe.*

**Was ich weglassen würde:** Lange Beschreibungstexte, Lizenzinformationen und Links, die auf dem kleinen Display ohnehin kaum sinnvoll nutzbar sind.

Für Version 1.0 würde ich den About-Screen direkt vorsehen. Er ist wenig Aufwand, unterstützt dein Branding und hält die eigentliche App-Oberfläche sauber.

## User

so machen wir das, evtl. den 8 ball in der PeakAce5 brand farben halten?

## Assistant

Ja, definitiv! 🎱 Ich würde den Magic 8 Ball im **PeakAce5-Branding** gestalten, aber seine klassische Optik beibehalten.

Meine Empfehlung: **Schwarz als Grundfarbe, mit dezenten Pink-/Violett-Akzenten.** So bleibt die Kugel sofort als Magic 8 Ball erkennbar und bekommt gleichzeitig einen eigenständigen Look.

- **Kugelkörper:** Tiefschwarz mit leichtem Anthrazit-Verlauf.
- **Ring um die 8:** Violett statt klassischem Weiß.
- **Zahl 8:** Weiß für einen starken Kontrast.
- **Antwortdreieck:** Leuchtendes Violett mit dezentem Pink-Akzent.
- **Antworttext:** Weiß, damit er auch auf kleinen Garmin-Displays gut lesbar bleibt.

Die Farben würde ich sparsam einsetzen, damit es nicht nach einer überladenen Gaming-App aussieht.

Für die Umsetzung würde ich den Stil auf **Hauptscreen, Antwortansicht und About-Screen** übertragen.

Ein wichtiger Punkt: Das Bild ist zunächst ein Designkonzept. Die endgültige Garmin-Oberfläche würde ich deutlich reduzierter gestalten, damit sie auch auf kleineren Displays funktioniert.

Das PeakAce5-Logo würde ich außerdem als eigenes Asset einbinden, statt es nachzuzeichnen.

## User

du hast die falschen brand farben verwendet shcaue in PeakAce5 Projekt

## Assistant

Du hast recht, mein Fehler! Das Neon-Grün gehört definitiv nicht zu PeakAce5.

Aus unserem bisherigen PeakAce5-Konzept habe ich **Schwarz, Anthrazit und dezente Pink-/Violett-Akzente** als Designrichtung.

Ich habe nach der Brand-Definition gesucht, konnte aber die verbindlichen Farbwerte aus dem PeakAce5-Projekt nicht abrufen. Deshalb möchte ich keine HEX-Werte erfinden.

Für den Magic 8 Ball würde ich Folgendes festlegen:

- **Kugel:** Klassisches Schwarz mit anthrazitfarbenen Reflexionen.
- **Zahl 8:** Weiß, mit einem dezenten Markenakzent.
- **Antwortdreieck:** Violett statt klassischem Blau.
- **Animation:** Kurzer Pink-/Violett-Effekt beim Schütteln.
- **About-Screen:** Schwarzer Hintergrund, originales PeakAce5-Logo und dezente Akzente.

Das ursprüngliche Magic-8-Ball-Design bleibt dabei klar erkennbar.

**Kannst du mir die `brand-design.md` aus dem PeakAce5-Projekt hier bereitstellen?** Dann kann ich die Farben und das Logo exakt übernehmen und den Entwurf entsprechend korrigieren.

## Assistant

Perfekt, damit haben wir jetzt die **offiziellen Peak As(s) 5 Brand-Vorgaben**. Die vorherige Version mit Neon-Grün war falsch.

Aus deiner `colors.md` ergibt sich diese verbindliche Farbpalette:

<box gap={2}>
  <grid columns={3} gap={2}>
    {#each [{name:"Background",hex:"#090909"},{name:"Surface",hex:"#151515"},{name:"Peak Pink",hex:"#FF365F"},{name:"Peak Violet",hex:"#C56CFF"},{name:"Primary Text",hex:"#F5F5F5"},{name:"Secondary Text",hex:"#A0A0A0"}] as c}
      <grid-item>
        <box gap={1}>
          <box background={c.hex} height="46px" radius="md" border={{size:1,color:"subtle"}}/>
          <text weight="medium" size="xs">{c.name}</text>
          <text color="secondary" size="2xs" tabularNums>{c.hex}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

Entscheidend ist auch die **90/10-Regel**: etwa 90 % neutrale Farben und nur 10 % Pink/Violett. Pink ist dabei der primäre Akzent, Violett der sekundäre.

Für den Magic 8 Ball würde ich außerdem das **A♠5-Symbol** nur dezent im About-Screen verwenden. Die Kugel selbst soll weiterhin wie ein klassischer Magic 8 Ball aussehen.

Das ist die korrigierte Designrichtung für den About-Screen.

Für die tatsächliche Garmin-Implementierung würde ich den umlaufenden pinken Ring noch zurücknehmen und das Branding etwas kleiner halten. So entspricht die Darstellung stärker dem minimalistischen Brand Guide und lässt sich besser auf kleinen Uhrendisplays umsetzen.

**Damit haben wir jetzt eine verlässliche Designgrundlage** für den Magic 8 Ball – einschließlich Farbwerten, Typografie und A♠5-Markenidentität.

## User

Baue mir eine Spezifikation für spec driven development zusammen, frage mich ggf. noch mal unklare sachen ab.

## Assistant

Ich würde für den **Magic 8 Ball eine schlanke, aber implementierungsreife SDD-Spezifikation** erstellen. Sie soll direkt als Grundlage für GitHub Copilot oder Codex dienen, ohne dass wir unnötig viele Dokumente und Planungsstufen benötigen.

Die bisherigen Entscheidungen sind bereits ausreichend, um den Großteil der Spezifikation festzulegen.

## Festgelegter Umfang

| Bereich | Entscheidung |
|---|---|
| Plattform | Garmin Connect IQ |
| Projekttyp | Watch App |
| Programmiersprache | Monkey C |
| Design | Peak As(s) 5 Dark Theme |
| Bedienung | Schütteln, START/SELECT, Touch |
| Spielprinzip | Klassischer Magic 8 Ball |
| Antworten | 20 klassische Antworten |
| Sprachen | Englisch und Deutsch |
| Animation | Kurze Shake- und Reveal-Animation |
| Feedback | Optionale Vibration |
| About | Über App-Menü erreichbar |
| Internet | Nicht erforderlich |
| Speicherung | Keine Spielhistorie |

### Vorgeschlagene Struktur

```text
specs/
├── 001-magic-8-ball/
│   └── spec.md
└── references/
    └── brand/
        ├── brand-guide.md
        ├── colors.md
        └── typography.md
```

Die Spezifikation würde ich auf Englisch verfassen, mit klaren Requirements, User Stories, Akzeptanzkriterien, UI-Zuständen, technischen Randbedingungen und Testfällen.

Die drei hochgeladenen Brand-Dokumente bleiben dabei die verbindliche Quelle. Insbesondere verwenden wir `#090909` als Hintergrund, `#FF365F` als primären Akzent und `#C56CFF` als sekundären Akzent.

## Drei Punkte würde ich vor der finalen Spezifikation noch klären

{@body const [shake,setShake]=DIL.useState("optional")}
{@body const [language,setLanguage]=DIL.useState("device")}
{@body const [settings,setSettings]=DIL.useState("minimal")}
<box border radius="xl" padding={3} gap={4}>
  <form gap={4} onSubmit={()=>GenUI.issueNewTurn("Erstelle jetzt die vollständige englische SDD-Spezifikation als Markdown für Garmin Magic 8 Ball, basierend auf den hochgeladenen Peak As(s) 5 Brand-Dokumenten und allen bisherigen Entscheidungen. Meine Festlegungen: Schüttelerkennung: "+shake+"; Sprache: "+language+"; Einstellungen: "+settings+". Ergänze Requirements, User Stories, Acceptance Criteria, UI-State-Machine, Garmin-Kompatibilität, Fehlerbehandlung und Testfälle. Keine unnötigen zusätzlichen Dokumente.")}>
    <box gap={2}>
      <text weight="medium">1. Wie wichtig ist die Schüttelerkennung?</text>
      <radio-group direction="col" value={shake} onChange={setShake}>
        <radio value="optional">Optional – Schütteln auf unterstützten Geräten, sonst Taste/Touch (empfohlen)</radio>
        <radio value="required">Pflicht – nur Geräte mit unterstützter Schüttelerkennung</radio>
        <radio value="button">Nur Taste/Touch in Version 1.0</radio>
      </radio-group>
    </box>
    <divider color="subtle"/>
    <box gap={2}>
      <text weight="medium">2. Wie soll die Sprache gewählt werden?</text>
      <radio-group direction="col" value={language} onChange={setLanguage}>
        <radio value="device">Automatisch anhand der Garmin-Gerätesprache (empfohlen)</radio>
        <radio value="manual">Manuell in den App-Einstellungen wählbar</radio>
        <radio value="english">Nur Englisch in Version 1.0</radio>
      </radio-group>
    </box>
    <divider color="subtle"/>
    <box gap={2}>
      <text weight="medium">3. Welche Einstellungen soll die App anbieten?</text>
      <radio-group direction="col" value={settings} onChange={setSettings}>
        <radio value="minimal">Minimal – Vibration ein/aus, About (empfohlen)</radio>
        <radio value="extended">Erweitert – Vibration, Animation, Sprache und About</radio>
        <radio value="none">Keine Einstellungen – nur About</radio>
      </radio-group>
    </box>
    <button submit block>Festlegen und vollständige Spezifikation erstellen <icon name="arrow-right" inline/></button>
  </form>
</box>

**Meine Empfehlung:** Alle drei vorausgewählten Optionen. Damit bleibt die App klein, auf möglichst vielen Garmin-Geräten nutzbar und einfach zu warten.

Die finale `spec.md` soll anschließend so konkret sein, dass ein Coding-Agent direkt daraus implementieren kann, ohne weitere Produktentscheidungen treffen zu müssen.

## User

Erstelle jetzt die vollständige englische SDD-Spezifikation als Markdown für Garmin Magic 8 Ball, basierend auf den hochgeladenen Peak As(s) 5 Brand-Dokumenten und allen bisherigen Entscheidungen. Meine Festlegungen: Schüttelerkennung: optional; Sprache: device; Einstellungen: minimal. Ergänze Requirements, User Stories, Acceptance Criteria, UI-State-Machine, Garmin-Kompatibilität, Fehlerbehandlung und Testfälle. Keine unnötigen zusätzlichen Dokumente.

## Assistant

Hier ist die vollständige englische SDD-Spezifikation für **Magic 8 Ball**, ausgelegt für Garmin Connect IQ und Monkey C.

Sie berücksichtigt die bisherigen Entscheidungen, die drei Peak As(s) 5 Brand-Dokumente sowie die technischen Anforderungen an unterschiedliche Garmin-Geräte.

<WritingBlock id="58321" variant="document"># SPEC-001 — Magic 8 Ball for Garmin Connect IQ

**Status:** Ready for Implementation Planning  
**Version:** 1.0  
**Application:** Magic 8 Ball  
**Brand:** Peak As(s) 5  
**Platform:** Garmin Connect IQ  
**Application Type:** Watch App  
**Programming Language:** Monkey C

---

## 1. Overview

### 1.1 Purpose

Magic 8 Ball is a lightweight, entertaining Garmin smartwatch application inspired by the classic Magic 8 Ball fortune-telling toy.

The user thinks of a yes/no question, shakes the watch or presses a button, and receives a randomly selected answer.

The application combines the recognizable Magic 8 Ball experience with the minimal visual identity of Peak As(s) 5.

### 1.2 Product Vision

**Ask. Shake. Believe.**

The application should feel like a small interactive toy rather than a traditional smartwatch utility.

The experience must be:

- Simple and intuitive
- Fast and responsive
- Visually recognizable
- Entertaining
- Accessible through physical buttons
- Compatible with touch-enabled devices
- Functional without internet connectivity

The application must not require accounts, external services, or activity recording.

### 1.3 Design Philosophy

The application follows the Peak As(s) 5 principles:

- Minimal but not sterile
- Confident but not arrogant
- Humorous without becoming childish
- Strong visual hierarchy
- Limited use of accent colors
- High readability

The Magic 8 Ball remains the primary visual element.

Branding must complement the experience without dominating it.

---

## 2. Scope

### 2.1 In Scope — Version 1.0

- Standalone Connect IQ Watch App
- Classic Magic 8 Ball visual representation
- 20 traditional Magic 8 Ball answers
- Random answer selection
- Physical button interaction
- Touch interaction on supported devices
- Optional accelerometer-based shake detection
- Shake animation
- Answer reveal animation
- Optional vibration feedback
- Automatic language selection
- English and German localization
- Minimal application settings
- About screen
- Peak As(s) 5 branding
- Support for compatible round and rectangular displays

### 2.2 Out of Scope

The following features are explicitly excluded from version 1.0:

- Internet connectivity
- Garmin Connect activity recording
- FIT file generation
- User accounts
- Answer history
- Cloud synchronization
- Question input
- Voice recognition
- Custom answer management
- User-selectable themes
- Manual language selection
- Paid functionality
- Advertisements
- Analytics or tracking
- Background execution
- Companion smartphone application

### 2.3 Future Possibilities

Potential future enhancements include:

- Sarcastic answer mode
- Custom answer packs
- Additional languages
- Alternative animation styles
- Optional sound effects, where supported

These features must not influence the complexity of the initial implementation.

---

## 3. Target Platform and Compatibility

### REQ-PLATFORM-001 — Application Type

The application MUST be implemented as a Garmin Connect IQ Watch App.

It MUST use Monkey C and the official Garmin Connect IQ SDK.

### REQ-PLATFORM-002 — Device Support

The application MUST support compatible Garmin smartwatches providing the required Watch App APIs.

The implementation MUST consider:

- Round displays
- Rectangular displays
- Different screen resolutions
- Different color capabilities
- Touch-enabled devices
- Button-only devices

No specific Garmin device model is mandated by this specification.

The implementation plan MUST establish a supported-device matrix based on the installed Connect IQ SDK, required API level, available memory, and input capabilities.

### REQ-PLATFORM-003 — Minimum SDK Version

The minimum Connect IQ API level MUST be determined during technical planning.

It MUST be the lowest practical API level supporting the required functionality.

Optional features MUST NOT unnecessarily increase the minimum supported API level.

### REQ-PLATFORM-004 — Offline Operation

All application functionality MUST work offline.

The application MUST NOT require network permissions.

### REQ-PLATFORM-005 — Resource Efficiency

The application MUST:

- Avoid unnecessary background processing
- Stop animations when no longer required
- Release or deactivate sensor subscriptions when unused
- Minimize memory allocations during rendering
- Avoid continuous screen updates while idle
- Respect device limitations

---

## 4. User Experience

### 4.1 Main Interaction

The primary user flow is:

1. The user launches Magic 8 Ball.
2. The application displays the classic 8-ball.
3. The user thinks of a yes/no question.
4. The user shakes the watch or activates the primary input.
5. A short animation starts.
6. A randomly selected answer appears.
7. Optional vibration feedback is triggered.
8. The user can repeat the interaction.

The entire interaction MUST take place within a single main screen.

### 4.2 Main Screen

The initial screen MUST display:

- A large black Magic 8 Ball
- A centered white circular area
- A clearly visible black number 8

A subtle instruction MAY be displayed, such as:

**"Shake or press START"**

The instruction MUST NOT interfere with the ball illustration.

The ball MUST remain the dominant visual element.

### 4.3 Answer Screen

After the animation, the ball MUST display its answer.

The answer presentation SHOULD resemble the traditional Magic 8 Ball answer window:

- Dark circular viewing area
- Centered triangular answer region
- High-contrast answer text

The answer text MUST:

- Remain readable on small displays
- Support multiple lines
- Be centered
- Avoid clipping
- Use an appropriate font size
- Remain visible until the next interaction

Long localized answers MAY use shorter semantically equivalent translations.

### 4.4 Repeated Interaction

After an answer is displayed, another valid interaction MUST trigger a new answer cycle.

The user MUST NOT need to navigate back to the initial screen.

---

## 5. User Stories

### US-001 — Launch Magic 8 Ball

**As a user,**  
I want to open the Magic 8 Ball application,  
so that I can immediately start using it.

#### Acceptance Criteria

- Given the application starts successfully, the main screen is displayed.
- The Magic 8 Ball is immediately recognizable.
- No introductory wizard is required.
- No login or network connection is required.
- The application is ready for interaction.

### US-002 — Generate an Answer

**As a user,**  
I want to press a physical button to generate an answer,  
so that I can use the application on any supported device.

#### Acceptance Criteria

- The primary action is available through a supported physical button.
- A valid input starts the answer sequence.
- One answer is selected from the defined answer collection.
- The answer is displayed after the reveal animation.
- Repeated valid interactions generate new answer cycles.

### US-003 — Shake the Watch

**As a user,**  
I want to shake my watch to generate an answer,  
so that the interaction resembles a real Magic 8 Ball.

#### Acceptance Criteria

- Shake detection is enabled only when the required sensor functionality is supported.
- A deliberate shaking gesture triggers the answer sequence.
- Ordinary wrist movement SHOULD NOT trigger an answer.
- Shake detection is disabled during the reveal animation.
- Unsupported devices remain fully usable through physical buttons.
- Missing sensor functionality MUST NOT cause application failure.

### US-004 — Touch Interaction

**As a user,**  
I want to tap the Magic 8 Ball,  
so that I can generate answers on a touch-enabled device.

#### Acceptance Criteria

- Touch interaction is supported when available.
- Tapping the ball triggers the same behavior as the primary button.
- Touch interaction MUST NOT be required for application operation.
- Input events occurring during animation MUST NOT initiate overlapping answer sequences.

### US-005 — Animated Answer Reveal

**As a user,**  
I want to see a short animation before the answer appears,  
so that the interaction feels entertaining.

#### Acceptance Criteria

- A valid interaction starts a shake animation.
- The animation transitions into the answer reveal.
- The complete animation SHOULD take approximately 1–1.5 seconds.
- The animation MUST remain responsive and non-blocking.
- The final answer remains visible.
- The animation MUST NOT cause unnecessary battery consumption.

### US-006 — Vibration Feedback

**As a user,**  
I want optional vibration feedback,  
so that the answer reveal feels more tactile.

#### Acceptance Criteria

- Vibration is enabled by default.
- The user can disable vibration in settings.
- The setting persists across application launches.
- Vibration is triggered only when supported.
- Unsupported vibration functionality does not interrupt gameplay.
- Vibration MUST be short and unobtrusive.

### US-007 — Automatic Localization

**As a user,**  
I want the application to use my Garmin device language,  
so that I do not need to configure localization manually.

#### Acceptance Criteria

- English and German are supported.
- The application uses the device's language through Connect IQ localization resources.
- English is the fallback language.
- All visible application strings are localized.
- Answers are localized.
- No manual language setting is provided.
- The application remains functional if a localization resource is unavailable.

### US-008 — Application Settings

**As a user,**  
I want to enable or disable vibration,  
so that I can control the application's feedback.

#### Acceptance Criteria

- Settings are accessible through the application menu.
- A vibration on/off option is provided.
- The current setting is displayed.
- Changes are persisted.
- Settings do not require restarting the application.
- No additional configuration options are required for version 1.0.

### US-009 — About Screen

**As a user,**  
I want to view basic information about the application,  
so that I can identify its version and creator.

#### Acceptance Criteria

The About screen MUST display:

- Application name: Magic 8 Ball
- Application version
- Brand: Peak As(s) 5
- Brand symbol: A♠5
- Tagline: Ask. Shake. Believe.

Additional requirements:

- The About screen is accessible through the application menu.
- The version MUST come from a single authoritative application version source.
- The screen MUST follow the Peak As(s) 5 design system.
- The user can return to the previous screen using standard navigation.
- The screen MUST NOT contain unnecessary information.

---

## 6. Answer System

### REQ-ANSWER-001 — Answer Collection

The application MUST contain the traditional 20 Magic 8 Ball answers.

#### Positive Answers — 10

1. It is certain
2. It is decidedly so
3. Without a doubt
4. Yes definitely
5. You may rely on it
6. As I see it, yes
7. Most likely
8. Outlook good
9. Yes
10. Signs point to yes

#### Neutral Answers — 5

11. Reply hazy, try again
12. Ask again later
13. Better not tell you now
14. Cannot predict now
15. Concentrate and ask again

#### Negative Answers — 5

16. Don't count on it
17. My reply is no
18. My sources say no
19. Outlook not so good
20. Very doubtful

### REQ-ANSWER-002 — Random Selection

Every answer MUST have an equal selection probability.

The selection algorithm MUST choose uniformly from the 20 available answers.

The resulting category probabilities are:

- Positive: 50%
- Neutral: 25%
- Negative: 25%

The implementation MUST NOT use separate equally weighted category selection.

Repeated answers are allowed.

The application MUST NOT guarantee that consecutive answers are different.

### REQ-ANSWER-003 — Answer Localization

Each answer MUST have a stable internal identifier.

Example:

`ANSWER_001`

Localized text MUST be resolved through resource definitions or an equivalent maintainable localization mechanism.

Answer selection MUST be independent of the current language.

### REQ-ANSWER-004 — Answer Categories

Answers SHOULD retain their internal category:

- Positive
- Neutral
- Negative

Categories are metadata only.

Version 1.0 MUST NOT use traffic-light colors to indicate answer categories.

The answer presentation MUST remain consistent with the Magic 8 Ball visual identity.

### REQ-ANSWER-005 — Entertainment Purpose

The application is intended for entertainment only.

Answers MUST NOT be presented as factual predictions or professional advice.

A short entertainment disclaimer MAY be included in the store description.

---

## 7. Input Handling

### REQ-INPUT-001 — Unified Input

All supported primary interactions MUST invoke the same answer-generation workflow.

Supported input methods:

- Physical button
- Touch
- Shake gesture

Input-specific implementations MUST NOT duplicate answer-generation logic.

### REQ-INPUT-002 — Physical Buttons

The application MUST provide a primary action through the device's supported confirmation/select input.

START or SELECT SHOULD be used where available.

BACK and MENU inputs MUST retain their appropriate navigation behavior.

### REQ-INPUT-003 — Touch

Touch input MUST be enabled only on supported devices.

The main ball region SHOULD act as the primary touch target.

### REQ-INPUT-004 — Shake Detection

Shake detection is OPTIONAL.

It MUST be implemented as an isolated capability.

The application MUST determine whether the required accelerometer data is available through the supported Connect IQ APIs.

The implementation SHOULD use:

- Acceleration magnitude or changes in acceleration
- Multiple significant motion impulses
- A short detection window
- A configurable internal threshold
- A cooldown mechanism

Thresholds are internal implementation parameters, not user settings.

### REQ-INPUT-005 — Shake Detection Calibration

Shake thresholds MUST be evaluated on representative supported hardware.

The implementation MUST attempt to distinguish deliberate shaking from:

- Walking
- Normal arm movement
- Raising the wrist
- Button interaction

A perfect classification guarantee is not required.

### REQ-INPUT-006 — Input Locking

While the application is animating:

- New answer requests MUST be ignored.
- Multiple animations MUST NOT overlap.
- Multiple answer selections MUST NOT occur.
- Shake detection MUST NOT trigger another cycle.

Input handling MUST return to its normal state after animation completion.

---

## 8. UI State Machine

### 8.1 States

The main application MUST use the following logical states:

| State | Description |
|---|---|
| IDLE | Initial ball displaying the number 8 |
| SHAKING | Shake animation is active |
| REVEALING | Answer reveal animation is active |
| ANSWER | Selected answer is displayed |

Settings and About are separate navigation views.

### 8.2 State Transitions

```text
Application Start
       |
       v
     IDLE
       |
       | Valid Primary Input
       v
    SHAKING
       |
       | Shake Animation Completed
       v
   REVEALING
       |
       | Reveal Animation Completed
       v
     ANSWER
       |
       | Valid Primary Input
       v
    SHAKING
```

### 8.3 Transition Rules

- Application startup MUST enter IDLE.
- A valid primary input in IDLE MUST enter SHAKING.
- A valid primary input in ANSWER MUST enter SHAKING.
- SHAKING MUST transition to REVEALING.
- REVEALING MUST transition to ANSWER.
- Primary input during SHAKING or REVEALING MUST be ignored.
- The answer MUST be selected exactly once per accepted interaction.
- The current answer MUST remain visible until another accepted interaction or application exit.

### 8.4 Navigation Behavior

The application menu MUST be accessible through supported device navigation.

The menu MUST contain:

```text
Magic 8 Ball
    |
    +-- Settings
    |      |
    |      +-- Vibration: On / Off
    |
    +-- About
```

The menu SHOULD use native Connect IQ UI components where appropriate.

Navigation MUST NOT accidentally generate an answer.

When returning from Settings or About, the previous main-screen state SHOULD be preserved.

### 8.5 Lifecycle

When the application becomes inactive or its main view is hidden:

- Active animation timers MUST be stopped or safely suspended.
- Sensor listeners MUST be released or deactivated as appropriate.
- No answer generation MUST occur in the background.

When the main view resumes, it MUST return to a valid, renderable state.

---

## 9. Animation

### REQ-ANIMATION-001 — Shake Animation

The ball SHOULD visually shake using a small horizontal and/or rotational displacement.

The animation MUST remain recognizable as the same ball.

The implementation SHOULD prefer lightweight drawing operations over large image sequences.

### REQ-ANIMATION-002 — Reveal Animation

The answer reveal SHOULD include a short visual transition.

Possible effects:

- Triangle fading in
- Triangle scaling
- Subtle movement
- Short accent highlight

The animation MUST NOT require advanced graphics functionality unavailable on the minimum supported device set.

### REQ-ANIMATION-003 — Duration

The complete animation SHOULD last approximately 1,000–1,500 milliseconds.

The animation MUST NOT block the application event loop.

### REQ-ANIMATION-004 — Rendering

Rendering SHOULD use the Connect IQ graphics APIs.

Animation frames SHOULD be driven by an appropriate timer mechanism.

The implementation MUST avoid unnecessary redraws after animation completion.

### REQ-ANIMATION-005 — Graceful Degradation

If the device cannot render the intended animation smoothly, the implementation MAY use a simplified animation.

The final answer MUST always remain readable.

Animation failure MUST NOT prevent an answer from being displayed.

---

## 10. Visual Design

### 10.1 Brand References

The following documents are authoritative:

- `references/brand/brand-guide.md`
- `references/brand/colors.md`
- `references/brand/typography.md`

Any visual implementation MUST respect these documents.

### 10.2 Color Palette

The application MUST use the Peak As(s) 5 Dark Theme.

| Token | Hex | Purpose |
|---|---|---|
| Background | `#090909` | Main application background |
| Surface | `#151515` | Secondary surfaces |
| Primary Text | `#F5F5F5` | Main text |
| Secondary Text | `#A0A0A0` | Supporting information |
| Peak Pink | `#FF365F` | Primary accent |
| Peak Violet | `#C56CFF` | Secondary accent |

### REQ-DESIGN-001 — Color Distribution

The overall design SHOULD follow the brand's approximate color distribution:

- 90% neutral colors
- 10% accent colors

Pink MUST remain the primary accent.

Violet MUST remain secondary.

The application MUST NOT use neon green or unrelated accent colors.

### REQ-DESIGN-002 — Magic 8 Ball

The main ball MUST:

- Be predominantly black
- Use subtle gray shading
- Display the number 8 in its initial state
- Retain the recognizable Magic 8 Ball silhouette
- Avoid excessive decoration

A small Peak Pink reflection or accent MAY be used.

### REQ-DESIGN-003 — Answer Window

The answer window SHOULD use:

- A dark interior
- A triangular answer region
- High-contrast text
- Subtle Peak Pink or Peak Violet details

The triangle MAY use a restrained violet treatment.

The implementation MUST prioritize readability over decorative effects.

### REQ-DESIGN-004 — Typography

Typography MUST follow the Peak As(s) 5 guidelines:

- Modern sans-serif
- Clean
- Bold where appropriate
- Spacious
- Readable

The implementation SHOULD use native Garmin fonts when practical.

Custom fonts MAY be considered only if device compatibility, memory usage, and readability justify them.

### REQ-DESIGN-005 — Branding

The About screen MUST contain the A♠5 brand symbol.

The brand symbol SHOULD be monochrome, with optional restrained Peak Pink accents.

The brand symbol MUST NOT be replaced by an unrelated mountain or generic sports logo.

The main gameplay screen SHOULD NOT display a large brand logo.

### REQ-DESIGN-006 — Screen Adaptation

All UI elements MUST be positioned relative to the available screen dimensions.

The implementation MUST account for:

- Round screen boundaries
- Rectangular displays
- Different resolutions
- Font metrics
- Localization text length

Important content MUST remain within the usable display area.

---

## 11. About Screen

### 11.1 Content

The About screen MUST contain:

**MAGIC 8 BALL**

Version: `x.y.z`

**A♠5**

**by Peak As(s) 5**

*Ask. Shake. Believe.*

### 11.2 Layout

The About screen SHOULD:

- Use the standard dark background
- Display centered content
- Use strong typography
- Include a small Magic 8 Ball illustration
- Use restrained accent colors
- Avoid unnecessary decorative elements

### 11.3 Version Information

The displayed version MUST correspond to the application's actual release version.

The version MUST NOT be independently hardcoded in multiple locations.

### 11.4 Navigation

The About screen MUST be accessible through the application menu.

The standard BACK action MUST return to the previous screen.

---

## 12. Settings

### REQ-SETTINGS-001 — Minimal Configuration

Version 1.0 MUST provide exactly one user-configurable application preference:

**Vibration: On / Off**

No language, theme, animation, or shake-sensitivity settings are required.

### REQ-SETTINGS-002 — Default Value

Vibration MUST be enabled by default when supported.

### REQ-SETTINGS-003 — Persistence

The vibration preference MUST persist across application restarts.

The implementation SHOULD use the official Connect IQ application settings or storage facilities.

### REQ-SETTINGS-004 — Unsupported Devices

If vibration is unavailable, the application MUST continue operating normally.

The Settings screen MAY disable or hide the vibration option when the capability is unavailable.

---

## 13. Localization

### REQ-LOC-001 — Supported Languages

Version 1.0 MUST support:

- English (`eng`)
- German (`deu`)

English MUST be the default fallback.

### REQ-LOC-002 — Device Language

The application MUST use the Garmin device language automatically through the supported Connect IQ resource localization mechanism.

### REQ-LOC-003 — Resource Organization

Localized resources SHOULD be organized using standard Connect IQ resource directories.

Example:

```text
resources/
    strings.xml

resources-eng/
    strings.xml

resources-deu/
    strings.xml
```

The exact structure MUST follow the selected SDK's resource conventions.

### REQ-LOC-004 — Localization Coverage

The following content MUST be localized:

- Application UI instructions
- Answer text
- Menu labels
- Settings labels
- Any user-visible error messages

The product name and Peak As(s) 5 brand name MUST remain unchanged.

### REQ-LOC-005 — Text Layout

Localized text MUST NOT be clipped.

The implementation SHOULD use:

- Appropriate line wrapping
- Short translations
- Adaptive font sizing where necessary
- Maximum available content area

---

## 14. Technical Architecture

### 14.1 Architectural Principles

The application SHOULD use a small, modular architecture.

The implementation MUST avoid unnecessary frameworks, abstractions, or dependencies.

The following responsibilities SHOULD remain separated:

- Application lifecycle
- Main UI rendering
- Input handling
- Answer selection
- Shake detection
- Animation control
- Settings persistence

### 14.2 Proposed Project Structure

```text
Magic8Ball/
|
+-- manifest.xml
+-- monkey.jungle
|
+-- source/
|   +-- Magic8BallApp.mc
|   +-- Magic8BallView.mc
|   +-- Magic8BallDelegate.mc
|   +-- AnswerProvider.mc
|   +-- ShakeDetector.mc
|   +-- AnimationController.mc
|   +-- SettingsView.mc
|   +-- AboutView.mc
|
+-- resources/
|   +-- drawables/
|   +-- strings.xml
|   +-- settings/
|
+-- resources-deu/
|   +-- strings.xml
|
+-- resources-eng/
|   +-- strings.xml
|
+-- specs/
    +-- 001-magic-8-ball/
        +-- spec.md
```

This structure is a proposed starting point.

The implementation MAY combine components when doing so reduces complexity without compromising testability or maintainability.

### 14.3 Component Responsibilities

**Magic8BallApp**

- Application lifecycle
- Initial view creation
- Application initialization

**Magic8BallView**

- Main screen rendering
- Ball rendering
- Answer rendering
- UI state presentation

**Magic8BallDelegate**

- Physical button handling
- Touch input handling
- Navigation input routing

**AnswerProvider**

- Answer collection
- Random selection
- Answer identifiers and categories

**ShakeDetector**

- Sensor capability detection
- Motion processing
- Shake gesture recognition
- Sensor lifecycle management

**AnimationController**

- Animation state
- Animation timing
- Animation completion events

**SettingsView**

- Vibration preference
- User interaction with settings

**AboutView**

- Application information
- Brand presentation

### 14.4 Dependency Rules

- UI components MUST NOT implement random answer selection.
- Shake detection MUST NOT directly render UI.
- Answer selection MUST NOT depend on device sensors.
- Animation control MUST NOT contain answer data.
- Optional capabilities MUST be isolated from mandatory functionality.
- Components SHOULD communicate through simple interfaces or callbacks where appropriate.

### 14.5 API Verification

The implementation plan MUST verify the availability and behavior of the following Connect IQ facilities against the selected SDK:

- `Toybox.Application`
- `Toybox.WatchUi`
- `Toybox.Graphics`
- `Toybox.Sensor`
- `Toybox.Attention`
- `Toybox.Timer`
- Application settings or storage APIs

Exact methods, API levels, and device restrictions MUST be confirmed before implementation.

---

## 15. Error Handling

### REQ-ERROR-001 — Unsupported Accelerometer

If shake detection is unsupported:

- Shake detection MUST remain disabled.
- Button interaction MUST remain available.
- Touch interaction MUST remain available when supported.
- No error dialog is required.

### REQ-ERROR-002 — Sensor Failure

If sensor initialization or reading fails:

- The application MUST disable shake detection safely.
- Other functionality MUST remain operational.
- Repeated initialization failures MUST NOT cause a retry loop.

### REQ-ERROR-003 — Vibration Failure

If vibration cannot be triggered:

- The application MUST continue normally.
- The selected answer MUST still be displayed.
- The application MUST NOT crash.

### REQ-ERROR-004 — Animation Failure

If animation cannot continue:

- Active animation resources MUST be cleaned up.
- The application MUST enter a valid state.
- The selected answer SHOULD be displayed immediately.

### REQ-ERROR-005 — Invalid Settings

If stored settings are unavailable or invalid:

- Safe default values MUST be used.
- Vibration SHOULD default to enabled when supported.
- The application MUST remain operational.

### REQ-ERROR-006 — Missing Localization

If a localized resource is unavailable:

- The application MUST use the English fallback where supported.
- The application MUST NOT display invalid resource identifiers to the user.

### REQ-ERROR-007 — Rendering Constraints

If text does not fit:

- The implementation MUST attempt appropriate wrapping or font-size adaptation.
- Essential answer text MUST NOT be silently truncated.
- The layout MUST remain within screen boundaries.

---

## 16. Performance Requirements

### REQ-PERF-001 — Startup

The application SHOULD display its initial screen without noticeable unnecessary delay.

### REQ-PERF-002 — Input Response

A valid primary interaction SHOULD begin the animation promptly.

### REQ-PERF-003 — Animation

Animations SHOULD remain visually smooth on supported devices.

The implementation MAY reduce animation complexity for constrained devices.

### REQ-PERF-004 — Battery Consumption

The application MUST avoid continuous animation or unnecessary redraws while idle.

Sensor processing MUST be limited to supported and appropriate lifecycle states.

### REQ-PERF-005 — Memory

The application MUST remain within the memory limits of every device declared supported in the manifest.

Large bitmap assets SHOULD be avoided when equivalent lightweight drawing operations are sufficient.

---

## 17. Testing Strategy

### 17.1 General Approach

Testing MUST cover:

- Pure application logic
- UI state transitions
- Input handling
- Localization
- Optional device capabilities
- Settings persistence
- Rendering on different screen shapes
- Lifecycle behavior

Where practical, device-independent logic SHOULD be testable without requiring physical hardware.

### 17.2 Functional Test Cases

| ID | Test | Expected Result |
|---|---|---|
| TC-001 | Launch application | Initial ball displayed |
| TC-002 | Press primary button | Answer sequence starts |
| TC-003 | Tap ball on touch device | Answer sequence starts |
| TC-004 | Shake supported device | Answer sequence starts |
| TC-005 | Shake unsupported device | No failure |
| TC-006 | Trigger input during animation | Input ignored |
| TC-007 | Complete animation | Answer displayed |
| TC-008 | Trigger another answer | New cycle starts |
| TC-009 | Open application menu | Menu displayed |
| TC-010 | Open About | Correct application information |
| TC-011 | Return from About | Main screen restored |
| TC-012 | Disable vibration | No vibration triggered |
| TC-013 | Restart application | Vibration setting preserved |
| TC-014 | Use German device language | German resources displayed |
| TC-015 | Use unsupported language | English fallback |
| TC-016 | Run without internet | Full functionality |
| TC-017 | Exit during animation | Clean termination |
| TC-018 | Resume main view | Valid state restored |

### 17.3 Answer Selection Tests

**TC-ANSWER-001 — Valid Answer**

Every generated answer MUST belong to the defined answer collection.

**TC-ANSWER-002 — Collection Size**

The answer collection MUST contain exactly 20 unique answer identifiers.

**TC-ANSWER-003 — Categories**

The collection MUST contain:

- 10 positive answers
- 5 neutral answers
- 5 negative answers

**TC-ANSWER-004 — Selection Distribution**

A statistical test SHOULD validate approximately uniform selection across a sufficiently large number of generated answers.

The test MUST use a reasonable statistical tolerance rather than expecting exact equal counts.

**TC-ANSWER-005 — Repetition**

Consecutive identical answers MUST be allowed.

### 17.4 State Machine Tests

**TC-STATE-001**

Initial application state MUST be IDLE.

**TC-STATE-002**

Valid input in IDLE MUST start SHAKING.

**TC-STATE-003**

Valid input in ANSWER MUST start SHAKING.

**TC-STATE-004**

Input during SHAKING MUST NOT start another animation.

**TC-STATE-005**

Input during REVEALING MUST NOT generate another answer.

**TC-STATE-006**

Animation completion MUST result in ANSWER.

**TC-STATE-007**

Every accepted interaction MUST select exactly one answer.

### 17.5 Shake Detection Tests

Shake detection MUST be evaluated using representative motion scenarios:

| Scenario | Expected Behavior |
|---|---|
| Deliberate shaking | Trigger answer |
| Normal walking | Avoid triggering |
| Raising wrist | Avoid triggering |
| Single short movement | Avoid triggering |
| Continuous shaking | Avoid repeated overlapping triggers |
| Shaking during animation | Ignore input |
| Sensor unavailable | Button fallback remains functional |

The implementation plan MUST define measurable acceptance thresholds for shake recognition based on supported devices and available sensor data.

### 17.6 Display Tests

The UI MUST be tested on representative:

- Small round displays
- Large round displays
- Rectangular displays
- Touch-enabled devices
- Button-only devices

Tests MUST verify:

- No clipped answer text
- Correct ball proportions
- Correct alignment
- Readable typography
- Appropriate contrast
- Accessible menu navigation

### 17.7 Localization Tests

All 20 answers MUST be checked in English and German.

Both languages MUST be tested for:

- Correct resource lookup
- Correct line wrapping
- Readability
- Missing strings
- Screen boundary violations

### 17.8 Hardware Verification

The Garmin simulator SHOULD be used for development and initial verification.

Physical hardware testing SHOULD cover:

- Actual vibration behavior
- Shake detection
- Input handling
- Animation performance
- Battery-related behavior

Simulator testing alone MUST NOT be considered proof that accelerometer-based shake detection works on real hardware.

---

## 18. Definition of Done

The feature is complete when:

- [ ] The project builds successfully with the selected Connect IQ SDK.
- [ ] The application launches on supported simulator targets.
- [ ] The initial Magic 8 Ball is rendered correctly.
- [ ] All 20 answers are implemented.
- [ ] Answer selection is uniform.
- [ ] Physical button input works.
- [ ] Touch input works on supported devices.
- [ ] Shake detection works on verified compatible devices, or is safely disabled where unsupported.
- [ ] Animation completes without blocking or overlapping.
- [ ] Answer text remains readable.
- [ ] English localization is complete.
- [ ] German localization is complete.
- [ ] Vibration can be enabled and disabled.
- [ ] Vibration settings persist.
- [ ] About screen displays the correct application information.
- [ ] Peak As(s) 5 brand colors are applied correctly.
- [ ] The A♠5 symbol follows the brand guide.
- [ ] No network permissions are required.
- [ ] No activity recording is performed.
- [ ] Required functional tests pass.
- [ ] State machine tests pass.
- [ ] Representative display tests pass.
- [ ] No known critical crashes remain.
- [ ] The supported-device matrix is documented.
- [ ] The application is ready for a Connect IQ beta release.

---

## 19. Implementation Planning Guidance

Before implementing this specification, the coding agent MUST:

1. Inspect the existing repository and project structure.
2. Identify the installed Connect IQ SDK and available build tools.
3. Determine the minimum required Connect IQ API level.
4. Verify device compatibility for the required APIs.
5. Verify accelerometer availability and shake-detection feasibility.
6. Review the three referenced Peak As(s) 5 brand documents.
7. Identify reusable code and resources, if any.
8. Produce an implementation plan based on the existing codebase.

The implementation plan SHOULD prioritize:

**Phase 1 — Core Application**

- Project setup
- Application lifecycle
- Main screen
- Answer selection
- Button input

**Phase 2 — User Experience**

- Animation
- Touch input
- Answer rendering
- Localization

**Phase 3 — Optional Capabilities**

- Shake detection
- Vibration
- Settings persistence

**Phase 4 — Branding and Release**

- About screen
- Final visual refinements
- Compatibility testing
- Beta preparation

The agent MUST NOT introduce additional product features without an explicit specification change.

---

## 20. Acceptance Summary

Magic 8 Ball version 1.0 is accepted when a user can:

1. Open the application on a compatible Garmin smartwatch.
2. Immediately recognize the Magic 8 Ball.
3. Generate an answer through physical buttons.
4. Generate an answer through touch when supported.
5. Generate an answer by shaking the watch when supported.
6. See a short, smooth animation.
7. Read a randomly selected answer.
8. Repeat the experience without navigating between screens.
9. Disable vibration through settings.
10. View the application version and Peak As(s) 5 branding in About.

The complete experience MUST remain functional without shake detection, vibration support, internet connectivity, or Garmin Connect integration.

---

## 21. Final Product Principle

**Keep it simple. Make it recognizable. Make it fun.**

Magic 8 Ball should feel like a tiny classic toy brought to a Garmin smartwatch.

The user should never need instructions beyond:

**Ask. Shake. Believe.**

---

**End of Specification — SPEC-001 v1.0**
</WritingBlock>

## Hinweise zur Implementierung

Zwei technische Punkte habe ich bewusst nicht als bereits gelöst dargestellt: Die konkrete Connect-IQ-API-Unterstützung für Beschleunigungsdaten muss anhand der Zielgeräte überprüft werden, und die Schüttelerkennung braucht Tests auf echter Hardware. Die Spezifikation definiert dafür klare Fallbacks.

Außerdem sind die vorgeschlagenen Klassen und Verzeichnisse eine Architekturvorgabe, keine Verpflichtung zu unnötigen Abstraktionen. Ein Coding-Agent soll sie an die tatsächlich vorhandene Codebasis anpassen.

**Nächster Schritt:** Speichere den Inhalt als `specs/001-magic-8-ball/spec.md` und lege die drei Brand-Dateien unter `specs/references/brand/` ab (die Referenzpfade in der Spezifikation entsprechend anpassen). Anschließend kannst du Copilot oder Codex mit einem kurzen Auftrag starten: *Review SPEC-001 against the existing repository and produce a concrete implementation plan. Do not modify code yet.*

## User

welche api sollten wir vorrausetzen als minimum

## Assistant

Für unsere **Magic 8 Ball Watch App** würde ich zunächst **Connect IQ API Level 3.2.0** als Mindestversion anpeilen.

Das ist ein sinnvoller Ausgangspunkt, weil wir keine besonders modernen Garmin-Funktionen benötigen:

- Eigene UI mit `WatchUi.View`
- Tasten- und Touchbedienung
- 2D-Grafik und Animationen
- Zufallsgenerierung
- Lokalisierung
- Persistente Einstellungen
- Optionales Vibrationsfeedback

Die Schüttelerkennung würde ich ausdrücklich **nicht zur Voraussetzung für die Mindest-API machen**. Sie bleibt ein optionales Feature mit Tastenbedienung als Fallback.

## Warum 3.2.0?

Nach Prüfung der Garmin-Dokumentation spricht Folgendes dafür:

| Funktion | API-Level |
|---|---|
| Grundlegende Watch-App-Funktionen | 1.0.0 |
| Vibrations-API | 1.0.0 |
| Beschleunigungswerte (`Sensor.Info.accel`) | 1.2.0 |
| High-Frequency-Sensordaten | 2.3.0 |
| `Application.Storage` und `Properties` | 2.4.0 |

<Cite refs={["turn656748search2","turn656748search14"]}/>

**Technisch wäre also sogar API 2.4.0 denkbar.** Allerdings bringt 3.2.0 einen vernünftigen Kompromiss zwischen älteren Garmin-Geräten und einer modernen Entwicklungsbasis. Es entspricht außerdem dem Einstieg in Connect IQ System 4. <Cite refs={["turn656748search4","turn656748search3"]}/>

Wichtig: Selbst API 3.2.0 garantiert nicht, dass jedes Gerät Schüttelerkennung unterstützt. Die Sensorfunktion muss weiterhin geprüft werden.

## Festlegung für SPEC-001

```xml
<iq:application
    minApiLevel="3.2.0"
    ...>
```

Ich würde die Spezifikation um diese Anforderung ergänzen:

> **REQ-PLATFORM-003 — Minimum API Level**
>
> The application SHALL target Garmin Connect IQ API Level 3.2.0 as its minimum supported API level.
>
> Optional device capabilities, including accelerometer-based shake detection and vibration, MUST be detected and handled gracefully.
>
> The application MUST remain fully functional through physical button interaction when optional capabilities are unavailable.

**Meine Empfehlung bleibt 3.2.0 für Version 1.0.** Erst wenn wir eine konkrete Liste älterer Garmin-Uhren unterstützen wollen, würde ich auf 2.4.0 heruntergehen.

## User

gib mir die geupdate spec

## Assistant

Hier ist die aktualisierte **SPEC-001 v1.1**. Die bisherige Spezifikation bleibt vollständig gültig. Die Mindestversion **Garmin Connect IQ API 3.2.0** wird jetzt verbindlich festgelegt und in den Kompatibilitätsanforderungen, Tests und der Definition of Done berücksichtigt.

<WritingBlock id="58321" variant="document"># SPEC-001 — Magic 8 Ball for Garmin Connect IQ

**Status:** Ready for Implementation Planning  
**Version:** 1.1  
**Application:** Magic 8 Ball  
**Brand:** Peak As(s) 5  
**Platform:** Garmin Connect IQ  
**Minimum API Level:** 3.2.0  
**Application Type:** Watch App  
**Programming Language:** Monkey C

---

## 1. Overview

### 1.1 Purpose

Magic 8 Ball is a lightweight, entertaining Garmin smartwatch application inspired by the classic Magic 8 Ball fortune-telling toy.

The user thinks of a yes/no question, shakes the watch or presses a button, and receives a randomly selected answer.

The application combines the recognizable Magic 8 Ball experience with the minimal visual identity of Peak As(s) 5.

### 1.2 Product Vision

**Ask. Shake. Believe.**

The application should feel like a small interactive toy rather than a traditional smartwatch utility.

The experience must be:

- Simple and intuitive
- Fast and responsive
- Visually recognizable
- Entertaining
- Accessible through physical buttons
- Compatible with touch-enabled devices
- Functional without internet connectivity

The application must not require accounts, external services, or activity recording.

### 1.3 Design Philosophy

The application follows the Peak As(s) 5 principles:

- Minimal but not sterile
- Confident but not arrogant
- Humorous without becoming childish
- Strong visual hierarchy
- Limited use of accent colors
- High readability

The Magic 8 Ball remains the primary visual element.

Branding must complement the experience without dominating it.

---

## 2. Scope

### 2.1 In Scope — Version 1.0

- Standalone Connect IQ Watch App
- Classic Magic 8 Ball visual representation
- 20 traditional Magic 8 Ball answers
- Random answer selection
- Physical button interaction
- Touch interaction on supported devices
- Optional accelerometer-based shake detection
- Shake animation
- Answer reveal animation
- Optional vibration feedback
- Automatic language selection
- English and German localization
- Minimal application settings
- About screen
- Peak As(s) 5 branding
- Support for compatible round and rectangular displays
- Garmin Connect IQ API 3.2.0 or higher

### 2.2 Out of Scope

The following features are explicitly excluded from version 1.0:

- Internet connectivity
- Garmin Connect activity recording
- FIT file generation
- User accounts
- Answer history
- Cloud synchronization
- Question input
- Voice recognition
- Custom answer management
- User-selectable themes
- Manual language selection
- Paid functionality
- Advertisements
- Analytics or tracking
- Background execution
- Companion smartphone application

### 2.3 Future Possibilities

Potential future enhancements include:

- Sarcastic answer mode
- Custom answer packs
- Additional languages
- Alternative animation styles
- Optional sound effects, where supported

These features must not influence the complexity of the initial implementation.

---

## 3. Target Platform and Compatibility

### REQ-PLATFORM-001 — Application Type

The application MUST be implemented as a Garmin Connect IQ Watch App.

It MUST use Monkey C and the official Garmin Connect IQ SDK.

### REQ-PLATFORM-002 — Device Support

The application MUST support compatible Garmin smartwatches providing Connect IQ API Level 3.2.0 or higher and the required Watch App functionality.

The implementation MUST consider:

- Round displays
- Rectangular displays
- Different screen resolutions
- Different color capabilities
- Touch-enabled devices
- Button-only devices

No specific Garmin device model is mandated by this specification.

The implementation plan MUST establish a supported-device matrix based on the installed Connect IQ SDK, required API level, available memory, and input capabilities.

### REQ-PLATFORM-003 — Minimum API Level

The application MUST target **Garmin Connect IQ API Level 3.2.0** as its minimum supported API level.

The application manifest MUST declare:

```xml
minApiLevel="3.2.0"
```

The implementation MUST:

- Use APIs compatible with the declared minimum level for mandatory functionality.
- Verify API availability against the installed Connect IQ SDK.
- Avoid introducing dependencies that silently increase the minimum required API level.
- Handle optional device capabilities independently of the minimum API level.

The following capabilities are OPTIONAL:

- Accelerometer-based shake detection
- Touch input
- Vibration feedback

The absence of optional capabilities MUST NOT prevent the application from functioning.

Physical button interaction MUST remain available on every supported device.

### REQ-PLATFORM-004 — Offline Operation

All application functionality MUST work offline.

The application MUST NOT require network permissions.

### REQ-PLATFORM-005 — Resource Efficiency

The application MUST:

- Avoid unnecessary background processing
- Stop animations when no longer required
- Release or deactivate sensor subscriptions when unused
- Minimize memory allocations during rendering
- Avoid continuous screen updates while idle
- Respect device limitations

### REQ-PLATFORM-006 — Compatibility Verification

The implementation MUST be verified against representative devices supporting API 3.2.0 or higher.

At minimum, the verification matrix MUST include available SDK targets representing:

- A round button-operated watch
- A round touch-enabled watch
- A device with a different display resolution
- A device without usable shake-detection capabilities

Only devices actually supported by the installed SDK may be selected.

The application MUST NOT advertise compatibility with devices that fail mandatory functionality or resource requirements.

---

## 4. User Experience

### 4.1 Main Interaction

The primary user flow is:

1. The user launches Magic 8 Ball.
2. The application displays the classic 8-ball.
3. The user thinks of a yes/no question.
4. The user shakes the watch or activates the primary input.
5. A short animation starts.
6. A randomly selected answer appears.
7. Optional vibration feedback is triggered.
8. The user can repeat the interaction.

The entire interaction MUST take place within a single main screen.

### 4.2 Main Screen

The initial screen MUST display:

- A large black Magic 8 Ball
- A centered white circular area
- A clearly visible black number 8

A subtle instruction MAY be displayed, such as:

**"Shake or press START"**

The instruction MUST NOT interfere with the ball illustration.

The ball MUST remain the dominant visual element.

### 4.3 Answer Screen

After the animation, the ball MUST display its answer.

The answer presentation SHOULD resemble the traditional Magic 8 Ball answer window:

- Dark circular viewing area
- Centered triangular answer region
- High-contrast answer text

The answer text MUST:

- Remain readable on small displays
- Support multiple lines
- Be centered
- Avoid clipping
- Use an appropriate font size
- Remain visible until the next interaction

Long localized answers MAY use shorter semantically equivalent translations.

### 4.4 Repeated Interaction

After an answer is displayed, another valid interaction MUST trigger a new answer cycle.

The user MUST NOT need to navigate back to the initial screen.

---

## 5. User Stories

### US-001 — Launch Magic 8 Ball

**As a user,**  
I want to open the Magic 8 Ball application,  
so that I can immediately start using it.

#### Acceptance Criteria

- Given the application starts successfully, the main screen is displayed.
- The Magic 8 Ball is immediately recognizable.
- No introductory wizard is required.
- No login or network connection is required.
- The application is ready for interaction.

### US-002 — Generate an Answer

**As a user,**  
I want to press a physical button to generate an answer,  
so that I can use the application on any supported device.

#### Acceptance Criteria

- The primary action is available through a supported physical button.
- A valid input starts the answer sequence.
- One answer is selected from the defined answer collection.
- The answer is displayed after the reveal animation.
- Repeated valid interactions generate new answer cycles.

### US-003 — Shake the Watch

**As a user,**  
I want to shake my watch to generate an answer,  
so that the interaction resembles a real Magic 8 Ball.

#### Acceptance Criteria

- Shake detection is enabled only when the required sensor functionality is supported.
- A deliberate shaking gesture triggers the answer sequence.
- Ordinary wrist movement SHOULD NOT trigger an answer.
- Shake detection is disabled during the reveal animation.
- Unsupported devices remain fully usable through physical buttons.
- Missing sensor functionality MUST NOT cause application failure.

### US-004 — Touch Interaction

**As a user,**  
I want to tap the Magic 8 Ball,  
so that I can generate answers on a touch-enabled device.

#### Acceptance Criteria

- Touch interaction is supported when available.
- Tapping the ball triggers the same behavior as the primary button.
- Touch interaction MUST NOT be required for application operation.
- Input events occurring during animation MUST NOT initiate overlapping answer sequences.

### US-005 — Animated Answer Reveal

**As a user,**  
I want to see a short animation before the answer appears,  
so that the interaction feels entertaining.

#### Acceptance Criteria

- A valid interaction starts a shake animation.
- The animation transitions into the answer reveal.
- The complete animation SHOULD take approximately 1–1.5 seconds.
- The animation MUST remain responsive and non-blocking.
- The final answer remains visible.
- The animation MUST NOT cause unnecessary battery consumption.

### US-006 — Vibration Feedback

**As a user,**  
I want optional vibration feedback,  
so that the answer reveal feels more tactile.

#### Acceptance Criteria

- Vibration is enabled by default.
- The user can disable vibration in settings.
- The setting persists across application launches.
- Vibration is triggered only when supported.
- Unsupported vibration functionality does not interrupt gameplay.
- Vibration MUST be short and unobtrusive.

### US-007 — Automatic Localization

**As a user,**  
I want the application to use my Garmin device language,  
so that I do not need to configure localization manually.

#### Acceptance Criteria

- English and German are supported.
- The application uses the device's language through Connect IQ localization resources.
- English is the fallback language.
- All visible application strings are localized.
- Answers are localized.
- No manual language setting is provided.
- The application remains functional if a localization resource is unavailable.

### US-008 — Application Settings

**As a user,**  
I want to enable or disable vibration,  
so that I can control the application's feedback.

#### Acceptance Criteria

- Settings are accessible through the application menu.
- A vibration on/off option is provided.
- The current setting is displayed.
- Changes are persisted.
- Settings do not require restarting the application.
- No additional configuration options are required for version 1.0.

### US-009 — About Screen

**As a user,**  
I want to view basic information about the application,  
so that I can identify its version and creator.

#### Acceptance Criteria

The About screen MUST display:

- Application name: Magic 8 Ball
- Application version
- Brand: Peak As(s) 5
- Brand symbol: A♠5
- Tagline: Ask. Shake. Believe.

Additional requirements:

- The About screen is accessible through the application menu.
- The version MUST come from a single authoritative application version source.
- The screen MUST follow the Peak As(s) 5 design system.
- The user can return to the previous screen using standard navigation.
- The screen MUST NOT contain unnecessary information.

---

## 6. Answer System

### REQ-ANSWER-001 — Answer Collection

The application MUST contain the traditional 20 Magic 8 Ball answers.

#### Positive Answers — 10

1. It is certain
2. It is decidedly so
3. Without a doubt
4. Yes definitely
5. You may rely on it
6. As I see it, yes
7. Most likely
8. Outlook good
9. Yes
10. Signs point to yes

#### Neutral Answers — 5

11. Reply hazy, try again
12. Ask again later
13. Better not tell you now
14. Cannot predict now
15. Concentrate and ask again

#### Negative Answers — 5

16. Don't count on it
17. My reply is no
18. My sources say no
19. Outlook not so good
20. Very doubtful

### REQ-ANSWER-002 — Random Selection

Every answer MUST have an equal selection probability.

The selection algorithm MUST choose uniformly from the 20 available answers.

The resulting category probabilities are:

- Positive: 50%
- Neutral: 25%
- Negative: 25%

The implementation MUST NOT use separate equally weighted category selection.

Repeated answers are allowed.

The application MUST NOT guarantee that consecutive answers are different.

### REQ-ANSWER-003 — Answer Localization

Each answer MUST have a stable internal identifier.

Example:

`ANSWER_001`

Localized text MUST be resolved through resource definitions or an equivalent maintainable localization mechanism.

Answer selection MUST be independent of the current language.

### REQ-ANSWER-004 — Answer Categories

Answers SHOULD retain their internal category:

- Positive
- Neutral
- Negative

Categories are metadata only.

Version 1.0 MUST NOT use traffic-light colors to indicate answer categories.

The answer presentation MUST remain consistent with the Magic 8 Ball visual identity.

### REQ-ANSWER-005 — Entertainment Purpose

The application is intended for entertainment only.

Answers MUST NOT be presented as factual predictions or professional advice.

A short entertainment disclaimer MAY be included in the store description.

---

## 7. Input Handling

### REQ-INPUT-001 — Unified Input

All supported primary interactions MUST invoke the same answer-generation workflow.

Supported input methods:

- Physical button
- Touch
- Shake gesture

Input-specific implementations MUST NOT duplicate answer-generation logic.

### REQ-INPUT-002 — Physical Buttons

The application MUST provide a primary action through the device's supported confirmation/select input.

START or SELECT SHOULD be used where available.

BACK and MENU inputs MUST retain their appropriate navigation behavior.

### REQ-INPUT-003 — Touch

Touch input MUST be enabled only on supported devices.

The main ball region SHOULD act as the primary touch target.

### REQ-INPUT-004 — Shake Detection

Shake detection is OPTIONAL.

It MUST be implemented as an isolated capability.

The application MUST determine whether the required accelerometer data is available through the supported Connect IQ APIs.

The implementation SHOULD use:

- Acceleration magnitude or changes in acceleration
- Multiple significant motion impulses
- A short detection window
- A configurable internal threshold
- A cooldown mechanism

Thresholds are internal implementation parameters, not user settings.

### REQ-INPUT-005 — Shake Detection Calibration

Shake thresholds MUST be evaluated on representative supported hardware.

The implementation MUST attempt to distinguish deliberate shaking from:

- Walking
- Normal arm movement
- Raising the wrist
- Button interaction

A perfect classification guarantee is not required.

### REQ-INPUT-006 — Input Locking

While the application is animating:

- New answer requests MUST be ignored.
- Multiple animations MUST NOT overlap.
- Multiple answer selections MUST NOT occur.
- Shake detection MUST NOT trigger another cycle.

Input handling MUST return to its normal state after animation completion.

---

## 8. UI State Machine

### 8.1 States

The main application MUST use the following logical states:

| State | Description |
|---|---|
| IDLE | Initial ball displaying the number 8 |
| SHAKING | Shake animation is active |
| REVEALING | Answer reveal animation is active |
| ANSWER | Selected answer is displayed |

Settings and About are separate navigation views.

### 8.2 State Transitions

```text
Application Start
       |
       v
     IDLE
       |
       | Valid Primary Input
       v
    SHAKING
       |
       | Shake Animation Completed
       v
   REVEALING
       |
       | Reveal Animation Completed
       v
     ANSWER
       |
       | Valid Primary Input
       v
    SHAKING
```

### 8.3 Transition Rules

- Application startup MUST enter IDLE.
- A valid primary input in IDLE MUST enter SHAKING.
- A valid primary input in ANSWER MUST enter SHAKING.
- SHAKING MUST transition to REVEALING.
- REVEALING MUST transition to ANSWER.
- Primary input during SHAKING or REVEALING MUST be ignored.
- The answer MUST be selected exactly once per accepted interaction.
- The current answer MUST remain visible until another accepted interaction or application exit.

### 8.4 Navigation Behavior

The application menu MUST be accessible through supported device navigation.

The menu MUST contain:

```text
Magic 8 Ball
    |
    +-- Settings
    |      |
    |      +-- Vibration: On / Off
    |
    +-- About
```

The menu SHOULD use native Connect IQ UI components where appropriate.

Navigation MUST NOT accidentally generate an answer.

When returning from Settings or About, the previous main-screen state SHOULD be preserved.

### 8.5 Lifecycle

When the application becomes inactive or its main view is hidden:

- Active animation timers MUST be stopped or safely suspended.
- Sensor listeners MUST be released or deactivated as appropriate.
- No answer generation MUST occur in the background.

When the main view resumes, it MUST return to a valid, renderable state.

---

## 9. Animation

### REQ-ANIMATION-001 — Shake Animation

The ball SHOULD visually shake using a small horizontal and/or rotational displacement.

The animation MUST remain recognizable as the same ball.

The implementation SHOULD prefer lightweight drawing operations over large image sequences.

### REQ-ANIMATION-002 — Reveal Animation

The answer reveal SHOULD include a short visual transition.

Possible effects:

- Triangle fading in
- Triangle scaling
- Subtle movement
- Short accent highlight

The animation MUST NOT require advanced graphics functionality unavailable on the minimum supported device set.

### REQ-ANIMATION-003 — Duration

The complete animation SHOULD last approximately 1,000–1,500 milliseconds.

The animation MUST NOT block the application event loop.

### REQ-ANIMATION-004 — Rendering

Rendering SHOULD use the Connect IQ graphics APIs.

Animation frames SHOULD be driven by an appropriate timer mechanism.

The implementation MUST avoid unnecessary redraws after animation completion.

### REQ-ANIMATION-005 — Graceful Degradation

If the device cannot render the intended animation smoothly, the implementation MAY use a simplified animation.

The final answer MUST always remain readable.

Animation failure MUST NOT prevent an answer from being displayed.

---

## 10. Visual Design

### 10.1 Brand References

The following documents are authoritative:

- `references/brand/brand-guide.md`
- `references/brand/colors.md`
- `references/brand/typography.md`

Any visual implementation MUST respect these documents.

### 10.2 Color Palette

The application MUST use the Peak As(s) 5 Dark Theme.

| Token | Hex | Purpose |
|---|---|---|
| Background | `#090909` | Main application background |
| Surface | `#151515` | Secondary surfaces |
| Primary Text | `#F5F5F5` | Main text |
| Secondary Text | `#A0A0A0` | Supporting information |
| Peak Pink | `#FF365F` | Primary accent |
| Peak Violet | `#C56CFF` | Secondary accent |

### REQ-DESIGN-001 — Color Distribution

The overall design SHOULD follow the brand's approximate color distribution:

- 90% neutral colors
- 10% accent colors

Pink MUST remain the primary accent.

Violet MUST remain secondary.

The application MUST NOT use neon green or unrelated accent colors.

### REQ-DESIGN-002 — Magic 8 Ball

The main ball MUST:

- Be predominantly black
- Use subtle gray shading
- Display the number 8 in its initial state
- Retain the recognizable Magic 8 Ball silhouette
- Avoid excessive decoration

A small Peak Pink reflection or accent MAY be used.

### REQ-DESIGN-003 — Answer Window

The answer window SHOULD use:

- A dark interior
- A triangular answer region
- High-contrast text
- Subtle Peak Pink or Peak Violet details

The triangle MAY use a restrained violet treatment.

The implementation MUST prioritize readability over decorative effects.

### REQ-DESIGN-004 — Typography

Typography MUST follow the Peak As(s) 5 guidelines:

- Modern sans-serif
- Clean
- Bold where appropriate
- Spacious
- Readable

The implementation SHOULD use native Garmin fonts when practical.

Custom fonts MAY be considered only if device compatibility, memory usage, and readability justify them.

### REQ-DESIGN-005 — Branding

The About screen MUST contain the A♠5 brand symbol.

The brand symbol SHOULD be monochrome, with optional restrained Peak Pink accents.

The brand symbol MUST NOT be replaced by an unrelated mountain or generic sports logo.

The main gameplay screen SHOULD NOT display a large brand logo.

### REQ-DESIGN-006 — Screen Adaptation

All UI elements MUST be positioned relative to the available screen dimensions.

The implementation MUST account for:

- Round screen boundaries
- Rectangular displays
- Different resolutions
- Font metrics
- Localization text length

Important content MUST remain within the usable display area.

---

## 11. About Screen

### 11.1 Content

The About screen MUST contain:

**MAGIC 8 BALL**

Version: `x.y.z`

**A♠5**

**by Peak As(s) 5**

*Ask. Shake. Believe.*

### 11.2 Layout

The About screen SHOULD:

- Use the standard dark background
- Display centered content
- Use strong typography
- Include a small Magic 8 Ball illustration
- Use restrained accent colors
- Avoid unnecessary decorative elements

### 11.3 Version Information

The displayed version MUST correspond to the application's actual release version.

The version MUST NOT be independently hardcoded in multiple locations.

### 11.4 Navigation

The About screen MUST be accessible through the application menu.

The standard BACK action MUST return to the previous screen.

---

## 12. Settings

### REQ-SETTINGS-001 — Minimal Configuration

Version 1.0 MUST provide exactly one user-configurable application preference:

**Vibration: On / Off**

No language, theme, animation, or shake-sensitivity settings are required.

### REQ-SETTINGS-002 — Default Value

Vibration MUST be enabled by default when supported.

### REQ-SETTINGS-003 — Persistence

The vibration preference MUST persist across application restarts.

The implementation SHOULD use the official Connect IQ application settings or storage facilities.

### REQ-SETTINGS-004 — Unsupported Devices

If vibration is unavailable, the application MUST continue operating normally.

The Settings screen MAY disable or hide the vibration option when the capability is unavailable.

---

## 13. Localization

### REQ-LOC-001 — Supported Languages

Version 1.0 MUST support:

- English (`eng`)
- German (`deu`)

English MUST be the default fallback.

### REQ-LOC-002 — Device Language

The application MUST use the Garmin device language automatically through the supported Connect IQ resource localization mechanism.

### REQ-LOC-003 — Resource Organization

Localized resources SHOULD be organized using standard Connect IQ resource directories.

Example:

```text
resources/
    strings.xml

resources-eng/
    strings.xml

resources-deu/
    strings.xml
```

The exact structure MUST follow the selected SDK's resource conventions.

### REQ-LOC-004 — Localization Coverage

The following content MUST be localized:

- Application UI instructions
- Answer text
- Menu labels
- Settings labels
- Any user-visible error messages

The product name and Peak As(s) 5 brand name MUST remain unchanged.

### REQ-LOC-005 — Text Layout

Localized text MUST NOT be clipped.

The implementation SHOULD use:

- Appropriate line wrapping
- Short translations
- Adaptive font sizing where necessary
- Maximum available content area

---

## 14. Technical Architecture

### 14.1 Architectural Principles

The application SHOULD use a small, modular architecture.

The implementation MUST avoid unnecessary frameworks, abstractions, or dependencies.

The following responsibilities SHOULD remain separated:

- Application lifecycle
- Main UI rendering
- Input handling
- Answer selection
- Shake detection
- Animation control
- Settings persistence

### 14.2 Proposed Project Structure

```text
Magic8Ball/
|
+-- manifest.xml
+-- monkey.jungle
|
+-- source/
|   +-- Magic8BallApp.mc
|   +-- Magic8BallView.mc
|   +-- Magic8BallDelegate.mc
|   +-- AnswerProvider.mc
|   +-- ShakeDetector.mc
|   +-- AnimationController.mc
|   +-- SettingsView.mc
|   +-- AboutView.mc
|
+-- resources/
|   +-- drawables/
|   +-- strings.xml
|   +-- settings/
|
+-- resources-deu/
|   +-- strings.xml
|
+-- resources-eng/
|   +-- strings.xml
|
+-- specs/
    +-- 001-magic-8-ball/
        +-- spec.md
```

This structure is a proposed starting point.

The implementation MAY combine components when doing so reduces complexity without compromising testability or maintainability.

### 14.3 Component Responsibilities

**Magic8BallApp**

- Application lifecycle
- Initial view creation
- Application initialization

**Magic8BallView**

- Main screen rendering
- Ball rendering
- Answer rendering
- UI state presentation

**Magic8BallDelegate**

- Physical button handling
- Touch input handling
- Navigation input routing

**AnswerProvider**

- Answer collection
- Random selection
- Answer identifiers and categories

**ShakeDetector**

- Sensor capability detection
- Motion processing
- Shake gesture recognition
- Sensor lifecycle management

**AnimationController**

- Animation state
- Animation timing
- Animation completion events

**SettingsView**

- Vibration preference
- User interaction with settings

**AboutView**

- Application information
- Brand presentation

### 14.4 Dependency Rules

- UI components MUST NOT implement random answer selection.
- Shake detection MUST NOT directly render UI.
- Answer selection MUST NOT depend on device sensors.
- Animation control MUST NOT contain answer data.
- Optional capabilities MUST be isolated from mandatory functionality.
- Components SHOULD communicate through simple interfaces or callbacks where appropriate.

### 14.5 API Verification

The implementation plan MUST verify the availability and behavior of the following Connect IQ facilities against **API Level 3.2.0**:

- `Toybox.Application`
- `Toybox.WatchUi`
- `Toybox.Graphics`
- `Toybox.Sensor`
- `Toybox.Attention`
- `Toybox.Timer`
- Application settings or storage APIs

Exact methods, API levels, and device restrictions MUST be confirmed before implementation.

---

## 15. Error Handling

### REQ-ERROR-001 — Unsupported Accelerometer

If shake detection is unsupported:

- Shake detection MUST remain disabled.
- Button interaction MUST remain available.
- Touch interaction MUST remain available when supported.
- No error dialog is required.

### REQ-ERROR-002 — Sensor Failure

If sensor initialization or reading fails:

- The application MUST disable shake detection safely.
- Other functionality MUST remain operational.
- Repeated initialization failures MUST NOT cause a retry loop.

### REQ-ERROR-003 — Vibration Failure

If vibration cannot be triggered:

- The application MUST continue normally.
- The selected answer MUST still be displayed.
- The application MUST NOT crash.

### REQ-ERROR-004 — Animation Failure

If animation cannot continue:

- Active animation resources MUST be cleaned up.
- The application MUST enter a valid state.
- The selected answer SHOULD be displayed immediately.

### REQ-ERROR-005 — Invalid Settings

If stored settings are unavailable or invalid:

- Safe default values MUST be used.
- Vibration SHOULD default to enabled when supported.
- The application MUST remain operational.

### REQ-ERROR-006 — Missing Localization

If a localized resource is unavailable:

- The application MUST use the English fallback where supported.
- The application MUST NOT display invalid resource identifiers to the user.

### REQ-ERROR-007 — Rendering Constraints

If text does not fit:

- The implementation MUST attempt appropriate wrapping or font-size adaptation.
- Essential answer text MUST NOT be silently truncated.
- The layout MUST remain within screen boundaries.

---

## 16. Performance Requirements

### REQ-PERF-001 — Startup

The application SHOULD display its initial screen without noticeable unnecessary delay.

### REQ-PERF-002 — Input Response

A valid primary interaction SHOULD begin the animation promptly.

### REQ-PERF-003 — Animation

Animations SHOULD remain visually smooth on supported devices.

The implementation MAY reduce animation complexity for constrained devices.

### REQ-PERF-004 — Battery Consumption

The application MUST avoid continuous animation or unnecessary redraws while idle.

Sensor processing MUST be limited to supported and appropriate lifecycle states.

### REQ-PERF-005 — Memory

The application MUST remain within the memory limits of every device declared supported in the manifest.

Large bitmap assets SHOULD be avoided when equivalent lightweight drawing operations are sufficient.

---

## 17. Testing Strategy

### 17.1 General Approach

Testing MUST cover:

- Pure application logic
- UI state transitions
- Input handling
- Localization
- Optional device capabilities
- Settings persistence
- Rendering on different screen shapes
- Lifecycle behavior
- Minimum API compatibility

Where practical, device-independent logic SHOULD be testable without requiring physical hardware.

### 17.2 Functional Test Cases

| ID | Test | Expected Result |
|---|---|---|
| TC-001 | Launch application | Initial ball displayed |
| TC-002 | Press primary button | Answer sequence starts |
| TC-003 | Tap ball on touch device | Answer sequence starts |
| TC-004 | Shake supported device | Answer sequence starts |
| TC-005 | Shake unsupported device | No failure |
| TC-006 | Trigger input during animation | Input ignored |
| TC-007 | Complete animation | Answer displayed |
| TC-008 | Trigger another answer | New cycle starts |
| TC-009 | Open application menu | Menu displayed |
| TC-010 | Open About | Correct application information |
| TC-011 | Return from About | Main screen restored |
| TC-012 | Disable vibration | No vibration triggered |
| TC-013 | Restart application | Vibration setting preserved |
| TC-014 | Use German device language | German resources displayed |
| TC-015 | Use unsupported language | English fallback |
| TC-016 | Run without internet | Full functionality |
| TC-017 | Exit during animation | Clean termination |
| TC-018 | Resume main view | Valid state restored |

### 17.3 Answer Selection Tests

**TC-ANSWER-001 — Valid Answer**

Every generated answer MUST belong to the defined answer collection.

**TC-ANSWER-002 — Collection Size**

The answer collection MUST contain exactly 20 unique answer identifiers.

**TC-ANSWER-003 — Categories**

The collection MUST contain:

- 10 positive answers
- 5 neutral answers
- 5 negative answers

**TC-ANSWER-004 — Selection Distribution**

A statistical test SHOULD validate approximately uniform selection across a sufficiently large number of generated answers.

The test MUST use a reasonable statistical tolerance rather than expecting exact equal counts.

**TC-ANSWER-005 — Repetition**

Consecutive identical answers MUST be allowed.

### 17.4 State Machine Tests

**TC-STATE-001**

Initial application state MUST be IDLE.

**TC-STATE-002**

Valid input in IDLE MUST start SHAKING.

**TC-STATE-003**

Valid input in ANSWER MUST start SHAKING.

**TC-STATE-004**

Input during SHAKING MUST NOT start another animation.

**TC-STATE-005**

Input during REVEALING MUST NOT generate another answer.

**TC-STATE-006**

Animation completion MUST result in ANSWER.

**TC-STATE-007**

Every accepted interaction MUST select exactly one answer.

### 17.5 Shake Detection Tests

Shake detection MUST be evaluated using representative motion scenarios:

| Scenario | Expected Behavior |
|---|---|
| Deliberate shaking | Trigger answer |
| Normal walking | Avoid triggering |
| Raising wrist | Avoid triggering |
| Single short movement | Avoid triggering |
| Continuous shaking | Avoid repeated overlapping triggers |
| Shaking during animation | Ignore input |
| Sensor unavailable | Button fallback remains functional |

The implementation plan MUST define measurable acceptance thresholds for shake recognition based on supported devices and available sensor data.

### 17.6 Display Tests

The UI MUST be tested on representative:

- Small round displays
- Large round displays
- Rectangular displays
- Touch-enabled devices
- Button-only devices

Tests MUST verify:

- No clipped answer text
- Correct ball proportions
- Correct alignment
- Readable typography
- Appropriate contrast
- Accessible menu navigation

### 17.7 Localization Tests

All 20 answers MUST be checked in English and German.

Both languages MUST be tested for:

- Correct resource lookup
- Correct line wrapping
- Readability
- Missing strings
- Screen boundary violations

### 17.8 Hardware Verification

The Garmin simulator SHOULD be used for development and initial verification.

Physical hardware testing SHOULD cover:

- Actual vibration behavior
- Shake detection
- Input handling
- Animation performance
- Battery-related behavior

Simulator testing alone MUST NOT be considered proof that accelerometer-based shake detection works on real hardware.

### 17.9 Minimum API Compatibility Tests

**TC-API-001 — Manifest**

The application manifest MUST declare minimum API Level 3.2.0.

**TC-API-002 — Build Compatibility**

The application MUST compile using the selected SDK without requiring mandatory APIs introduced after 3.2.0.

**TC-API-003 — Baseline Device**

The application MUST execute successfully on at least one compatible simulator target representing the minimum supported API level, when such a target is available.

**TC-API-004 — Optional Capabilities**

Devices without usable accelerometer data, touch input, or vibration MUST continue to support the mandatory application workflow.

**TC-API-005 — Supported Device Matrix**

Every device included in the final release manifest MUST meet the mandatory functional and resource requirements.

---

## 18. Definition of Done

The feature is complete when:

- [ ] The project builds successfully with the selected Connect IQ SDK.
- [ ] The manifest declares minimum API Level 3.2.0.
- [ ] Mandatory functionality uses APIs compatible with API 3.2.0.
- [ ] The application launches on supported simulator targets.
- [ ] The initial Magic 8 Ball is rendered correctly.
- [ ] All 20 answers are implemented.
- [ ] Answer selection is uniform.
- [ ] Physical button input works.
- [ ] Touch input works on supported devices.
- [ ] Shake detection works on verified compatible devices, or is safely disabled where unsupported.
- [ ] Animation completes without blocking or overlapping.
- [ ] Answer text remains readable.
- [ ] English localization is complete.
- [ ] German localization is complete.
- [ ] Vibration can be enabled and disabled.
- [ ] Vibration settings persist.
- [ ] About screen displays the correct application information.
- [ ] Peak As(s) 5 brand colors are applied correctly.
- [ ] The A♠5 symbol follows the brand guide.
- [ ] No network permissions are required.
- [ ] No activity recording is performed.
- [ ] Required functional tests pass.
- [ ] State machine tests pass.
- [ ] Representative display tests pass.
- [ ] Minimum API compatibility tests pass.
- [ ] No known critical crashes remain.
- [ ] The supported-device matrix is documented.
- [ ] The application is ready for a Connect IQ beta release.

---

## 19. Implementation Planning Guidance

Before implementing this specification, the coding agent MUST:

1. Inspect the existing repository and project structure.
2. Identify the installed Connect IQ SDK and available build tools.
3. Verify API Level 3.2.0 compatibility.
4. Identify the devices eligible for inclusion in the application manifest.
5. Verify device compatibility for the required APIs.
6. Verify accelerometer availability and shake-detection feasibility.
7. Review the three referenced Peak As(s) 5 brand documents.
8. Identify reusable code and resources, if any.
9. Produce an implementation plan based on the existing codebase.

The implementation plan SHOULD prioritize:

**Phase 1 — Core Application**

- Project setup
- Application lifecycle
- Main screen
- Answer selection
- Button input

**Phase 2 — User Experience**

- Animation
- Touch input
- Answer rendering
- Localization

**Phase 3 — Optional Capabilities**

- Shake detection
- Vibration
- Settings persistence

**Phase 4 — Branding and Release**

- About screen
- Final visual refinements
- Compatibility testing
- Beta preparation

The agent MUST NOT introduce additional product features without an explicit specification change.

---

## 20. Acceptance Summary

Magic 8 Ball version 1.0 is accepted when a user can:

1. Open the application on a compatible Garmin smartwatch running Connect IQ API 3.2.0 or higher.
2. Immediately recognize the Magic 8 Ball.
3. Generate an answer through physical buttons.
4. Generate an answer through touch when supported.
5. Generate an answer by shaking the watch when supported.
6. See a short, smooth animation.
7. Read a randomly selected answer.
8. Repeat the experience without navigating between screens.
9. Disable vibration through settings.
10. View the application version and Peak As(s) 5 branding in About.

The complete experience MUST remain functional without shake detection, vibration support, internet connectivity, or Garmin Connect integration.

---

## 21. Final Product Principle

**Keep it simple. Make it recognizable. Make it fun.**

Magic 8 Ball should feel like a tiny classic toy brought to a Garmin smartwatch.

The user should never need instructions beyond:

**Ask. Shake. Believe.**

---

## 22. Specification Change Log

| Version | Change |
|---|---|
| 1.0 | Initial specification |
| 1.1 | Established Garmin Connect IQ API 3.2.0 as the minimum supported API level; updated platform requirements, compatibility verification, tests, and Definition of Done |

---

**End of Specification — SPEC-001 v1.1**
</WritingBlock>

**Hinweis:** API 3.2.0 ist damit die verbindliche Projektentscheidung. Die konkrete Gerätekompatibilität und Sensorverfügbarkeit müssen beim Implementation Planning weiterhin anhand des Garmin SDK geprüft werden.

## User

create a short readme for the repo

## Assistant

<WritingBlock id="62481" variant="document"># 🎱 Magic 8 Ball

**Ask. Shake. Believe.**

A classic Magic 8 Ball experience for Garmin smartwatches, built with **Connect IQ** and **Monkey C**.

Think of a question, shake your watch, and let the Magic 8 Ball decide your fate.

## Features

- 🎱 Classic Magic 8 Ball with 20 possible answers
- ⌚ Shake-to-answer on supported Garmin devices
- 👆 Touch and button controls
- ✨ Animated answer reveal
- 📳 Optional vibration feedback
- 🌍 English and German localization
- 🎨 Minimalist Peak As(s) 5 design
- 📴 Fully offline — no accounts or connectivity required

## Tech Stack

- **Platform:** Garmin Connect IQ
- **Language:** Monkey C
- **Project Type:** Watch App
- **Minimum API:** Connect IQ 3.2.0

## Development

This project follows **Spec-Driven Development (SDD)**.

The functional requirements, architecture, and acceptance criteria are defined in:

[`specs/001-magic-8-ball/spec.md`](specs/001-magic-8-ball/spec.md)

## Brand

Magic 8 Ball is a **Peak As(s) 5** project.

*Never underestimate the hand you're dealt.*

The visual identity follows the Peak As(s) 5 brand guidelines, featuring a minimalist dark theme with subtle Peak Pink and Peak Violet accents.

## Disclaimer

Magic 8 Ball is intended for entertainment purposes only. Don't take its predictions too seriously. 😉

---

**Made with ♠ by Peak As(s) 5**
</WritingBlock>

## User

not so much technical things in the readme

## Assistant

<WritingBlock id="62481" variant="document"># 🎱 Magic 8 Ball

**Ask. Shake. Believe.**

Got a question? Can't make up your mind? Let the Magic 8 Ball decide!

The classic fortune-telling toy is now on your Garmin smartwatch. Just think of a yes-or-no question, shake your wrist, and discover what fate has in store for you.

## ✨ Features

- 🎱 20 classic Magic 8 Ball answers
- ⌚ Shake your wrist or press a button
- ✨ Fun animations and instant predictions
- 🌍 Available in English and German
- 📴 No internet needed — fate works offline!

## ♠ Powered by Peak As(s) 5

A little fun for your wrist, brought to you by **Peak As(s) 5**.

*Never underestimate the hand you're dealt.*

## Disclaimer

For entertainment only. The universe takes no responsibility for questionable life decisions. 😉

---

**Made with ♠ by Peak As(s) 5**
</WritingBlock>
