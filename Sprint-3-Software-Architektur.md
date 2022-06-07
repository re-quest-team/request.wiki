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

---

## Korbinian Wiesner

[Issue #35](https://github.com/re-quest-team/request/issues/35)

---

## Abtin Darbandy

[Issue #36](https://github.com/re-quest-team/request/issues/36)

---

## Michi Paranoia

[Issue #41](https://github.com/re-quest-team/request/issues/41)

---

## Adrian Prawda

[Issue #42](https://github.com/re-quest-team/request/issues/42)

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

---

## Konstantin Geiger

Krank