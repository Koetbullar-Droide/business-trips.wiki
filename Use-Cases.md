# Use Case 1: Mitarbeiter kann verschiedene Trips sehen und welche erstellen
### Beschreibung:
Mitarbeiter sollen in der Lage sein, eine Liste aller vorhandenen Geschäftsreisen (Trips) zu sehen und neue Geschäftsreisen zu erstellen.

### Akteure:

Mitarbeiter
### Vorbedingungen:

Der Mitarbeiter muss eingeloggt sein.
### Schritte:

Der Mitarbeiter navigiert zur „Trips“-Seite.
Das System zeigt eine Liste aller vorhandenen Geschäftsreisen.
Der Mitarbeiter klickt auf „Neuen Trip erstellen“.
Das System zeigt ein Formular zur Eingabe der Reisedaten (z.B. Titel, Zielort, Datum, Dauer).
Der Mitarbeiter füllt das Formular aus und klickt auf „Speichern“.
Das System speichert die neuen Reisedaten im JSON-Server und aktualisiert die Liste der Reisen.
### Nachbedingungen:

Die neue Geschäftsreise wird in der Liste angezeigt und ist für alle Mitarbeiter sichtbar.
### Alternative Abläufe:

Der Mitarbeiter verlässt die Seite, ohne das Formular abzusenden. Die Reise wird nicht erstellt.
Gerne! Hier ist der Use Case für die angegebene Funktion:

---

#Use Case 2: Mitarbeiter kann Details eines Trips einsehen

###Beschreibung:
Ein Mitarbeiter soll die Möglichkeit haben, auf die Details eines Trips zu klicken und zu einer eigenen URL für diesen Trip geleitet zu werden, wo er die genauen Details des Trips sehen kann.

###Akteure:
Mitarbeiter

###Vorbedingungen:
- Der Mitarbeiter muss eingeloggt sein.
- Der Mitarbeiter muss mindestens eine Geschäftsreise erstellt haben oder zu einer Geschäftsreise hinzugefügt worden sein.

###Schritte:
1. Der Mitarbeiter navigiert zur Übersicht der bestehenden Trips.
2. Das System zeigt eine Liste aller verfügbaren Trips an.
3. Der Mitarbeiter klickt auf einen Trip in der Liste.
4. Das System leitet den Mitarbeiter zu einer eigenen URL für diesen Trip weiter.
5. Das System zeigt die Detailansicht des ausgewählten Trips an, einschließlich aller relevanten Informationen wie Datum, Ort, Zweck der Reise, und eine Liste der hinzugefügten Mitarbeiter.

###Nachbedingungen:
- Der Mitarbeiter befindet sich auf der URL des ausgewählten Trips und sieht die detaillierten Informationen zu diesem Trip.

###Alternative Abläufe:
- Der Mitarbeiter entscheidet sich, keinen Trip auszuwählen, und kehrt zur Übersicht der Trips zurück.

---

Dieser Use Case beschreibt, wie ein Mitarbeiter die Details eines spezifischen Trips einsehen kann, indem er auf einen Eintrag in der Liste der verfügbaren Trips klickt.
# Use Case 3: Mitarbeiter kann bei den Trips ein Budget festsetzen und das Budget in verschiedene Kategorien unterteilen
### Beschreibung:
Ein Mitarbeiter soll für eine Geschäftsreise ein Gesamtbudget festlegen und dieses Budget in verschiedene Kategorien (z.B. Essen, Unterkunft) unterteilen können.

### Akteure:

Mitarbeiter
### Vorbedingungen:

Der Mitarbeiter muss eingeloggt sein.
Der Mitarbeiter muss mindestens eine Geschäftsreise erstellt haben.
Schritte:

Der Mitarbeiter navigiert zur Detailansicht eines bestehenden Trips.
Das System zeigt die Details des Trips an, einschließlich des aktuellen Budgets.
Der Mitarbeiter klickt auf „Budget festlegen“.
Das System zeigt ein Formular zur Eingabe des Gesamtbudgets und der Budgets für verschiedene Kategorien.
Der Mitarbeiter füllt das Formular aus (z.B. Gesamtbudget: 2000€, Essen: 500€, Unterkunft: 1000€, Transport: 500€) und klickt auf „Speichern“.
Das System speichert das Budget und die Kategorien im JSON-Server und aktualisiert die Budgetanzeige des Trips.
### Nachbedingungen:

Das Budget und die Kategorien werden in den Trip-Details angezeigt und sind für alle Mitarbeiter sichtbar.
Alternative Abläufe:

Der Mitarbeiter verlässt die Seite, ohne das Formular abzusenden. Das Budget wird nicht geändert.