# Sprint 4

## Maximilian Waidelich

[Issue #64](https://github.com/re-quest-team/request/issues/64)

---

## Niko Pavlovic

[Issue #67](https://github.com/re-quest-team/request/issues/67)

---

## lixl99

[Issue #34](https://github.com/re-quest-team/request/issues/34)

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

Große Teile vom Code konnten von der vorherigen Single Choice Quest übernommen werden.

Die Suche nach Lösung ist stark verinfacht, durch die TypeScript Erfahrung des letzen Sprintes

### Was nicht gut lief

Zum mappen von Arrays müssen Arrays Keys zugeordnet werden. Da beim Mischen der falschen und richtigen Antworten zwei unterschiedliche Arrays mit verschiedenen Keys gemischt werden müssen, müssen entweder neue Keys zugeordnet werden, oder es muss sichergegangen werden, dass die Keys der Antworten sich nicht überschneiden.

Das Vergleichen von Arrays muss implementiert werden. Dabei muss sichergegangen werden das die Reihenfolge beider Arrays übereinstimmt.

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