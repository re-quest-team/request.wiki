# Sprint 4

**Arc42 Doku** ist [hier](#doku-arc42)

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

### Umsetzung

- alle Quests werden `QuestTypeModal` als Parameter übergeben, damit man die Quest nach Abschluss der Quest Option darstellen kann
- in `QuestTypeModal` wird die Option beim Speichern in der Entität Quest abgespeichert
- in RoomView werden die Quests nun nach Abschluss einer anderen angezeigt, falls die Option eingestellt wurde
- Option kann man an- und ausschalten
- bei Aktivierung wird ein weiteres SelectField angegeben zur Angabe der Quest
- für i18n wurde `indexOf` hinzugefügt

Vor der Implementierung dieses Issues war ein "hard coded" Beispiel im Projekt eingebaut, worauf man gut aufbauen konnte.

### Was gut lief

Verstecken der Quests, die nach Abschluss anderer angezeigt werden sollen, konnte gut durch Abänderung des vorher verwendeten Mappings implementiert werden. Nach Abschluss einer Quest wird automatisch die Anzeige der Quests aktualisiert, weshalb das Einbauen dieses Baustein weniger komplex als erwartet war. Das "hard coded" Beispiel war eine gute Grundlage zur Implementierung der Anzeige eines Quests nach Abschluss einer anderen Quest.

### Probleme bei der Umsetzung

Die `SelectFields` (bzw. Dropdowns) werden bei erneutem Öffnen der Quest auf den Standard zurückgesetzt. Zudem konnte kein Wert bei Öffnen des Modals dem `SelectField` zugewiesen werden. Liegt womöglich an der Umsetzung der `SelectFields`.  

Beim Einbauen der Option eine Quest nach Abschluss einer anderen anzuzeigen, gab es Probleme bei der Definition der [1:1 Relation zu sich selbst](https://www.prisma.io/docs/concepts/components/prisma-schema/relations/self-relations) (hier: Entität `Quest`). Final mussten zwei Relations und ein Key der Quest zum Schemata hinzugefügt werden. Relational Quest Objekt zu sich selbst (hier: `showAfter`) konnten nicht verwendet werden, alles musste über den Key gehandhabt werden.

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
- [Branch für das Issue](https://github.com/re-quest-team/request/tree/develop-image-comb-quest) 

### Umsetzung
- Der  Strukturelle Aufbau der Quest wurde leicht verändert:
  - Aufgabenstellung als String.
  - URL des Bildes das zusammengestellt werden soll als String.
  - URLs der richtigen Bilder als String Array.
  - URLs der falschen Bilder als String Array.
  - URLs der zu richtigen und falschen Bilder als String Array in zufälliger Reihenfolge.
  - Richtige Antworten als Boolean Array.
- Richtige Antworten werden in einer Map mit Nummer als Key und Boolean als Value gespeichert.

### Was gut lief
- Das Projekt ist gut Strukturiert, so das man sich trotz der Größe gut auskennt. 
- Viel Dokumentation zu React und TypeScript. 
- Mit den Beispiel Bildern funktioniert die Quest so wie sie gedacht ist.

### Was nicht gut lief
- Sehr komplexes Framework, man muss sich in ziemlich viel einarbeiten. 
- Um eine variable Anzahl an Bilder, jeweils mit einer Checkbox, anzuzeigen und zu verwalten hat mich recht viel Zeit gekostet
- Nicht so leicht zum debuggen daher ist die Fehlersuche kein Spaß.
  - Schwierigkeiten mit maps: ich dachte ich verwende Strings als Key es waren aber Objekte
  - .includes() bei Arrays hat aus dem gleichen Grund nicht funktioniert
- Das Feature, das Bilder hochgeladen werden können, konnte leider auch in diesem Sprint nicht realisiert werden.
  - Daher muss auf die Antwort von Felix Erdmann gewartet werden, ob mein Branch auf den develop Branch gemerged werden kann.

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

### Umsetzung:  
- Image Module basierend auf dem Text Module und dem Youtube Module erstellen.  
- Die von React bereitgestellte Image component importieren.  
- Mit Hilfe der Image optimization das eingefügte Bild an die Größe des Containers anpassen.  


### Was lief gut  
Vieles vom Code konnte aus den Text bzw. Youtube Modulen übernommen werden.  

Die Image component, welche in React zur Verfügung steht macht das Einfügen und bearbeiten von Bildgrößen sehr einfach.  

### Was lief nicht so gut  
Ich habe zunächst viel Zeit investiert um ein Image mit einem iframe einzufügen, bei diesen iframes ist das optimieren der Bilder allerdings sehr umständlich.  
Die Schärfe der angezeigten Bilder hängt von der originalen Auflösung der Bilder ab und kann manuell nicht geändert werden.  


---

## Konstantin Geiger

[Issue #40](https://github.com/re-quest-team/request/issues/40)

### Blockly Quest:

### Was gut gelaufen ist
- Einarbeitung ins Projekt
- Einfügen der Quest in die Questauswahl

### Was nicht gut gelaufen ist
- Schlechte Dokumentation der React implementation von Blockly
- Sehr viele implentationsarten führt zu verwirrung was zu wem gehört
- Zu wenig Zeit

### Probleme
Nach unterschiedlichen Methoden die Blockly Quest einzubauen hat sich letzendlich immer das 
selbe Problem gestellt. Das Grid und die Toolbox werden nicht angezeigt. Vermutung ist das 
diese nicht kompatibel sind mit dem Modal Fenster was beim Spielen einer Quest geöffnet wird.


# Doku Arc42

## Laufzeitansicht 6

Im folgenden wird beschrieben wie ein User eine bereits erstelle Quest spielen kann. Das Diagramm zeigt eine beispielhafte Interkation von der Startseite bis zum Spielen und Lösen einer speziellen Quest.

![Runtime View - Solve Quest ](https://i.imgur.com/kkNFcGU.jpg)

Zuerst werden auf der Startseite alle verfügbaren Games angezeigt. Dazu wird der /api/games Endpoint ohne Argument angesprochen um eine Liste aller verügbarer Games zu erhalten.

Nach dem selektieren einer dieser Games wird der Nutzer zur ersten Quest des ersten Rooms des Games weitergeleitet. Dazu wird zuerst der `/api/games` Endpoint angesprochen mit der Game ID als Argument um die IDs der darin enthalten Rooms herauszufinden. 

Die erste dieser IDs wird verwendet um über den `/api/room` Endpoint mit der Room ID als Argument die Liste an Quest IDs zu erhalten, die in diesem Room sind.

Final wird über den `/api/quest` Endpoint mit der ersten Quest ID als Argument die Daten der Quest die angezeigt werden soll ermittelt. Diese Quest wird dann schlussendlich dem User angezeigt.

Der User kann nun die Quest frei bearbeiten. Wenn die Bearbeitung der Quest abgeschlossen ist, kann der User der Logik dies über einen Button signalisieren. Dieser wiederum führt die `onSolve()` Methode der Quest aus die die Lösung auf Richtigkeit überprüft und das Ergebnis dieser Lösung lokal auf dem Endgerät des Users speichert. Dem User wird anschließend bekanntgegeben ob er die Quest erfolgreich gelöst hat.


## Architekturentscheidungen 9

|Beschreibung|Kontext|Entscheidungen|Konsequenzen|Status|
| -          |-      |-             |-     |-           |
| Programmiersprache | Die Entwicklung benötigt eine Programmiersprache für die Webentwicklung | TypeScript | Die Studenten mussten sich mit einer neuen Programmiersprache befassen | Implementiert |
| Framework     | Ein Framework unterstützt die Entwicklung | Next.js - React | Erleichterte Bedienung von React | Implementiert | 
| Dateispeicher | Ein Datenspeicher für größere Dateien wird benötigt | S3 bucket | Re:edu ist von AWS abhängig  | Implementiert |
| Datenbank     |  Persistente Datenhaltung   |  Prisma | Datenhaltung ist vereinfacht worden | Implementiert |
| Verifizierung | Persönliche Daten müssen gesichert werden | Amazon Cognito | Verifizierung ist vereinfacht | Implementiert |

