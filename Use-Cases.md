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
# Use Case 2: Mitarbeiter kann andere Mitarbeiter zu den Trips hinzufügen
### Beschreibung:
Ein Mitarbeiter soll die Möglichkeit haben, andere Mitarbeiter zu einer Geschäftsreise hinzuzufügen.

### Akteure:

Mitarbeiter
### Vorbedingungen:

Der Mitarbeiter muss eingeloggt sein.
Der Mitarbeiter muss mindestens eine Geschäftsreise erstellt haben.
### Schritte:

Der Mitarbeiter navigiert zur Detailansicht eines bestehenden Trips.
Das System zeigt die Details des Trips an, einschließlich einer Liste der bereits hinzugefügten Mitarbeiter.
Der Mitarbeiter klickt auf „Mitarbeiter hinzufügen“.
Das System zeigt eine Liste aller verfügbaren Mitarbeiter.
Der Mitarbeiter wählt einen oder mehrere Mitarbeiter aus und klickt auf „Hinzufügen“.
Das System aktualisiert die Mitarbeiterliste des Trips und speichert die Änderungen im JSON-Server.
### Nachbedingungen:

Die ausgewählten Mitarbeiter sind dem Trip hinzugefügt und werden in der Mitarbeiterliste des Trips angezeigt.
### Alternative Abläufe:

Der Mitarbeiter entscheidet sich, keinen Mitarbeiter hinzuzufügen, und kehrt zur Detailansicht des Trips zurück.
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