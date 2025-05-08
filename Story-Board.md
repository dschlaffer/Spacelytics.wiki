# Story Board

Dieses Storyboard beschreibt die visuelle und funktionale Abfolge der geplanten Produktdemo mithilfe der wesentlichen User Flows für Mitarbeiter:innen und Admins.

---

## USERFLOW 1: Mitarbeiter – Login und Nutzung der Buchungsfunktionen

### Szene 1: Login
- **Bild**: Login-Screen mit Logo und Eingabefeldern.
- **Aktion**: Nutzer gibt seine Anmeldedaten ein.
- **System**: Leitet weiter zum Dashboard mit eingeschränktem Funktionsumfang (nur Mitarbeiter-Features).

---

### Szene 2: Tisch buchen
- **Bild**: Navigationsleiste zeigt „Tisch buchen“.
- **Aktion**: Nutzer klickt auf „Tisch buchen“, wählt Datum & Zeitslot.
- **Bild**: Kartenansicht oder Liste freier Tische.
- **Aktion**: Nutzer wählt einen Tisch aus und klickt „Buchen“.
- **System**: Buchung wird bestätigt, Erfolgsmeldung erscheint.

---

### Szene 3: Raum buchen
- **Bild**: Navigationsleiste zeigt „Raum buchen“.
- **Aktion**: Nutzer gibt Anzahl der Teilnehmer und Zeit an.
- **Bild**: Liste verfügbarer Räume mit Details (Kapazität, Ausstattung).
- **Aktion**: Nutzer wählt einen Raum und bucht ihn.
- **System**: Buchung wird bestätigt, beide Buchungen erscheinen in „Meine Buchungen“.

---

### Szene 4: Buchungen einsehen
- **Bild**: Seite „Meine Buchungen“ zeigt zwei Buchungen.
- **Funktion**: Nutzer kann Details einsehen oder Buchungen stornieren.

---

### Szene 5: Logout
- **Bild**: Profilmenü oben rechts.
- **Aktion**: Klick auf „Abmelden“.
- **System**: Leitet zurück zum Login-Screen.

---

## USERFLOW 2: Admin – Insights und Sensormanagement

### Szene 1: Login (Admin)
- **Bild**: Login-Screen.
- **Aktion**: Admin meldet sich mit Admin-Zugangsdaten an.
- **System**: Navigationsleiste zeigt zusätzlich „Insights“ und „Management“.

---

### Szene 2: Dashboard – Insights
- **Bild**: Übersichtsdashboard mit KPIs: Auslastung, Raumverteilung, Heatmap.
- **Funktion**: Zeiträume und Filter auswählbar.
- **Aktion**: Admin analysiert Auslastung der Woche.

---

### Szene 3: Sensorenübersicht
- **Bild**: Sensorliste mit Statusanzeigen (aktiv, offline, Fehler).
- **Funktion**: Klick auf einen Sensor zeigt Detailansicht.
- **Aktion**: Admin aktualisiert Sensoreinstellungen.

---

### Szene 4: Logout
- **Bild**: Profilmenü → „Abmelden“.
- **System**: Leitet zum Login-Screen zurück.
