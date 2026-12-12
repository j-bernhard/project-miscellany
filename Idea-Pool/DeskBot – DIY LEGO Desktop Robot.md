
## Idee

Ein kleiner, frecher Schreibtisch-Roboter aus **LEGO Technic und Raspberry Pi**, der seine Umgebung wahrnimmt, auf Menschen reagiert, spricht und seinen Kopf bewegt.

**Ziel:** Ein modulares Hobby- und Demo-Projekt mit C#/.NET, Sensorik, Kamera, Sprachsteuerung und späterer KI-Integration.

## Funktionen

- **Animierte Augen:** OLED-Display mit verschiedenen Gesichtsausdrücken
    
- **Kamera:** Bilder aufnehmen, Personen erkennen und verfolgen
    
- **Beweglicher Kopf:** Links/rechts drehen und auf Personen reagieren
    
- **Mikrofon:** Sprache aufnehmen und Sprachbefehle erkennen
    
- **Lautsprecher:** Sprachausgabe (Text-to-Speech), Sounds und Kommentare
    
- **Push-to-Talk:** Taster zum Aktivieren der Sprachaufnahme
    
- **Hardware-Mute:** Physischer Schalter zum Deaktivieren des Mikrofons
    
- **RGB-LED:** Mehrfarbige Statusanzeige
    
- **Sensorik:** Abstand, Temperatur, Luftfeuchtigkeit und Luftdruck
    
- **Web-Dashboard:** Steuerung und Statusanzeige im Browser
    
- **KI-Integration:** Später LLM-Anbindung für Gespräche und Bildanalyse
    

### Persönlichkeit

DeskBot soll humorvoll, frech und interaktiv sein.

Beispiele:

- Erkennt eine Person: „Na, wieder am Code kaputtmachen?“
    
- Fehlgeschlagener Build: „Das sah jetzt aber nicht nach Absicht aus.“
    
- Hohe Temperatur: „Hier wird's langsam warm. Liegt's an deinem Code?“
    
- Längere Inaktivität: Blinzeln, neugierig umschauen oder gelangweilt reagieren.
    

## Hardware

|Komponente|Zweck|
|---|---|
|Raspberry Pi 4 (4 GB)|Hauptrechner|
|Raspberry Pi Camera Module 3|Kamera|
|OLED SH1106 (1,3", 128×64)|Animierte Augen|
|USB-Mikrofon|Spracheingabe|
|MAX98357A + 3-W-Lautsprecher|Sprachausgabe|
|MG90S-Servo|Kopfbewegung|
|PCA9685|Servosteuerung|
|VL53L0X|Abstandserkennung|
|BME280|Raumklima|
|WS2812B + Pegelwandler|RGB-Statusanzeige|
|Push-to-Talk-Taster|Sprachaufnahme|
|USB-Hardware-Mute-Schalter|Mikrofon physisch deaktivieren|
|LEGO Technic|Gehäuse und Mechanik|

**Geschätztes Gesamtbudget:** 220–360 €, Ziel ca. 280 €.

## Mechanischer Aufbau

**Größe:** ca. 15 × 12 × 10 cm (H × B × T)

### Kopf

- OLED-Display als Gesicht
    
- Kamera oberhalb des Displays
    
- Abstandssensor
    
- Beweglich über Servo (ca. ±35°)
    

### Körper

- Raspberry Pi und Elektronik
    
- Mikrofon und Lautsprecher
    
- RGB-LED und Push-to-Talk-Taster
    
- Hardware-Mute-Schalter
    
- BME280 außen für unverfälschte Messwerte
    

Stationärer LEGO-Technic-Sockel, kein Fahrantrieb in V1.

## Software

**Technologie:** C# / .NET, Raspberry Pi OS, ASP.NET Core

### Architektur

```
DeskBot
├── DeskBot.Host
│   ├── BackgroundService
│   └── REST API / Web Dashboard
│
├── DeskBot.Core
│   ├── RobotStateMachine
│   ├── BehaviorEngine
│   ├── RobotPersonality
│   └── Hardware Interfaces
│
└── DeskBot.Hardware
    ├── Camera
    ├── Microphone
    ├── Speaker / TTS
    ├── OLED
    ├── Servo
    ├── RGB LED
    └── Sensors
```

Hardwarezugriffe über Interfaces abstrahieren, damit sich das Verhalten zunächst unter Windows simulieren und testen lässt.

### Zustände

|Zustand|LED|
|---|---|
|Idle / Bereit|Grün|
|Listening / Zuhören|Blau|
|Processing / Nachdenken|Gelb|
|Speaking / Sprechen|Violett|
|Muted / Stumm|Rot|

### Geplante Technologien

- `System.Device.Gpio` / `Iot.Device.Bindings` – GPIO und Sensoren
    
- `rpicam` – Kamera
    
- ALSA – Audioaufnahme und -wiedergabe
    
- Piper TTS – lokale Sprachausgabe
    
- ASP.NET Core – REST API und Dashboard
    
- Optional: Whisper/STT und LLM-API für Sprachdialoge
    

## Umsetzung

1. **Basis:** Raspberry Pi einrichten, .NET installieren, GPIO/I²C testen.
    
2. **Sensorik:** BME280 und VL53L0X integrieren.
    
3. **Gesicht:** OLED-Augen und Animationen entwickeln.
    
4. **Bewegung:** Servo und Kopfsteuerung implementieren.
    
5. **Audio:** Mikrofon, Lautsprecher, Push-to-Talk und Hardware-Mute.
    
6. **Kamera:** Bilderfassung und einfache Personenerkennung.
    
7. **Persönlichkeit:** Zustandsmaschine, Reaktionen und freche Sprüche.
    
8. **Gehäuse:** LEGO-Technic-Konstruktion und Integration.
    
9. **KI:** Optional Sprachdialoge und intelligente Reaktionen.
    

## Technische Grundsätze

- Modularer Aufbau, Hardware jederzeit austauschbar
    
- Möglichst viel in C#/.NET
    
- Hardware-Simulation für Entwicklung ohne Raspberry Pi
    
- Kamera und Mikrofon datenschutzbewusst betreiben
    
- Physischer Mikrofon-Mute mit tatsächlicher Stromunterbrechung
    
- Separate geeignete Servostromversorgung, gemeinsame Masse
    
- Kopfbewegung begrenzen, Kamerakabel entlasten
    
- Keine unnötige Komplexität oder Microservices
    

## Langfristige Ideen

- Wake-Word: „Hey DeskBot“
    
- Gespräche über ein LLM
    
- Personen erkennen und mit dem Kopf verfolgen
    
- Emotionen durch Augenanimationen und Bewegungen
    
- Integration in Entwicklungswerkzeuge
    
- Auf Build- und Testergebnisse reagieren
    
- GitHub-/CI-Status kommentieren
    
- Kleine Erinnerungen und Desktop-Benachrichtigungen
    

---

**Projektziel:** Ein kleiner LEGO-Roboter mit Charakter – als Spielerei, Lernplattform für Embedded .NET und Demo für KI-gestützte, agentische Softwareentwicklung.

**Status:** Ideen- und Planungsphase. Komponenten und mechanische Passform vor Bestellung final prüfen.