# Sprint 3

## Maximilian Waidelich

[Issue #27](https://github.com/re-quest-team/request/issues/27)

### Was gut gelaufen ist

Next.js hat schon sehr gutes eingebautes Support für Internationalized Routing (i18n). Man muss nur eine library auswählen die die richtige Features für uns hat.

Es ging sehr schnell auf 3 Wahlen herunter:
- [`react-intl`](https://formatjs.io/docs/getting-started/installation/)
- [`react-i18next`](https://react.i18next.com/)
- [`next-intl`](https://github.com/amannn/next-intl)

[`react-i18next`](https://react.i18next.com/) ist am Ende weggefallen weil diese kein [Fast Refresh](https://nextjs.org/docs/basic-features/fast-refresh) support hat.

Ich habe mich für [`react-intl`](https://formatjs.io/docs/getting-started/installation/) entschieden weil das setup sehr leicht ist und die extra Features von [`next-intl`](https://github.com/amannn/next-intl) hier nicht gebraucht werden.

Durch Prisma ließ sich die Datenbank ohne Probleme um neue Felder erweitern die für i18n nötig sind.

### Was nicht gut gelaufen ist

Am Anfang habe ich versucht [`react-i18next`](https://react.i18next.com/) zu verwenden, ich habe aber dann erst spät bemerkt dass es kein [Fast Refresh](https://nextjs.org/docs/basic-features/fast-refresh) support hat, und man deshalb bei jeder Änderungen den Server neu starten muss.

Da die App schon weit entwickelt ist, war es viel Arbeit durch jede Datei zu gehen und zu schauen ob es denn da Texte gibt wo i18n eingebaut werden muss.

### Probleme

Die Änderungen die von den anderen Studenten gemacht werden, benutzen nicht i18n, man muss also im nächsten Sprint ein letztes mal durch die neuen Dateien gehen und i18n einfügen.

---

## Niko Pavlovic

[Issue #30](https://github.com/re-quest-team/request/issues/30)

### Umsetzung:  
- npm Modul [qr-code-styling](https://www.npmjs.com/package/qr-code-styling) (README ladet nur auf [Github](https://github.com/kozakdenys/qr-code-styling))
  - Probleme:
    - Modul wirft beim neu laden (F5) `ReferenceError: self is not defined` 
      - Grund: Es ist ein Client-Side Modul und die Server-Side hat 'window' und 'self' nicht
      - Fix: npm Modul [node-self](https://www.npmjs.com/package/node-self) (muss vor 'qr-code-styling' importiert werden)
- PDF erstellen mit [jspdf](https://www.npmjs.com/package/jspdf)
  - pdf wird mit jpng Screenshot des gerenderten HTML gefüllt und gespeichert
  - Screenshots werden mit dem npm Modul [html2canvas](https://www.npmjs.com/package/html2canvas) erstellt
- Styling mit [tailwind](https://tailwindcss.com/docs/installation)
- Dokumentation von [React](https://reactjs.org/docs/getting-started.html)

### Was gut lief  
Das alles mit einzelnen UI Komponenten zusammengesetzt wird macht es einfach zu verstehen wo zu arbeiten ist. 

Die downloads für `.png` und `.svg` waren schnell implementiert, da das verwendete Modul bereits eine `.download()` Methode mitgeliefert hat.

Änderungen am Styling waren durch Tailwind einfach umzusetzen und die Dokumentation dazu hat es leicht gemacht bestimmte dinge zu finden. Viel angenehmer als das arbeiten mit `.css` Datein.

Für viele kleinere Probleme auf die man stoßt kann recht schnell eine Antwort oder ein Modul gefunden werden.

Fast Refresh hat es sehr angenehm gemacht die UI zu bearbeiten und schnell etwas zu probieren.

### Was nicht gut gelaufen ist  
Es gibt sehr viele Module, manche haben mehr Features als gebraucht werden, andere wurden seit Jahre nicht aktualisiert.
Um die Module zu finden die ich verwende, hab ich nach Popularität und dem Datum des letztes update geschaut.

`ReferenceError: self is not defined`:  
Sehr viele suchen auf Google, viele mögliche Lösungen ausprobiert, haben alle nicht funktioniert.  
Dadurch hab ich erst andere Module zum generieren eines stilisierten QR-Codes probiert. 
Durch Zufall bin ich auf das Modul 'node-self' gestoßen das mein Problem behoben hat, somit konnte ich das erste Modul wieder verwenden.  

QR-Code als `.pdf`  
Die meisten probierten Module haben nicht ganz wie gewollt funktioniert oder hatten Kleinigkeiten die sie nicht für das Projekt geeignet gemacht haben. 

---

## lixl99

[Issue #34](https://github.com/re-quest-team/request/issues/34)

### Umsetzung

Erstellung der Text-Input Quest mit vergegebenen Struktur (PlayView, EditView, Index und Store). Die Quest wurde den zu benutzenden Quests hinzugefügt.

#### Aufbau
- Frage 'String'
- Antwort 'String'
- UseQuestStore für Zugriff auf Variablen

Die Frage und die dazugehörende Antwort kann bei der Editview eingelesen und gespeichert werden.
Bei der Playview wird, bei der Eingabe einer Antwort durch den Spieler diese abgefragt und verglichen (Text eingabe Feld mit "Überprüfen" Button.
Bei korrekter Eingabe wird successToast und successConfetti aufgerufen. Bei falscher Eingabe incorrectToast.

### Was gut gelaufen ist

Die drüber liegende Struktur der Quests macht es einfach neue Quests zu implementieren.

### Was nicht so gut lief

Probleme mit typescript und reinarbeiten in das Projekt. Noch fehlende Implementierung mehrerer Sprachen alternativ zu deutsch. Wird aber noch hinzugefügt.

---

## Korbinian Wieser

[Issue #35](https://github.com/re-quest-team/request/issues/35)

### Umsetzung

Sourcefile Benennung der files in `collections/Quests/NumberInput` an schon vorher implementierte Quests angepasst.  

Type QUEST_NUMBER_INPUT wurde mithilfe von prisma dem Datenbankschema hinzugefügt.  

Als Icon für Number Input Quest hab ich das ' CalculatorIcon'  verwendet.

#### Aufbau von Number Input Quest
- Frage `string`
- Antwort `number`
- Einheit `string`
- Zugriff auf Variablen in Edit-/PlayView über `useQuestStore`

#### Anzeigen der Einheit
- mithife der [bootstrap input-group](https://getbootstrap.com/docs/4.0/components/input-group/) Komponente realisiert
- InputField erhielt einen neuen parameter unit, worin man die Einheit dem InputField übergibt
- Einheit wird unter der Nummerneingabe angezeigt

#### Validierung von Edit und Play Eingabe
- mithilfe von [yup](https://www.npmjs.com/package/yup?activeTab=readme) realisiert 
- file `validation.ts` beinhaltet yup Schema
- mithilfe von [`useForm(yupResolver)`](https://www.react-hook-form.com/api/useform/) konnte man die einzugebenden Variablen zur Validierung registrieren und die Error in InputField setzen

### was gut gelaufen ist

Anzeigen der Einheit mithilfe von [bootstrap input-group](https://getbootstrap.com/docs/4.0/components/input-group/) war schnell in InputField eingebaut.  
Das Validierungsschema war mithilfe von [yup](https://www.npmjs.com/package/yup?activeTab=readme) sehr schnell erledigt und desses Aufbau leicht zu verstehen.

### Probleme bei der Implementierung

Validierung in der EditView gestaltete sich recht schwierig, da der Speichern Button außerhalb der Klasse eingebaut wird. Zudem werden die internen Daten, die zur Validierung verwendet werden, nur bei Click außerhalb des InputFields aktualisiert (auch in PlayView).  

Bei SelectField, das als Dropdown Select fungiert, wird der Defaultwert beim Öffnen zur Bearbeitung eines Quests gesetzt.  

Das Aufhalten des Schließens des Eingabefensters beim Drücken des Save Buttons mit ungültiger Validierung musste sehr umständlich in QuestTypeModal implementiert werden (questType -> Validation)

---

## Abtin Darbandy

[Issue #36](https://github.com/re-quest-team/request/issues/36)

### Umsetzung

- Quest Type der Datenbank hinzufügen
  - Fragestellung als String
  - Richtige Antwort als String
  - Flasche Antworten als String Array
- Multiple Choice Quest mihilfe von vorheriger Quest"Text_Input" als vorlage starten.
  - In PlayView falsche und richtige Antworten mischen und HTML Abschnitt generieren
- Variable falsche Antwortlänge hinzugefügen und Kontrolle über Knöpfe hinzufügen

### Was gut lief
Viele der notwendigen Ressourcen waren schon Implemntiert, so war ein hinzufügen eines Icons aus der heroicon library schnell umgesetzt.  
Das GitHub war gut strukturiert und ein eigener Branch war einfach erstellt.
Es steht einiges and Dokumentation zu React und TypeScript zur Verfügung, was die Problembehandlung sehr vereinfachte.

### Was nicht gut lief
Es war kein Testing möglich, da der Zugriff auf den Authenticator nicht mehr funktionierte. 

Die variable Erstellung der Seite um verschiedene Antwortmengen darzustellen war nicht eindeutig ersichtlich, da der von mir gewohnte Weg diese zu erstellen nicht funktionierte. Der Datentyp der React-funktion React.createElement(), nicht mit useRef kompatibel war.

Das Array welches die falschen Anwtorten erhielt mussten in eine Map mit Keys verwandelt werden. Die Generation der richtigen Keys umzusetzen war schwierig.


---

## Michael Laule

[Issue #41](https://github.com/re-quest-team/request/issues/41)
* [Branch für das Issue](https://github.com/re-quest-team/request/tree/develop-image-comb-quest)

### Umsetzung
_Disclaimer: Das Feature konnte nicht rechtzeitig zum Ende des Sprints implementiert werden_
* Quest Type der Datenbank hinzufügen.
* Aufbau der Image Combination Quest:
   * Aufgabenstellung als String 
   * URL des Bildes das zusammengestellt werden soll als String 
   * URLs des richtigen Bilder als String Array
   * URLs des richtigen Bilder als String Array
   * URLs der vom Spieler ausgewählten Bilder als String Array
* EditView.tsx, index.ts, PlayView.tsx und store.tsx an die Anforderungen der Quest anpassen.
### Was gut lief
* Das Projekt ist gut Strukturiert, so das man sich trotz der Größe gut auskennt.
* Viel Dokumentation zu React und TypeScript.
### Was nicht gut lief
* Sehr komplexes Framework, man muss sich in ziemlich viel einarbeiten.
* Ich hab Probleme mit dem Anzeigen von Bildern.
* Für das Hochladen von Bildern muss wahrscheinlich noch ein neuer FileUpload als Komponente implementiert werden. 

---

## Adrian Prawda

[Issue #42](https://github.com/re-quest-team/request/issues/42)

### Umsetzung
_Disclaimer: Das Feature konnte nicht rechtzeitig zum Ende des Sprints implementiert werden, mehr dazu [hier](https://github.com/re-quest-team/request/wiki/Sprint-3-Software-Architektur#was-nicht-gut-gelaufen-ist-2)_

Der Editor sollte als wiederverwendbare, konfigurierbare Komponente Entwickelt werden. Zur implementierung standen dabei zwei Frameworks zur näheren Auswahl, [`Slate.js`](https://github.com/ianstormtaylor/slate) und [`Lexical`](https://github.com/facebook/lexical). Die entscheidung für Slate.js fiel dabei aus folgenden Gründen:
* Größere Community macht es signifikant einfacher Lösungen zu etwaig auftretenden Problemen zu finden
* Stabilers Projekt sicherd das Feature gegen unerwartete Probleme ab (Lexial ist noch in der Beta)
* Weniger Anderungen zwischen Updates als bei Lexical machen es einfacher relevante Informationen zu dem Projekt zu finden

Die Implementierung des Editors kann in folgende Sektionen unterteilt werden:

#### Toolbar und Buttons
Die Toolbar und Buttons müssen jeweils auch als wiederverwendbare Komponenten realisiert werden, da Slate.ja keine standard Toolbar anbietet. Die Toolbar stellt dabei das Interface zwischen dem User und der Formatierung der Texteingabe dar. Es existieren zwar bereits Buttons als Komponenten im Projekt, jedoch sind diese nicht flexibel genug konfigurierbar um den Anforderungen der Toolbar gerecht zu werden.

#### Editor
Der Editor muss als eigenständige Komponente implementiert werden, die die vorher erwähnte Toolbar nutzt um so auf Formatierungsanfragen zu reagieren. Auch muss der Editor im Stande sein Daten im Markdown format zu lesen und zu speichern, was einen seperaten Markdown (de-)serialisierer Erfordert. Die Usereingaben werden zwar während einer laufenden User Session zwischengespeichert, für eine langfristigere Speicherung dieser Daten (z.B. in einer Datenbank) ist jedoch der Nutzer der Komponente erforderlich. Dazu werden callbacks genutzt die den Nutzer über Änderungen in der Nutzereingabe aufmerksam machen

#### (De-)Serialisierer
Da der Editor Text im Markdown format erkennen und korrekt interpretieren können muss, dies funktionalität aber nicht standardmäßig von Slate.js bereitgestellt wird ist es erfoderlich einen eigenständigen (De-)Serialisierer für die Interne Repräsentation der Nutzereingabe zu entwickeln. Da intern eine HTML repräsentation verwendet wird handelt es sich hierbei konkret um einen HTML-zu-Markdown (De-)Serialisierer.

### Was gut gelaufen ist

Next.js macht es sehr einfach wiederverwendbare Komponenten zu entwickeln und konfigurieren, daher war das Einbinden von selbigen in die bestehende Architektur trivial.

### Was nicht gut gelaufen ist

Ich bin fälschlicherweise davon ausgegangen das es bereits mehr-oder-weniger fertige Lösungen für das gestellte Problem gibt, da Rich-Text Editoren einzubinden einen doch recht häufigen Use-case darstellen. Es hat sich aber gezeigt das es sich bei allen Lösungen in Wahrheit um Frameworks handelt bei denen ein signifikanter Aufwand zur Implementierung betrieben werden muss. Das Demo-Beispiel von [Slate.js](https://www.slatejs.org/examples/richtext) kommt so zum Beispiel auf ca [500](https://github.com/ianstormtaylor/slate/blob/main/site/examples/richtext.tsx) [Zeilen](https://github.com/ianstormtaylor/slate/blob/main/site/components.tsx). Da ich nicht von einem Implementierungsaufwand dieser Größe gerechnet habe ist es mir leider auch nicht gelungen das Feature bis zum Ende des Sprints in ausreichendem Umfang zu Entwickeln.

### Improvements

Der Editor wurde vor der Implementierung des i18n Supports entwickelt und könnte daher um diesen erweitert werden

---

## Thomas Rottenfusser

[Issue #44](https://github.com/re-quest-team/request/issues/44)
### Umsetzung
Meta bietet Bibliotheken an, welche es ermöglichen über einen Token auf Instagram Inhalte zuzugreifen. Das war für unsere Zwecke leider nicht geeignet, da wir keinen extra Account bei Meta erstellen wollten bzw. nicht die Nutzer der Anwendung dazu zwingen wollten sich bei Instagram anzumelden. Dabei blieb dann nur noch die Möglichkeit den von Instagram zur Verfügung gestellten Embed Code so umzuschreiben, dass der Code dynamisch veränderbar ist. 

Es gibt zwei Möglichkeiten:
* iframe
* Instagram Embed Script

Die zweite Möglichkeit ist rausgeflogen, da das Skript nur einmal ausgeführt wird und somit beim Mehrfachen öffnen des Instagram Embeds Modals, das Embed nicht mehr anzeigt. Somit viel die Entscheidung auf iframe.

### Was gut gelaufen ist
Mit iframe war die Implementierung einfach, da lediglich der Instagram Embed Link benötigt wird.

### Probleme
Meta hat in den letzten Jahren viel bei den Instagram Embeds verändert und somit war die Doku, die man im Internet gefunden hat, nicht immer aktuell. Der Embed Code der von Instagram zur Verfügung gestellt wird funktionierte nicht Einwandfrei, es fehlte "http:" beim Skript Source Link. Das Modal führte das Instagram Skript nur einmal aus und beim Erneuten öffnen wurde somit das Instagram Embed nicht mehr angezeigt.

[Instagram Embed Module](https://github.com/re-quest-team/request/wiki/Instagram_Embed_Module)

---

## Denis Stocker

[Issue #45](https://github.com/re-quest-team/request/issues/45)

### Umsetzung:  
-Textarea zum eingeben des Embedcodes zum gewünschten Youtubevideo erstellen.  
    -Problem  
      -Es wird nur der Link zum Youtube-Video benötigt.  
      -Lösung: Link aus dem iframe-string extrahieren und gewünschte features manuell hinzufügen.  
-Inputfield für Timestamps erstellen.  
    -Timestamps auslesen und in Sekunden umrechnen.  
    -Youtube-Link mit Timestamps erweitern.  
### Was lief gut  
Mit dem von Felix bereits implementierten Text Module war das aufsetzen des Youtube-Embed-Modules schnell und einfach möglich.  

Der Link zum Youtube-Video war einfach zu extrahieren und die gewünschten features (z.b. Fullscreen und Größe des Videos) waren mit Hilfe von Tailwind schnell implementiert.  

Die fast refresh funktion hat das testen und bugfixen sehr erleichter.  

### Was lief nicht so gut  
Das extrahieren und speichern der Timestamps aus den erstellten InputFields war aufwändig.  

Kurz vor fertigstellung des Projekts bekam ich beim laden des Gamerooms einen Fehler, welcher auch beim testen ohne dem von mir geschriebenen Code geworfen wurde. Dadurch konnte ich die vollständige Funktionalität der Timestapms nicht auf meinem PC testen und musste das mit Hilfe eines Teammitglieds testen.

---

## Konstantin Geiger

Krank