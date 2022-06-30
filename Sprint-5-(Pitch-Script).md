# 3min Pitch
## Teil 1 (Abtin Darbandy)
Wart ihr schon mal im Museum?  
*Schon ziemlich langweilig*  
Schon mal ein Escaperoom gemacht?  
*Schon ziemlich wild*

Was wenn wir die beiden kombinieren?

\*\**BAM* \*\*

![re:quest](https://github.com/re-quest-team/request/blob/main/assets/logos/request-logo.svg)

### Was ist re:quest

re:quest ist ein Open Source Framework zum Erstellen webbasierter "Quests" (im Stile von Escape Games), bei deren Lösung Digitale Kompetenzen – aber vor allem der Spaß gefördert wird. Entlang von Storys, werden Aufgaben gelöst, visuell programmiert oder Daten exploriert und analysiert.

### An wen richtet sich re:quest?

Bei der Zielgruppe unterscheiden wir zwischen den Ersteller\*innen und den Spieler\*innen der digitalen Escape Games. Außerschulische Bildungseinrichtungen wie Museen oder Schülerlabore können Quests erstellen und Kindern und Jugendlichen anbieten. Diese können am PC, Laptop, Tablet oder Smartphone interaktiv die Rätsel in den Abenteuern lösen.

## Teil 2 (Denis Stocker)
### Wie kann re:quest genutzt werden?

re:quest läuft vollständig im Browser. Es ist daher plattformunabhängig und muss nicht als App installiert werden. Sowohl das Erstellen der Quests als auch das Spielen kann mithilfe des React-frameworks Next.js vollständig im Browser geschehen.

### Was ist React?

Bei React handelt es sich um eine Javascript Library die Developer unterstützt mit Hilfe von Komponenten und States reaktive User Interfaces anhand von Toolboxes zu bauen.

### Was ist Next.js?

Next.js ist ein Framework was es sehr einfach macht reaktive und dynamische Websiten und Webserver zu programmieren. Next.js vereinfacht vieles was mit React sehr aufwändig ist: das Routing beispielsweise, wird einem von Next.js vorgegeben und wird einfach durch die Ordner Hierarchie und den Dateinamen erzeugt. Dazu bringt Next.js auch Typescript support, was wir in unserem Projekt benutzt haben.

---

# 20min Vorstellung

## Screencast
- [Video](https://www.youtube.com/watch?v=yBhsUwXbh7Q)

## Architektur (Adrian Prawda)
> Wurde in aufbereiteten Folien präsentiert, hier ist nur eine grobe Auflistung
Stack:
- Node JS
  - Next JS : React (based) Framework
    - Javascript / Typescript
  - Prisma : Data modeling language
  - Tailwindcss : styling
- AWS Suite
  - RDS: Database (postgreSQL)
  - Lambda : "event-driven, serverless computing platform"
  - Cognito : Authorization Tool
  - S3 : File uploader
- Deployment für die Entwicklung mit Vercel

## Ordnerstruktur (Nikola Pavlovic)
> Wurde wegen Zeitbeschränkung ausgelassen  
- Kommen mit dem Setup
  - `pages` : Next.js Pages Ordner, behinhaltet einzelne Seiten die angezeigt werden können, wie auch die API der App
  - `public` : Alle Datein die über die URL aufrufbar sein sollen, z.B. das favicon der App
  - `styles` : Globales Styling für der App
- Hinzugefügt
  - `assets` : Assets wie Logos und Bilder
  - `collections` : Media und Quest Module die für re:quests im Studio zur Verfügung stehen
  - `components` : UI Komponenten wie z.B Stylisierte Text Boxen, Buttons, Navbar etc. 
  - `features` : Komponenten und API kommunikations Funktionen für Features in der App, wie ein Game, eine Quest oder ein Room
  - `lang` : Übersetzungen für die Internationalisierung
  - `lib` : Eigene Bibliotheken die in der App verwendet werden
  - `prisma` : Prisma Schema und Datenbank Migrationen 
  - `stores` : Stores bzw. Zustände die in der App verwendet werden um z.B Daten einzelner Quests zu speichern
  - `types`: Eigene Typen die in der App verwendet werden
  - `utils` : Helfer Funktionen wie z.B. ein Array randomizer

## Reflexion (Thomas Rottenfusser)
- Was ist für Sie die größte Herausforderung in dem Projekt?
  - Javascript und Typescript lernen  
    `== vs ===`  
    `('b' + 'a' + + 'a' + 'a') = 'baNaNa'`  
    `++[[]][+[]]+[+[]] = '10'` (Nein das ist nicht [Brainfuck](https://de.wikipedia.org/wiki/Brainfuck))
  - Mit Next JS vertraut machen
  - Alle arbeiten mit der gleichen DB, jeder muss die Änderungen am Schema haben da ohne diese nicht auf die DB zugegriffen werden kann
- Was haben Sie in dem Projekt gelernt?
  - Arbeiten mit Issues und Pull Requests auf Github
  - Framework Next JS kennengelernt
  - Dokumentieren mit Arc42

