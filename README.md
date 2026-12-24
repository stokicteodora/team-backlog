# Portfolio Scrum-Experiment
## 1. Team und Produkt

| Punkt | Inhalt |
|---|---|
| Teamname | RSA: Rezept-Sammel-App|
| Teammitglieder | Margarita, Teodora, Kaylee, Naima |
| Product Owner | Margarita |
| Scrum Master | Teodora |
| Produktname | Rezeptjournal |
| Zielgruppe | Privatpersonen, die ihre eigenen Rezepte an einem Ort sammeln, ordnen und schnell wiederfinden möchten |

---


## 2. Product Vision

**Vision:** Alle Rezepte an einem Ort speichern und organisieren, statt überall danach suchen zu müssen.

**Warum soll das Produkt entstehen?**
Rezepte liegen oft verstreut in Kochbüchern, Notizen, Chats und Screenshots. Wir wollen das Suchen und Sammeln von Rezepten vereinfachen und eine praktische App für den Alltag schaffen, die eine gute Alternative zu Kochbüchern ist.

**Für wen ist das Produkt?**
- Studenten und junge Erwachsene
- Hobbyköche
- Kochinteressierte
- Personen, die gerne Neues ausprobieren

**Welches Problem löst es?**
Die Zielgruppe hat folgende Bedürfnisse, die heute schlecht abgedeckt sind:
- einfache Bedienung
- Rezepte zentral speichern
- Rezepte schnell wiederfinden

Das Produkt löst das Problem der verstreuten, schwer auffindbaren Rezepte, indem es alles an einem Ort bündelt und übersichtlich verwaltbar macht.

**Das Produkt:** eine persönliche Rezeptwebseite, mit der man
- Rezepte hinzufügen, bearbeiten und löschen kann,
- Rezepte mit Kategorien sortieren und suchen kann,
- Zutaten und Zubereitung anzeigen lassen kann.

**Geschäftsziele**
- Eine praktische App für den Alltag schaffen
- Das Suchen und Sammeln von Rezepten vereinfachen
- Eine gute Alternative zu Kochbüchern bieten
- Rezepte einfach und übersichtlich verwalten können

**Was ist das erste realistische Produktinkrement?**
Das erste Produktinkrement entsteht in Sprint 1: Ein Benutzer kann ein neues Rezept mit Name, Bild, Kochzeit, Portionen, Beschreibung, Kategorie, Zutaten und Zubereitungsschritten erstellen und alle Rezepte in einer Übersicht sehen (US01, US04, US05, US06, US07, US09, US10, US11, US12, US13).

*Hinweis: Wir müssen Herr Käser fragen, dass er uns unser Vision Bild schickt!.*

---

## 3. Product Backlog

**Wichtigste Epics**

| Epic | User Stories |
|---|---|
| Rezepte erfassen | US04, US05, US06, US07, US08, US09, US10, US11, US12, US13 |
| Rezepte anzeigen | US01, US17 |
| Rezepte verwalten | US14, US15, US16, US21 |
| Rezepte ordnen und finden | US02, US03 |
| Benutzerkonto | US18, US19, US20 |

**Wichtigste User Stories:** US01, US04, US05, US11, US12, US17 (Kern der App: Rezepte erfassen und ansehen).

**Priorisierungsmethode:** MoSCoW (Must / Should / Could) kombiniert mit Story Points, um Aufwand und Nutzen abzuwägen.

**Wichtigste Scope-Entscheide**
- Rezepte erfassen und anzeigen kommt vor Suche, Kategorien und Favoriten.
- Das Benutzerkonto (Registrierung, Login, Passwort zurücksetzen) hat tiefere Priorität als die Kernfunktionen.
- Das Bild (US06) wurde trotz Aufwand in Sprint 1 aufgenommen, damit Rezepte von Anfang an mit Foto erfasst werden können.

| User Story | Priorität | Story Points | Akzeptanzkriterien vorhanden? | Bemerkung |
|---|---|---|---|---|
| US01 Rezeptübersicht anzeigen | Must | 3 | Ja | Übersicht als Startseite |
| US02 Rezepte nach Kategorie sortieren | Should | 3 | Ja | Abhängig von US13 |
| US03 Rezepte suchen | Should | 2 | Ja | |
| US04 Neues Rezept hinzufügen | Must | 3 | Ja | Grundlage für US05–US13 |
| US05 Rezeptnamen eingeben | Must | 1 | Ja | |
| US06 Rezeptbild hinzufügen | Should | 3 | Ja | Aufwändig (Upload/Speicherung), in Sprint 1 umgesetzt |
| US07 Kochzeit erfassen | Must | 1 | Ja | |
| US08 Schwierigkeitsgrad wählen | Should | 2 | Ja | einfach / mittel / schwierig |
| US09 Portionenanzahl erfassen | Should | 1 | Ja | |
| US10 Rezeptbeschreibung schreiben | Should | 1 | Ja | |
| US11 Zutaten erfassen | Must | 3 | Ja | |
| US12 Zubereitungsschritte erfassen | Must | 3 | Ja | |
| US13 Rezept einer Kategorie zuordnen | Should | 2 | Ja | Voraussetzung für US02 |
| US14 Rezept bearbeiten | Must | 3 | Ja | |
| US15 Rezept löschen | Must | 2 | Ja | |
| US16 Löschen bestätigen | Should | 2 | Ja | Gehört zu US15 |
| US17 Rezeptdetails ansehen | Must | 2 | Ja | |
| US18 Registrierung | Should | 3 | Ja | |
| US19 Anmeldung mit E-Mail und Passwort | Should | 3 | Ja | Abhängig von US18 |
| US20 Passwort zurücksetzen | Could | 3 | Ja | |
| US21 Lieblingsrezepte markieren | Could | 3 | Ja | Story Points noch zu schätzen |

---

### Akzeptanzkriterien

**US01 Rezeptübersicht anzeigen**
- Die Rezeptübersicht ist die Startseite.
- Jedes gespeicherte Rezept erscheint als Karte mit seinem Namen und den erfassten Angaben.
- Rezepte ohne Bild zeigen einen Platzhalter.
- Gibt es noch kein Rezept, erscheint der Hinweis "Noch keine Rezepte vorhanden."
- Die Rezepte bleiben nach dem Neuladen der Seite sichtbar.

**US02 Rezepte nach Kategorie sortieren**
- In der Übersicht kann eine Kategorie ausgewählt werden.
- Es werden nur Rezepte der gewählten Kategorie angezeigt.
- Es gibt eine Auswahl, mit der wieder alle Rezepte angezeigt werden.
- Gibt es in der Kategorie kein Rezept, erscheint ein Hinweis.

**US03 Rezepte suchen**
- In der Übersicht gibt es ein Suchfeld.
- Es werden nur Rezepte angezeigt, deren Name den Suchbegriff enthält.
- Gross- und Kleinschreibung spielen keine Rolle.
- Bei einem leeren Suchfeld werden alle Rezepte angezeigt.
- Gibt es keinen Treffer, erscheint ein Hinweis.

**US04 Neues Rezept hinzufügen**
- Auf der Startseite gibt es den Button "Neues Rezept", der das Formular öffnet.
- Das Formular hat die Buttons "Speichern" und "Abbrechen".
- Nach "Speichern" erscheint das Rezept in der Übersicht und bleibt nach dem Neuladen erhalten.
- "Abbrechen" führt zurück zur Übersicht, ohne etwas zu speichern, und leert das Formular.

**US05 Rezeptnamen eingeben**
- Das Formular hat ein Feld "Rezeptname".
- Der Name ist ein Pflichtfeld, ohne Name lässt sich das Rezept nicht speichern.
- Der Name erscheint auf der Rezeptkarte.

**US06 Rezeptbild hinzufügen**
- Im Formular kann eine Bilddatei ausgewählt werden.
- Das Bild ist optional, ohne Bild lässt sich das Rezept trotzdem speichern.
- Das Bild wird mit dem Rezept gespeichert und auf der Karte angezeigt.
- Ist das Bild zu gross oder keine Bilddatei, erscheint eine Meldung und das Bild wird nicht übernommen.

**US07 Kochzeit erfassen**
- Das Formular hat ein Feld für die Kochzeit in Minuten.
- Es werden nur positive ganze Zahlen akzeptiert.
- Die Kochzeit erscheint auf der Rezeptkarte, zum Beispiel "30 Min.".

**US08 Schwierigkeitsgrad wählen**
- Im Formular gibt es eine Auswahl mit "einfach", "mittel" und "schwierig".
- Es kann genau ein Schwierigkeitsgrad gewählt werden.
- Der gewählte Schwierigkeitsgrad wird gespeichert und beim Rezept angezeigt.

**US09 Portionenanzahl erfassen**
- Das Formular hat ein Feld "Portionen", das ein Pflichtfeld ist.
- Es werden nur positive ganze Zahlen akzeptiert, sonst erscheint die Meldung "Bitte gib eine positive ganze Zahl ein."
- Die Portionenanzahl erscheint auf der Rezeptkarte.

**US10 Rezeptbeschreibung schreiben**
- Das Formular hat ein mehrzeiliges Feld "Rezeptbeschreibung".
- Die Beschreibung ist optional.
- Die Beschreibung erscheint auf der Rezeptkarte.

**US11 Zutaten erfassen**
- Mit "+ Zutat hinzufügen" kann eine weitere Zeile mit Menge und Zutat eingefügt werden.
- Eine Zutat kann mit "Entfernen" wieder gelöscht werden.
- Zeilen ohne Zutatennamen werden nicht gespeichert.
- Die Zutaten werden zusammen mit dem Rezept gespeichert.

**US12 Zubereitungsschritte erfassen**
- Mit "+ Schritt hinzufügen" kann ein weiterer Schritt eingefügt werden.
- Ein Schritt kann entfernt und mit den Pfeilen nach oben und unten verschoben werden.
- Leere Schritte werden nicht gespeichert.
- Die Schritte werden in der gewählten Reihenfolge mit dem Rezept gespeichert.

**US13 Rezept einer Kategorie zuordnen**
- Das Formular hat eine Auswahlliste "Kategorie" mit Dessert, Hauptgericht und Vorspeise.
- Die Kategorie ist ein Pflichtfeld.
- Die Kategorie erscheint auf der Rezeptkarte.

**US14 Rezept bearbeiten**
- Jedes Rezept hat einen Button "Bearbeiten".
- Das Formular öffnet sich mit den bisherigen Angaben des Rezepts.
- Nach "Speichern" sind die Änderungen sichtbar, und es entsteht kein doppeltes Rezept.
- "Abbrechen" verwirft die Änderungen.

**US15 Rezept löschen**
- Jedes Rezept hat einen Button "Löschen".
- Nach dem Löschen erscheint das Rezept nicht mehr in der Übersicht, auch nicht nach dem Neuladen.
- Die anderen Rezepte bleiben unverändert.

**US16 Löschen bestätigen**
- Vor dem Löschen erscheint eine Rückfrage.
- Bei "Abbrechen" bleibt das Rezept erhalten.
- Nur nach einer Bestätigung wird das Rezept gelöscht.

**US17 Rezeptdetails ansehen**
- Ein Klick auf eine Rezeptkarte öffnet die Detailansicht.
- Die Detailansicht zeigt alle erfassten Angaben: Name, Bild, Kategorie, Kochzeit, Portionen, Beschreibung, Zutaten mit Menge und Zubereitungsschritte in der richtigen Reihenfolge.
- Ein Button führt zurück zur Übersicht.

**US18 Registrierung**
- Das Registrierungsformular hat die Felder E-Mail und Passwort.
- Bei einer ungültigen E-Mail oder einem zu kurzen Passwort (weniger als 8 Zeichen) erscheint eine Fehlermeldung.
- Ist die E-Mail schon registriert, erscheint ein Hinweis.
- Nach der erfolgreichen Registrierung ist das Konto angelegt.

**US19 Anmeldung mit E-Mail und Passwort**
- Man kann sich mit der registrierten E-Mail und dem Passwort anmelden.
- Bei falschen Angaben erscheint eine Fehlermeldung.
- Nach der Anmeldung sieht man die eigenen Rezepte.

**US20 Passwort zurücksetzen**
- Auf der Anmeldeseite gibt es den Link "Passwort vergessen".
- Nach Eingabe der E-Mail erscheint ein Hinweis, wie es weitergeht.
- Mit dem neuen Passwort ist die Anmeldung möglich, mit dem alten nicht mehr.

**US21 Lieblingsrezepte markieren**
- Jedes Rezept hat einen Button, um es als Liebling zu markieren.
- Die Markierung ist sichtbar und bleibt nach dem Neuladen erhalten.
- Die Markierung kann wieder entfernt werden.

> Zusätzlich zu den Akzeptanzkriterien muss für **jede User Story** Folgendes erfüllt sein:
>
> - Eine andere Person hat den Code geprüft und nötige Anpassungen sind erfolgt.
> - Alle Funktionen sind getestet und haben keine kritischen Fehler.
> - Die Änderungen sowie die durchgeführten Tests und deren Ergebnisse sind dokumentiert.
>
> Erst dann gilt eine User Story als erledigt.

---

## 4. Sprint-Dokumentation

### Sprint 1

| Punkt | Inhalt |
|---|---|
| Sprintziel | Ein Benutzer kann ein neues Rezept mit allen Grundangaben (Name, Bild, Kochzeit, Portionen, Beschreibung, Kategorie, Zutaten, Zubereitung) erstellen und in einer Rezeptübersicht sehen. |
| ausgewählte User Stories | US01, US04 (Teodora); US05, US06, US07 (Margarita); US09, US10, US13 (Naima); US11, US12 (Kaylee) |
| Review-Ergebnis |Wir haben alle User Stories geschafft, die wir für Sprint 1 geplant hatten. Man kann jetzt auf unserer Webseite Rezepte erstellen und sieht sie in der Übersicht. Uns ist aufgefallen, dass wir uns beim Fettgedruckten im Formular nicht alle einig waren. "Zutaten" und "Zubereitungsschritte" sind fett, andere Feldnamen wie "Kategorie" aber nicht. Das passen wir im nächsten Sprint noch an, damit es einheitlich ist. |
| Retro-Erkenntnis | In den Dailys haben wir regelmässig miteinander gesprochen, bei der eigentlichen Arbeit danach aber zu wenig kommuniziert. Änderungen und Probleme wurden oft nicht oder zu spät im Team besprochen. Ausserdem wurde uns klar, dass nicht alle im Team den Git-Ablauf (Branches, Pull Requests, Merge) gleich gut verstehen und wir ihn nicht einheitlich anwenden. |
| Verbesserungsmassnahme für Sprint 2 | Margarita schreibt für Sprint 2 klare Regeln für den Git-Ablauf, die für alle gelten. Zusätzlich kommunizieren wir auch während der Arbeit, nicht nur in den Dailys. |

### Sprint 2

| Punkt | Inhalt |
|---|---|
| Sprintziel |  |
| ausgewählte User Stories |  |
| Review-Ergebnis |  |
| Retro-Erkenntnis |  |
| Vorbereitung Klassen-Review |  |

---

## 5. Scrum-Erfahrungen

- **Welche Rolle war besonders anspruchsvoll?**
- **Welche Zeremonie war am hilfreichsten?**
- **Wo hat Scrum dem Team geholfen?**
- **Wo war Scrum schwierig?**
- **Wie hat sich das Backlog verändert?**
- **Welche Scope-Entscheide waren wichtig?**

---

## 6. Persönliche Kurzreflexionen

| Name | Beitrag | wichtigste Erkenntnis | nächster Lernschritt |
|---|---|---|---|
| Naima |  |  |  |
| Margarita |  |  |  |
| Kaylee |  |  |  |
| Teodora |  |  |  |

---

## 7. KI-Nutzungsnachweis

| Sprint/Datum | Wofür wurde KI genutzt? | Prompt oder Kurzbeschreibung | Ergebnis der KI | Was wurde übernommen? | Was wurde verworfen? | eigene Entscheidung |
|---|---|---|---|---|---|---|
| Sprint 1: 07.12.2026 | Hilfe bei der Projektstruktur und der Technologieauswahl | Bitte um Unterstützung beim Erstellen der Projektstruktur und bei der Auswahl passender Technologien für die Rezept-App | Vorschlag für eine einfache Ordnerstruktur (`index.html`, `css/style.css`, `js/main.js`, `package.json`, `.gitignore`, `README.md`) und für die Technologien HTML, CSS, JavaScript und npm | Die Projektstruktur des Ordners Rezeptjournal mit `css/`, `js/`, `index.html`, `.gitignore`, `package.json` und `README.md` sowie die Technologien HTML, CSS, JavaScript und npm | Grössere Frameworks und eine aufwändigere Ordnerstruktur, weil sie für den Umfang von zwei Sprints zu komplex gewesen wären | Wir haben die Vorschläge geprüft und die Struktur und Technologien selbst festgelegt. |
| Sprint 1: 07.12.2026 | Das gesamte README wurde mit KI geschrieben | Bitte um Erstellung des README für das Projekt | Fertiger README-Text mit Projektbeschreibung, Funktionen, Startanleitung und Git-Regeln. | Der Aufbau und der grösste Teil des Textes | Angaben, die nicht zu unserem Projektstand passten, wurden gekürzt oder angepasst | Wir haben den Text kontrolliert und an unser Projekt angepasst. |
| Sprint 1: 07.12.2026 | Git-Problem lösen | Teodoras Änderungen wurden gepusht, aber nicht in `develop` gemergt, daher waren sie nach `git pull origin develop` nicht sichtbar | Erklärung, dass `git pull origin develop` nur den Stand von `develop` holt und ungemergte Branches nicht enthält; Lösung: Branch in `develop` mergen | Vorgehen zum Mergen des Branches in `develop` und anschliessend erneut `git pull origin develop` | Nichts, die Erklärung war direkt anwendbar | Problem wurde mit Hilfe der KI gelöst, den Merge haben wir selbst durchgeführt. |
| Sprint 1: 07.12.2026 | Akzeptanzkriterien schreiben | Bitte um Akzeptanzkriterien für alle User Stories | Fertige Kriterien für US01 bis US21 | Die Kriterien für alle User Stories, die wir ins Product Backlog aufgenommen haben | Zu aufwendige Kriterien, die zu viel Zeit gekostet hätten. | Die Kriterien wurden mit KI geschrieben. Wir haben sie geprüft und mit unserem Projektstand abgeglichen. Ob eine Story erledigt ist, haben wir selbst im Review entschieden. |

---

## 8. Abschlussreflexion

- **Was haben wir über agile Softwareentwicklung gelernt?** 
- **Was würden wir im nächsten Scrum-Projekt anders machen?** 
- **Welche Best Practice nehmen wir mit?**
- **Wo hat KI geholfen und wo waren ihre Grenzen?**

---

## 9. Nachweise und eigene Erweiterungen

**Erwartete Nachweise, die nicht direkt im Portfolio stehen**

| Nachweis | Link oder Ablageort |
|---|---|
| Scrum Board | https://github.com/users/stokicteodora/projects/22/views/1 |
| Definition of Done | In diesem Repository |
| Git-Repository | https://github.com/tomicnaima/Rezeptjournal |
