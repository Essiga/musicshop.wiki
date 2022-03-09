### Offene Fragen
Welche Funktionen werden für die Rechnung benötigt? PDF,Email?\
Lagerbestand implementieren?\

### Beantwortete Fragen 
**Kundendatenbank Zugriff mittels JPA oder nur mit JDBC?**\
Empfehlung JDBC ist einfacher, Remote Interface für die Kundendatenbank erstellen

**Wie wird auf Server deployed bzw. wie kann lokal getestet werden?**\
Nicht viele Docker Kentnisse, direkt auf VM aufsetzen. Es wird ausführbahre jar benötigt die dann automatisch gestartet wird.\
Optional Pipeline für Client einrichten welcher heruntergeladen werden kann.\
Da Interface und DTO bei Client und Server benötigt wird, bietet sich an eine shared pipeline an.

**Kann Swing anstatt JavaFX verwendet werden?**\
Swing darf verwendet werden, Oberfläche soll java basiert sein, alternative sei .jsp, auch awt kann verwendet werden. Keine direkte Vorgaben.

**Design inwiefern wichtig/benotet?**\
Wie es aussieht ist egal, es sollte benutzbar sein. Usability > Ausehen

**Genaue Aufgaben der unterschiedlichen Rollen?**\
Operator kann neue messages erstellen, ansonsten gleich. Rollen nur in Datenbank hinterlegt, keine administrative Benutzeroberfläche

**Vorschlag für LDAP Server unter Linux?**\
Apache, wird jedoch erst in 2. Sprint benötigt

**OpenAPI verwenden?**\
Ja, REST Schnittstellen Design/Aufbau wird noch im Detail im Unterricht besprochen