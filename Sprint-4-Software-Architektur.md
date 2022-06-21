# Sprint 4

## Maximilian Waidelich

[Issue #64](https://github.com/re-quest-team/request/issues/64)

### Umsetzung
Neue Dateien anschauen und i18n einfügen

### Was gut lief
Wegen git history und git diff konnten die Änderungen schnell gefunden werden.  
Bei manchen Dateien wurde schon im letzten Sprint von den anderen Teammitglieder i18n eingebaut wodurch sich die Arbeitslast reduziert hat.

---

## Niko Pavlovic

[Issue #67](https://github.com/re-quest-team/request/issues/67)
### Umsetzung:  
- Lücken und deren Karten wollte ich als Drag and Drop (DnD) implementieren
- dazu wird [react-beautiful-dnd](https://www.npmjs.com/package/react-beautiful-dnd) ([Github](https://github.com/atlassian/react-beautiful-dnd)) verwendet, da es bereits im Projekt verwendet wird ([hier](https://github.com/re-quest-team/request/blob/main/features/room/components/RoomList.tsx))
  - [Dokumentation](https://github.com/atlassian/react-beautiful-dnd/tree/master/docs)
  - [Beispiele](https://github.com/atlassian/react-beautiful-dnd/blob/master/docs/about/examples.md)
- Styling mit [tailwind](https://tailwindcss.com/docs/installation)

### Was gut lief  
Durch die Dokumentation des Moduls war das Grundgerüst der DnD Funktionalität schnell aufgestellt.  

Fast Refresh hat es leicht gemacht die UI ständig zu testen und auf Fehler zu untersuchen.

Es gab keinen Punkt wo ich nicht wusste was zu machen ist, es ist klar wo der GapText Ordner hin muss und welche File Struktur zu benutzen ist.
Die Aufgaben der einzelnen Files war am Beispiel von [Crypto](https://github.com/re-quest-team/request/tree/main/collections/Quests/Crypto) leicht zu erkennen.

### Was nicht gut gelaufen ist  
Vergessen das `schema.prisma` auf `origin/develop` zu pushen nachdem die GapText Quest zur Datenbank hinzugefügt wurde.
- Ist schnell aufgefallen und wurde von jemanden behoben

Durch das nutzen von mehreren Arrays gab es schnell Fehler die erst nach einer Weile auffallen.
Beispielsweise das aufrufen eines Elements `type { key, value }` aus einem Array `type { key, value }[]` über den index `array[index]` statt nach dem Schlüssel zu filtern `array.filter(elm => elm.key == x)`  

---

## lixl99

[Issue #34](https://github.com/re-quest-team/request/issues/34)
### Umsetzung
- Die Text Input Quest war fertig zu stellen.
- Der Sprach support für Deutsch und Englisch sollte hinzugefügt werden.
- Über das intl konnte dies leicht mit aufgenommen werden.

### Was gut lief
Die Struktur für mehrere Sprachen ist sehr intuitiv und leicht zu benutzen. Dadurch konnte dies schnell hinzugefügt werden.

### Was nicht so gut lief
Kommunikation im Projekt war nicht so gut. Was zu tun ist und wer was übernimmt. Und wie beim letzten Sprint, javascript und typescrypt ist für mich noch verwirrend zu benutzen.

---

## Korbinian Wieser

[Issue #39](https://github.com/re-quest-team/request/issues/39)

---

## Abtin Darbandy

[Issue #65](https://github.com/re-quest-team/request/issues/65)


### Umsetzung

- Ehemalige Multiple Choice Quest umbennen
- Multiple Choice Quest mit Single Choice Quest als Vorlage erstellen
- richtige antworten als Arrays und als Maps mit Keys speichern
- Checkboxes implementieren
  - Auswahl und Abwahl von Antworten implementieren
- Antwort Validierung erstellen
  - Sichergehen das beide Arrays gleich sortiert werden
  - Vergleich zweier Arrays implementieren 
- Der Vergleich zweier String Arrays wurde in einer sepereraten Klasse erstellt, da dieser womöglich mehrfach benutzt werden könnte

### Was gut lief

Die Suche nach Lösung ist stark verinfacht, durch die TypeScript Erfahrung des letzen Sprintes

### Was nicht gut lief

Zum mappen von Arrays müssen Arrays Keys zugeordnet werden. Da beim Mischen der falschen und richtigen Antworten zwei unterschiedliche Arrays mit verschiedenen Keys gemischt werden müssen, müssen entweder neue Keys zugeordnet werden, oder es muss sichergegangen werden, dass die Keys der Antworten sich nicht überschneiden.

Das Vergleichen von Arrays muss implementiert werden. Dabei muss sichergegangen werden das die Reihenfolge beider Arrays übereinstimmt.

CleanCode wurde für Single Choice nicht beachtet. Ein Großteil des Codes mustte neu geschrieben werden.

---

## Michael Laule

[Issue #41](https://github.com/re-quest-team/request/issues/41)

---

## Adrian Prawda

[Issue #42](https://github.com/re-quest-team/request/issues/42)

---

## Thomas Rottenfusser

[Issue #46](https://github.com/re-quest-team/request/issues/46)
### Umsetzung
* Code aus Instagram Embed kopieren und anpassen
* Edit View anpassen um das iframe während der Bearbeitung zu sehen
* Im Edit View einen Parameter für die Höhe des iframes hinzufügen

Dadurch, dass das iframe bereits im Instagram Embed verwendet worden ist, konnte ich diesen Teil kopieren und an die neue Umgebung anpassen. 
Da es unterschiede bei der iframe Darstellung bei verschiedenen URLs gibt, ermögliche ich es, über einen einzustellenden Parameter, die Höhe anzupassen. 


### Was gut lief
Es konnten viele Elemente aus dem iframe Embed übernommen werden. 

### Was nicht gut lief
Das iframe wurde während der Bearbeitung, nach Veränderung der Parameter, nicht mehr dargestellt. Typescript Code anstelle von HTML im Return löste das Problem.  

[Code iframe](https://github.com/re-quest-team/request/tree/develop-iframe/collections/Media/IFrame)


---

## Denis Stocker

[Issue #47](https://github.com/re-quest-team/request/issues/47)

---

## Konstantin Geiger

[Issue #40](https://github.com/re-quest-team/request/issues/40)