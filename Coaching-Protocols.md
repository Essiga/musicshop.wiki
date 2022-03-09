## Coaching 09.03.2022

Scrummaster für Sprint 1 ist Fabian Dreher.\
Plan für erstes Coaching: Alle Dinge klären die für den 1. Sprint erforderlich sind.\
Domain model sollte im Idealfall vor dem 1. Sprint abgeschlossen werden und danach nichtmehr verändert werden.\

### Feedback zu bisherigen Arbeit
- Ci-Pipeline aufgesetzt\
Automatischer Build Prozess ist gut, kann/sollte erweitert werden mit automatischer Erstellung und Ausführung einer .jar\
An sich sollte die Pipeline funktionieren, muss jedoch nicht perfekt sein für unsere Anwendung

- Kunden- & Applikationsdatenbanken aufgesetzt, Kundendatenbank wurde mit Datensätzen befüllt\
- Projekt Struktur Diagramm erstellt, wie hängt was zusammen\
Gut als übersicht zu verwenden, Ausarbeitung beinhaltet alles was für das Projekt benötigt/implementiert werden muss
 
- Domain Model\
Song immer in einem Album (Singles) gut\
Label reicht als Attribut keine eigene Klasse\
Musikteil gut (länge des song nicht unbedingt notwendig, einzlne recordings müssen nicht unterschieden werden)\
Modelkomplezität ist ausreichend für unser projekt\
Warum 2 Preise (LineItem, MusicMedium)? Preis bei LineItem wurde entfernt\
Warum unterscheidung zwischen Account & Customer? Nicht jeder Kunde hat einen Account, bei Straßenkunden haben wir garkeine Kundendaten\
Kunden, Account bis nächstes Coaching durchbesprechen/überarbeiten!\
Optional Employee zur Invoice anhängen, damit nachvollziehbar ist welcher Mitarbeiter welchen Kauf getätigt hat - Wird nicht umgesetzt!\
Rolle des Employees als eigene Entity anlegen anstatt als Attribut, Rechte dann direkt an Rolle hängen\
Messaging/Tag teil passt gut - Kann optional auf Kunden erweiter werden

- Project Canvass\
Nicht besprochen

- Userstories\
Kundensuche optional, genauso wie Transaktionshistorie von Kunden - Steht jedoch in Produktvision? Wird umgesetzt!\
Kaufablauf: Employee sucht nach Musikstück -> in Warenkorb hinzugefügt -> Warenkorb kann gekauft werden -> Optional hinzufügen von Kunden -> Invoice erstellen

### Fragen
