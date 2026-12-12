---
title: "Escape Room planen"
project: "Escape Room"
project_id: "g-p-6b0c8c98121481919fa90d60ffa4a321"
conversation_id: "6b0c71e0-00d8-83ed-868c-4fabb3679da1"
created_at: "2026-11-29T18:41:37.107Z"
updated_at: "2026-12-04T18:18:51.528Z"
source: "https://chatgpt.com/g/g-p-6b0c8c98121481919fa90d60ffa4a321/c/6b0c71e0-00d8-83ed-868c-4fabb3679da1"
---

# Escape Room planen

## User

Für die Kollegen in einem Beratungsraum einen escape room machen, wie

## Assistant

Du könntest aus einem normalen Beratungsraum mit relativ wenig Aufwand einen richtig unterhaltsamen Escape Room für die Kollegen machen. Gerade unter Softwareentwicklern bietet sich eine Mischung aus Logikrätseln, technischen Spielereien, versteckten Hinweisen und Bürohumor an.

Ich würde ihn so konzipieren, dass der Raum anschließend wieder ganz normal genutzt werden kann.

## 1. Die Story – „Mission: System Failure“

**Ein kritisches System ist ausgefallen.** Ein Kollege hat kurz vor seinem Urlaub einen fatalen Fehler eingebaut. Das Passwort zur Wiederherstellung wurde in mehreren Rätseln verschlüsselt und im Beratungsraum versteckt.

Das Team hat 45 Minuten Zeit, um den Systemausfall zu verhindern. Danach wird automatisch das Management informiert. 😉

- 4–6 Spieler pro Runde
- 30–45 Minuten Spielzeit
- 6–8 miteinander verbundene Rätsel
- Geschätztes Budget: 50–100 €
- Schwierigkeitsgrad: mittel

## 2. Aufbau des Beratungsraums

<AsyncImageGroup query={["office conference room DIY escape room puzzle setup","escape room desk locked wooden boxes combination locks","escape room hidden ultraviolet secret message office","escape room digital countdown timer television"]} layout="bento" aspectRatio="5:4"/>

Du nutzt die vorhandene Einrichtung als Teil des Spiels:

- Fernseher oder Beamer als Countdown und Systemkonsole
- Whiteboard mit scheinbar normalen Besprechungsnotizen
- Konferenztisch mit verdächtigen Unterlagen
- Verschlossene Boxen mit Zahlenschlössern
- QR-Codes unter Stühlen
- Versteckte Nachrichten mit UV-Tinte
- Umschläge mit vertraulichen Informationen
- Einen Laptop als interaktives Terminal

Die Tür bleibt aus Sicherheitsgründen natürlich unverschlossen.

## 3. Möglicher Rätselablauf

<card gap={2}>
  <list connector="solid" marker="number">
    <list-item>
      **Die mysteriöse E-Mail**

      Eine ausgedruckte E-Mail enthält versteckte Hinweise auf einen Zahlencode.
    </list-item>
    <list-item>
      **Das Zahlenschloss**

      Der Code öffnet eine Box mit einer UV-Taschenlampe.
    </list-item>
    <list-item>
      **Die unsichtbare Nachricht**

      Auf dem Whiteboard wird eine versteckte Nachricht sichtbar.
    </list-item>
    <list-item>
      **Der manipulierte Quellcode**

      Ein ausgedruckter Quellcode enthält Fehler, deren Zeilennummern einen weiteren Code ergeben.
    </list-item>
    <list-item>
      **Die geheimen QR-Codes**

      Im Raum verteilte QR-Codes ergeben zusammengesetzt ein Lösungswort.
    </list-item>
    <list-item>
      **Der mysteriöse USB-Stick**

      Ein vorbereiteter Stick enthält eine verschlüsselte Nachricht für das Spielterminal.
    </list-item>
    <list-item>
      **Die Systemwiederherstellung**

      Alle gesammelten Informationen ergeben den finalen Freischaltcode.
    </list-item>
  </list>
</card>

Ich würde allerdings auch parallele Rätsel einbauen, damit nicht fünf Kollegen herumstehen, während einer ein Rätsel löst.

## 4. Eine eigene Escape-Room-Software

Das wäre für dich als Softwareentwickler sicherlich der interessanteste Teil. Wir könnten eine kleine wiederverwendbare Webanwendung bauen.

<box border radius="xl" padding={3} background="#101713" theme="dark" gap={3}>
  <row align="center">
    <icon name="terminal" color="#50d890" size="lg"/>
    <text color="#50d890" weight="medium">SYSTEM RECOVERY TERMINAL</text>
    <spacer/>
    <badge color="danger">CRITICAL</badge>
  </row>
  <divider color="#304438"/>
  <caption>TIME UNTIL SYSTEM FAILURE</caption>
  <title size="2xl" color="#ff6464" textAlign="center" tabularNums={true}>34:27</title>
  <box background="#1b2921" radius="sm" padding={2}>
    <text color="#50d890" size="sm">RECOVERY PROGRESS — 3 / 7</text>
    <box height={2} background="#34453a" radius="full">
      <box width="43%" height={2} background="#50d890" radius="full"/>
    </box>
  </box>
  {@body const [code,setCode]=DIL.useState("")}
  {@body const [result,setResult]=DIL.useState("")}
  <caption>ENTER SECURITY ACCESS CODE</caption>
  <input value={code} onChange={setCode} placeholder="Access code..." />
  <button block onClick={()=>setResult(code.trim()==="404"?"ACCESS GRANTED — Demo checkpoint unlocked":"ACCESS DENIED — Invalid security code")}>Authenticate</button>
  {#if result}
    <text color={code.trim()==="404"?"#50d890":"#ff6464"} size="sm">{result}</text>
  {/if}
  <caption>SECURE CONNECTION ESTABLISHED</caption>
</box>
<caption>Interaktiver Mini-Prototyp – zum Testen den Code 404 eingeben.</caption>

Die Software könnte folgende Funktionen übernehmen:

- Countdown mit dramatischer Musik
- Validierung von Lösungscodes
- Freischaltung weiterer Rätsel
- Hinweise auf Anfrage
- Zeitstrafen bei falschen Antworten
- Video- und Audionachrichten
- Spielleiter-Ansicht auf dem Smartphone
- Highscore-Liste für verschiedene Teams
- Konfigurierbare Spielszenarien über JSON

Technologisch würde ich dafür Blazor WebAssembly für die einfache Variante oder ASP.NET Core mit SignalR für eine vernetzte Variante mit Spielleiter-Steuerung einsetzen.

## 5. Hardware-Extras

<row align="center">
  <AsyncImage query="small wooden escape room treasure chest combination padlock" aspectRatio="1:1" maxWidth="100px"/>
  <box gap=1>
    **Verschließbare Rätselboxen**

    <caption>10–25 € pro Stück</caption>
    Klassische mechanische Rätsel.
  </box>
</row>
<divider/>
<row align="center">
  <AsyncImage query="UV invisible ink pen ultraviolet flashlight" aspectRatio="1:1" maxWidth="100px"/>
  <box gap=1>
    **UV-Stifte und Taschenlampe**

    <caption>5–15 €</caption>
    Unsichtbare Nachrichten im Raum.
  </box>
</row>
<divider/>
<row align="center">
  <AsyncImage query="ESP32 RFID RC522 card reader module kit" aspectRatio="1:1" maxWidth="100px"/>
  <box gap=1>
    **RFID-Lesegerät mit ESP32**

    <caption>10–20 €</caption>
    Versteckte Zugangskarten zur Authentifizierung.
  </box>
</row>
<divider/>
<row align="center">
  <AsyncImage query="Arduino red emergency push button mushroom switch" aspectRatio="1:1" maxWidth="100px"/>
  <box gap=1>
    **Großer roter Notfallknopf**

    <caption>5–15 €</caption>
    Zum Auslösen des finalen Spielmoments.
  </box>
</row>

Die Preise sind grobe Schätzungen, keine geprüften Angebote.

## 6. Alternative Geschichten

| Szenario | Geschichte |
|---|---|
| The Last Developer | Der letzte Entwickler mit Produktionszugriff ist verschwunden. |
| The Friday Deployment | Freitag, 16:55 Uhr. Das Deployment ist eskaliert. |
| Operation Coffee | Die Kaffeemaschine wurde sabotiert. |
| The Rogue AI | Eine KI hat die Kontrolle über das Büro übernommen. |
| Escape the Meeting | Das Meeting endet erst, wenn alle Rätsel gelöst sind. |
| Error 404 – Christmas Not Found | Weihnachten wurde aus dem System gelöscht. |

**Escape the Meeting** wäre mein Favorit für einen Beratungsraum. Man könnte sogar mit einer scheinbar normalen Meeting-Einladung starten und erst nach Betreten des Raumes enthüllen, dass es sich um einen Escape Room handelt.

Ich würde das Ganze als **wiederverwendbares mobiles Escape-Room-Kit** entwickeln: eine Kiste mit Hardware, eine konfigurierbare Software und austauschbare Rätsel. Damit könntest du immer wieder neue Szenarien für Teamevents, Weihnachtsfeiern oder Firmenveranstaltungen erstellen, ohne jedes Mal von vorne anzufangen.

## User

Wir machen fünf Sachen die gefunden werden müssen hinter denen ein Rätsel ist, die Lösung ist Teil des Codes, es müssen 5 Codes eingegeben werden, sie werden untereinander angezeigt, ein 6ter Hinweis erklärt in welcher Reihenfolge die Codes eingegeben werden müssen. Sind alle 5 richtig eingegeben wird noch ein finales Passwort verlangt, was wieder mit einer Rätselfrage gestellt wird. 3 mögliche Versuche, wenn es richtig eingegeben wird wird ein Video abgespielt zur Lösung. Wird das Rätsel nicht gelöst wird ein verlierer Video angezeigt....

## Assistant

Das ist ein gutes Spielprinzip, weil die Kollegen parallel suchen und rätseln können, aber am Ende gemeinsam die Lösung erarbeiten müssen. Die Software bildet dabei die zentrale Spielkonsole, während die eigentlichen Rätsel im Beratungsraum stattfinden.

Ich würde das Ganze unter dem Namen **„Escape the Meeting“** aufbauen.

## 1. Spielablauf

<card gap={3}>
  <list connector="solid" marker="number">
    <list-item>**Mission starten**

      Ein Intro-Video erklärt die Geschichte. Anschließend startet der Countdown.
    </list-item>
    <list-item>**Fünf Gegenstände finden**

      Hinter jedem Gegenstand verbirgt sich ein eigenständiges Rätsel. Jede Lösung ergibt einen Teilcode.
    </list-item>
    <list-item>**Den sechsten Hinweis finden**

      Dieser verrät verschlüsselt, in welcher Reihenfolge die fünf Teilcodes eingegeben werden müssen.
    </list-item>
    <list-item>**Sicherheitscodes eingeben**

      Alle fünf Codes müssen korrekt und in der richtigen Reihenfolge eingegeben werden.
    </list-item>
    <list-item>**Finales Rätsel lösen**

      Die Spielkonsole präsentiert eine letzte Rätselfrage. Das Team hat genau drei Versuche, das finale Passwort einzugeben.
    </list-item>
    <list-item>**Spielende**

      Je nach Ergebnis wird ein Gewinner- oder Verlierervideo abgespielt.
    </list-item>
  </list>
</card>

## 2. Die Spielkonsole

So könnte die Oberfläche auf dem großen Bildschirm im Beratungsraum aussehen.

{@body const [codes,setCodes]=DIL.useState(["","","","",""])}
{@body const [phase,setPhase]=DIL.useState("codes")}
{@body const [attempts,setAttempts]=DIL.useState(3)}
{@body const [password,setPassword]=DIL.useState("")}
{@body const [error,setError]=DIL.useState("")}
<box theme="dark" background="#10151b" radius="xl" padding={4} gap={4}>
  <row align="center">
    <icon name="shield-alert" color="#ef5350" size="xl"/>
    <box flex={1} gap=0>
      <title size="lg" color="#e2e8f0">ESCAPE THE MEETING</title>
      <caption>CLASSIFIED · SECURITY TERMINAL</caption>
    </box>
  </row>
  <divider color="#334155"/>
  <caption textAlign="center">REMAINING TIME · DEMO</caption>
  <title size="2xl" color="#ef5350" textAlign="center" tabularNums={true}>42:37</title>
  {#if phase==="codes"}
    <text color="#94a3b8" textAlign="center" size="sm">SECURITY LEVEL 01 — LOCKED</text>
    {#each codes as c,i}
      <row align="center" key={i} gap={3}>
        <text color="#94a3b8" weight="medium">0{i+1}</text>
        <box flex={1}>
          <input value={c} placeholder="Enter access code" onChange={v=>{setCodes(old=>old.map((x,j)=>i===j?v:x));setError("")}}/>
        </box>
        <icon name="lock" color="#64748b"/>
      </row>
    {/each}
    <button block disabled={codes.some(c=>!c.trim())} onClick={()=>{if(codes.map(c=>c.trim()).join(",")==="42,17,89,23,56"){setPhase("final");setError("")}else{setError("ACCESS DENIED — Invalid codes or sequence.")}}}>VERIFY SECURITY CODES</button>
  {:else if phase==="final"}
    <text color="#4ade80" textAlign="center">SECURITY LEVEL 01 — UNLOCKED</text>
    <divider color="#334155"/>
    <title size="lg" textAlign="center">FINAL CHALLENGE</title>
    <text textAlign="center">Was gehört dir, wird aber von anderen häufiger benutzt als von dir selbst?</text>
    <row justify="center">
      {#each [0,1,2] as n}
        <icon name="shield" size="xl" color={n<attempts?"#4ade80":"#ef5350"}/>
      {/each}
    </row>
    <caption textAlign="center">{attempts} verbleibende Versuche</caption>
    <input value={password} onChange={setPassword} placeholder="Final password"/>
    <button block disabled={!password.trim()} onClick={()=>{if(["name","mein name","der name"].includes(password.trim().toLowerCase())){setPhase("won");setError("")}else{setAttempts(a=>a-1);setPassword("");setError(attempts===1?"":"ACCESS DENIED — Incorrect password.");if(attempts===1)setPhase("lost")}}}>UNLOCK SYSTEM</button>
  {:else}
    <box align="center" padding={4} gap={3}>
      <icon name={phase==="won"?"trophy":"circle-x"} color={phase==="won"?"#4ade80":"#ef5350"} size="3xl"/>
      <title size="2xl" color={phase==="won"?"#4ade80":"#ef5350"}>{phase==="won"?"MISSION COMPLETED":"MISSION FAILED"}</title>
      <box background="#202832" radius="md" width="100%" aspectRatio="16:9" align="center" justify="center">
        <icon name="film" size="3xl"/>
        <caption>{phase==="won"?"Gewinnervideo":"Verlierervideo"}</caption>
      </box>
    </box>
  {/if}
  {#if error}
    <text color="#ef5350" size="sm" textAlign="center">{error}</text>
  {/if}
  <divider color="#334155"/>
  <caption textAlign="center">AUTHORIZED PERSONNEL ONLY</caption>
  <button color="secondary" variant="ghost" size="sm" onClick={()=>{setCodes(["","","","",""]);setPhase("codes");setAttempts(3);setPassword("");setError("")}}>Demo zurücksetzen</button>
</box>
<caption>Bedienbarer Prototyp. Testcodes: 42, 17, 89, 23, 56. Finales Passwort: Name. Countdown und Videos sind hier noch Platzhalter.</caption>

## 3. Die fünf versteckten Gegenstände

Ich würde bewusst unterschiedliche Rätseltypen verwenden, damit verschiedene Fähigkeiten im Team gefragt sind.

| Gegenstand | Rätseltyp | Symbol |
|---|---|---|
| Präpariertes Foto | Visuelles Rätsel | ♠ |
| Geheimer Brief | Verschlüsselter Text | ♥ |
| Alte Diskette | Logikrätsel | ♦ |
| Präpariertes Buch | Buchstaben- oder Zahlenrätsel | ♣ |
| Mysteriöse Zugangskarte | Kombinationsrätsel | ★ |
| Sechster Hinweis | Reihenfolgerätsel | – |

Jeder Gegenstand trägt ein eindeutiges Symbol, aber keine Nummer. Dadurch können die Kollegen nicht direkt erkennen, an welcher Position der jeweilige Code eingegeben werden muss.

## 4. Der sechste Hinweis

Dieser könnte beispielsweise in Form eines Gedichts versteckt sein:

> Das Herz schlägt zuerst,
> der Stern weist den Weg,
> das Kreuz steht in der Mitte,
> das Pik folgt dem Kreuz,
> der Diamant beendet die Reise.

Daraus ergibt sich die Reihenfolge:

<box border radius="lg" padding={3}>
  <grid columns={5} gap={1}>
    {#each ["♥","★","♣","♠","♦"] as s,i}
      <grid-item>
        <box align="center" gap={1}>
          <caption>{i+1}</caption>
          <title size="2xl" color={s==="♥"||s==="♦"?"#e5484d":undefined}>{s}</title>
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

Natürlich können wir das Reihenfolgerätsel später deutlich anspruchsvoller gestalten.

## 5. Spielregeln

Meine vorgeschlagenen Festlegungen wären:

| Regel | Festlegung |
|---|---|
| Spielzeit | 45 Minuten |
| Teamgröße | 4–8 Personen |
| Teilcodes | Alphanumerisch |
| Versuche für Teilcodes | Unbegrenzt |
| Prüfung der Teilcodes | Nur gemeinsam |
| Anzeige einzelner richtiger Codes | Nein |
| Versuche für finales Passwort | 3 |
| Groß-/Kleinschreibung | Irrelevant |
| Countdown beim finalen Rätsel | Läuft weiter |
| Zeit abgelaufen | Verlierervideo |
| Drei falsche finale Passwörter | Verlierervideo |
| Richtiges finales Passwort | Gewinnervideo |

Insbesondere würde ich nicht anzeigen, welcher einzelne Code falsch ist. Sonst könnten die Spieler das Reihenfolgerätsel durch Ausprobieren umgehen.

## 6. Die Videos

**Intro-Video:** Ein mysteriöser Auftraggeber erklärt die Mission und die Konsequenzen eines Scheiterns.

**Gewinnervideo:** Dramatische Systemfreigabe, Gratulation und anschließend eine humorvolle Auflösung, beispielsweise durch einen Kollegen oder den Chef.

**Verlierervideo:** Dramatischer Systemausfall mit einer humorvollen Konsequenz:

> Mission fehlgeschlagen.
>
> Zur Aufarbeitung des Vorfalls wurde ein weiteres Meeting angesetzt.
>
> Dauer: 180 Minuten.
>
> Teilnahme verpflichtend.

## 7. Technische Umsetzung

Ich würde die Anwendung bewusst generisch und wiederverwendbar entwickeln.

```text
EscapeTheMeeting/
├── App/
└── Scenarios/
    └── Mission01/
        ├── scenario.json
        ├── background.jpg
        ├── intro.mp4
        ├── success.mp4
        └── failure.mp4
```

Über die Konfiguration werden sämtliche spielabhängigen Inhalte festgelegt:

- Titel und Beschreibung
- Spielzeit
- Anzahl und Reihenfolge der Codes
- Gültige Lösungen
- Finale Rätselfrage
- Akzeptierte Passwörter
- Anzahl der Versuche
- Hintergrundbild
- Videos
- Soundeffekte

Als Technologie würde ich **Blazor WebAssembly** verwenden. Für die Grundversion benötigen wir weder Backend noch Datenbank. Das Spiel kann nach dem Laden vollständig lokal im Browser laufen. Die Lösungen wären dabei allerdings im Client einsehbar, weshalb die Spieler keinen Zugriff auf die Entwicklerwerkzeuge haben sollten.

Ich würde zunächst auf zusätzliche Hardware, Smartphones, Spielleiter-Fernsteuerung und andere Extras verzichten.

**Damit haben wir eine überschaubare Grundversion, bei der wir für jedes neue Escape-Room-Szenario lediglich die Rätsel, Konfiguration und Videos austauschen müssen.**
