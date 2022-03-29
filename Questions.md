### Offene Fragen
- Braucht es einen Nachweis für Umtausch? (neue Rechnung) Oder einfach nur stock erhöhen?
- Müssen Benutzer in der Applikationsdatenbank abgespeichert werden? Oder genügt ldap?
- Email Adresse Stadelwieser für DevOps?
- Wie wird die aktuell eingeloggte Rolle gespeichert? Reicht es die Frontend Buttons auszublenden?
- Login Implementation ok wenn die Funktion im aktuellen Sprint noch nicht weiter benötigt wird?
- Soll ein Umtausch über die Invoicesearch (damit auch anonyme Invoices für den Umtausch genutzt werden können) möglich sein, oder reicht ein Umtausch über das Customerprofile?
- Müssen steuern bei der Rechnung extra aufgelistet werden?
- Feedback Returnscreen


### Beantwortete Fragen 
**Kundendatenbank Zugriff mittels JPA oder nur mit JDBC?**\
Empfehlung JDBC ist einfacher, Remote Interface für die Kundendatenbank erstellen

**Wie wird auf Server deployed bzw. wie kann lokal getestet werden?**\
Nicht viele Docker Kenntnisse, direkt auf VM aufsetzen. Es wird ausführbahre jar benötigt die dann automatisch gestartet wird.\
Optional Pipeline für Client einrichten welcher heruntergeladen werden kann.\
Da Interface und DTO bei Client und Server benötigt wird, bietet sich an eine shared pipeline an.

**Kann Swing anstatt JavaFX verwendet werden?**\
Swing darf verwendet werden, Oberfläche soll java basiert sein, alternative sei .jsp, auch awt kann verwendet werden. Keine direkte Vorgaben.

**Design inwiefern wichtig/benotet?**\
Wie es aussieht ist egal, es sollte benutzbar sein. Usability > Ausehen

**Genaue Aufgaben der unterschiedlichen Rollen?**\
Operator kann neue messages erstellen, ansonsten gleich. Rollen nur in Datenbank hinterlegt, keine administrative Benutzeroberfläche.

**Vorschlag für LDAP Server unter Linux?**\
Apache, wird jedoch erst in 2. Sprint benötigt.

**OpenAPI verwenden?**\
Ja, REST Schnittstellen Design/Aufbau wird noch im Detail im Unterricht besprochen.

**Welche Funktionen werden für die Rechnung benötigt? PDF,Email?**\
Die Rechnung muss nur erstellt werden in Sprint 1/2, diese muss nicht als PDF/Email exportiert werden können. Später einfach einen Menüpunkt in welchem alle Rechnungen nach Rechnungsnummer durchsucht werden können.

**Lagerbestand implementieren?**\
Produkte mit relevanten Mediums (CD,Vinyl) haben einen Lagerbestand. Falls dieser 0 dann sollte von Verkäufern eine Bestellung eingeleitet werden können. Hierbei wird später eine Message an Operator geschickt. Lagerbestand wird direkt über Datenbank 

**RMI Service tests?**\
Nein keine automatischen Tests notwendig, einfach lokal testen

**Macht es Sinn frontend functionality zu testen?**\
Nein.

**Ist es, vor dem Kauf, notwendig zu überprüfen ob die ausgewählte Anzahl noch im Lager ist?**\
Beim drücken auf den Buy Button muss nochmals überprüft werden ob die im Shopping Cart vorhandenen Produkte noch in der korrekten Stückzahl vorhanden sind. Wenn nicht Fehlermeldung anzeigen.

**Wann wird der Stock aktualisiert?**\
In dem Moment wenn auf Buy gedrückt wurde.

**Soll bei der Product-Overview berücksichtigt werden, ob die quantity höher sein darf als wie der Lagerbestand?**\
Ja.