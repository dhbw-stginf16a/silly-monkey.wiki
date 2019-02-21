![Übersicht](https://i.imgur.com/5BoGbBq.png)

![](https://i.imgur.com/jzCp2Jc.png)

## Links
- [GitHub](https://github.com/dhbw-stginf16a/silly-monkey)
- [Trello](https://trello.com/b/gDZT3SJZ/silly-monkey)
- [Architecture](https://drive.google.com/file/d/14E8XfsJCxL_H2q9d67LK45QuIroT_9Wq/view)
- [Präsentation](https://docs.google.com/presentation/d/18pKDd_xOewfcfzpu6d_qlAY4fJcm-qVALMJ6qtmqU5E/edit#slide=id.g4f0eae3971_3_0)
- [Shared Folder](https://drive.google.com/drive/folders/1AcW_KMIp5DnUv-xTIs5UWMveQBaPM0Cl?usp=sharing)


## Team
| Team     | Tasks                | Members  |
| -------- | ---------------------| -------- |
| Design   | Project Management <br> Requirements <br> Use Cases <br> Architecture <br> Design Pattern <br> Modeling <br> Version Management | Paul <br>Victor |
|  Entwicklung | Selection Tool <br> selection Reusable components, frameworks and service <br> Realization (implementation) <br> Tests (UnitTests) <br> Integration (IntegrationTests) <br> Demonstration (early Prototype) <br> Demonstration (final Prototype) | Cathleen <br> Daniel |
| Springer | | David <br> Alex |


## Vision
PDA - Personal Digital Agent

- conversational bot (natural language interface)
- use cases featuring PA tasks (e.g. meeting management, reminder, etc.)
- welcome dialog (personalized?) + daily travel update

## (Monitoring) Services
- Watch/Create/Notify Outlook Calendar changes
- Mensa SWs essen
- Wetterabfrage 
- Newsabfrage => https://newsapi.org/
- Stockmarketabfrage
- TODO/Reminder Storage
- Pollenabfrage (geheime Idee, nur für uns ;) ... also nich ins Architekturdiagramm?? => NEIN ... zu spät)
  - https://opendata.dwd.de/climate_environment/health/alerts/s31fg.json
  - Doku: https://opendata.dwd.de/climate_environment/health/alerts/Beschreibung_pollen_s31fg.pdf
- Verkehrsabfrage
  - https://verkehrsinfo.de/ || https://developer.deutschebahn.com/store/
- Feinstaub (geheime Idee, nur für uns ... also nich ins Architekturdiagramm?? => NEIN ... zu spät)
  - https://github.com/momorientes/istheutefeinstaubalarm
- Personal Preferences

## Possible Monitoring Services (from Slide)
- Personal Preferences
- Calendar
- Weather
- sensors@Home
- Traffic Situation (Sbahn, road…)
- Stock Exchange
- Email
- GoogleMaps
- Current location

## Use Cases ("realizing the three different use cases" with "four different monitoring entities")
- Setup Dialogue:
    - Set preferences (allergies (food, pollen), vehicles/ transportation used etc.)
- (Vorgegeben) Welcome Dialogue: 
    - Example: On Startup: Good Morning/Day/Evening, you shouldnt drive today, there is an accident on..., your calender says youre free today, maybe youd like to visit ... 
    - Used Monitoring Entities:
        - Wetter
        - Verkehr
        - Location
        - Calender
        - Personal Preferences
         
- Essensempfehlung:
    - Example: Q: Where should I eat today? A: XY Would be a nice place to eat.
    - Used Monitoring Entities:
        - Wetter
        - Verkehrslage
        - Google Maps (Nähestes Restaurant)
        - Preisabfrage(Wenn möglich?)
        - Personal Preferences
        - Last Answers
        
- Reiseempfehlung: 
    - Example: Q: When is a good time to visist X?  A: Tomorrow at 9
    - Example: Q: Is now a good time to visit X? A: Yes, No
    - Example: Q: How do I get to? A: Use XXX 
    - Used Monitoring Entities:
        - Wetter
        - Verkehr
        - Bahn
        - News
        - Personal Preferences
        
- Personal Trainer: Remind to excercise on good days
    - Example: Q: Is now a good time to exercise? A: Yes, No
    - Used Monitoring Entities:
        - Weather
        - Feinstaub
        - Pollen
        - Personal Preference (Morning, Noon, Evening)

## Requirements

#### Functional

* Sämtliche steuerung soll über Spracheingabe funktionieren
* Der Nutzer soll mit einem Welcome Dialogue begrüßt werden bei welchem:
* Sämtliche funktionen aufgelistet werden
* Eine persönliche Empfehlung zu Reise, Essen oder Verkehr gemacht wird
* Der Nutzer soll die Möglichkeit haben persönliche Preferenzen einzuspeichern
* Der Nutzer soll die Möglichkeit haben sich eine Empfehlung für ein Restaurant geben zu lassen
* Der Nutzer soll die Möglichkeit haben sich eine Empfehlung für den Reiseweg zu einem ziel geben zu lassen
* Der Nutzer soll die Möglichkeit haben sich eine Empfehlung für gute Trainingszeiten geben zu lassen
	

#### Non-Functional
* Sicherheit: Die Preferences des Benutzers sollen nur lokal gespeichert werden
* Usability: Die App muss selbsterklärend sein
* Cost: Es wird nur Open-Source Software von Drittanbietern verwendet
* Platform: Die App sollte in Browsern, auch mobil verwendbar sein


## Release Plan
### Sprint 1
#### User Stories
Title: Set preferences
As a: First-time User
I want to: Set my preferences
So that: My allergies, travel methods, eating habits are stored

Title: Welcome
As a: User
I want to: Be greeted by the new system
So that: I feel welcome and ready to engage and use the system

#### Backlog
1 Set up repo
2 Include/Connect voice to trigger service(s)
3 Set up config file and connect. Able to read and write to.
4 Create welcome output. Simple "welcome" output.
5 Add menu to select use case. 
6 Create setup dialog. Check if config is empty.
7 Define needed preferences
8 Ask for preferences. Process answers and enter in config.


## Protokolle
### 1. Meeting
- Hackmd erstellen
- Erste Schritte festhalten

### 2. Meeting 14.02.
- To Do
    - Monitoring Services sammeln und daraus sinnvolle Usecases definieren (Paul, Victor)
    - Technik Team checkt, welche Services es wirklich gibt 
    - Victor: Präsentation erstellen und mit Paul am Mittwoch remote füllen
    - Entwickler: https://blog.neospeech.com/top-5-open-source-speech-recognition-toolkits/

### 3. Meeting, 18.02
- Vorerst keine Datenbank, sondern simples Config File
- Sprache: Python
- Natural language recognized: Englisch
- To Dos:
    - Services konkret festlegen
    - Speech to Text/Information Service festlegen (bis Di)
        - Wie wird aus Sprache Trigger, um richtige Information umzusetzen?
    -  Präsentatation und Archtektur fertig (bis Do)
    -  Bahn Service prüfen, DB keine live Info, vvs fehlende API Info
    -  Umsetzung Use Cases MicroServices?
    -  Tasks für Sprint 1 formulieren
    -  Optional: anne einkaufen 
    - Wie Deployment?
      - Microservices als Container
      - Microservices als Google Functions o.Ä.
      - Ein Programm, mit verschiedenen "libraries"

### 4. Meeting, 21.02
- Festlegungen
    - Deployment: Microservices 
- Offene ToDos vom 18.02:
    - Speech to Text/Information Service festlegen
    - Bahn Service prüfen, DB keine live Info, VVS fehlende API Info
    - 3 fehlende API Services konkretisieren
    - Wo hosten wir unsere MicroServices?
    - Trello Board erstellen und Backlog pflegen
    - Use Cases und Datenobjekte für Adapter definieren
    - 
    
    
## API UI to Trigger Router
Structure of parameter object is defined by trigger type
```json
{
  "trigger": {
    "type": "HomeOffice"
    "parameters": {}
  }
}

{
  "trigger": {
    "type": "ReiseEmpfehlung"
    "parameters": {
      "destination": "Stuttgart"
    }
  }
}
```

## Trigger Router to Use-Case
Structure of parameter object is defined by trigger type
```json
{
  "trigger": {
    "type": "HomeOffice"
    "parameters": {}
  }
}

{
  "trigger": {
    "type": "ReiseEmpfehlung"
    "parameters": {
      "destination": "Stuttgart"
    }
  }
}
```