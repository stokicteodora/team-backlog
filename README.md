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
| US01 Rezeptübersicht anzeigen | Must | 3 | [Ja/Nein] | Übersicht als Startseite |
| US02 Rezepte nach Kategorie sortieren | Should | 3 | [Ja/Nein] | Abhängig von US13 |
| US03 Rezepte suchen | Should | 2 | [Ja/Nein] | |
| US04 Neues Rezept hinzufügen | Must | 3 | [Ja/Nein] | Grundlage für US05–US13 |
| US05 Rezeptnamen eingeben | Must | 1 | [Ja/Nein] | |
| US06 Rezeptbild hinzufügen | Should | 3 | [Ja/Nein] | Aufwändig (Upload/Speicherung), in Sprint 1 umgesetzt |
| US07 Kochzeit erfassen | Must | 1 | [Ja/Nein] | |
| US08 Schwierigkeitsgrad wählen | Should | 2 | [Ja/Nein] | einfach / mittel / schwierig |
| US09 Portionenanzahl erfassen | Should | 1 | [Ja/Nein] | |
| US10 Rezeptbeschreibung schreiben | Should | 1 | [Ja/Nein] | |
| US11 Zutaten erfassen | Must | 3 | [Ja/Nein] | |
| US12 Zubereitungsschritte erfassen | Must | 3 | [Ja/Nein] | |
| US13 Rezept einer Kategorie zuordnen | Should | 2 | [Ja/Nein] | Voraussetzung für US02 |
| US14 Rezept bearbeiten | Must | 3 | [Ja/Nein] | |
| US15 Rezept löschen | Must | 2 | [Ja/Nein] | |
| US16 Löschen bestätigen | Should | 2 | [Ja/Nein] | Gehört zu US15 |
| US17 Rezeptdetails ansehen | Must | 2 | [Ja/Nein] | |
| US18 Registrierung | Should | 3 | [Ja/Nein] | |
| US19 Anmeldung mit E-Mail und Passwort | Should | 3 | [Ja/Nein] | Abhängig von US18 |
| US20 Passwort zurücksetzen | Could | 3 | [Ja/Nein] | |
| US21 Lieblingsrezepte markieren | Could | offen | [Ja/Nein] | Story Points noch zu schätzen |
---

## 4. Sprint-Dokumentation

### Sprint 1

| Punkt | Inhalt |
|---|---|
| Sprintziel | Ein Benutzer kann ein neues Rezept mit allen Grundangaben (Name, Bild, Kochzeit, Portionen, Beschreibung, Kategorie, Zutaten, Zubereitung) erstellen und in einer Rezeptübersicht sehen. |
| ausgewählte User Stories | US01, US04 (Teodora); US05, US06, US07 (Margarita); US09, US10, US13 (Naima); US11, US12 (Kaylee) |
| Review-Ergebnis |  |
| Retro-Erkenntnis |  |
| Verbesserungsmassnahme für Sprint 2 | |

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
