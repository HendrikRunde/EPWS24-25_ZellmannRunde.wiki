# User Flow Kunde

![User Flow Kunde neu](https://github.com/user-attachments/assets/86c12a7f-7925-4783-9b18-b2568c56ff65)



# User Flow Content Manager


![User Flow Content Manager](https://github.com/user-attachments/assets/b37f5dad-0eff-45cf-9b0d-975fa88371b7)



# Frühere Versionen


### User Flow Kunde

![User Flow Kunde](https://github.com/user-attachments/assets/f344ce52-5499-4ef7-b646-a4ee1bf977c2)

Titel: Erstellen eines personalisierten Links mit Dateioptimierungs-Vorgaben

Akteur: Admin

Beschreibung: Der Admin durchläuft mehrere Schritte im Dashboard, um individuelle Dateioptimierungsvorgaben zu erstellen und einen personalisierten Upload-Link für einen Kunden zu generieren.

Ablauf:

1.  Der Admin öffnet die Web-Anwendung und wird zur Startseite geleitet.	
2.  Der Admin gibt seine Zugangsdaten ein und meldet sich im System an.
3.  Nach erfolgreicher Anmeldung wird der Admin zum Admin-Dashboard weitergeleitet.
4.  Im Dashboard wählt der Admin den Kunden aus, für den ein personalisierter Link mit spezifischen Vorgaben erstellt werden soll.
5.  Der Admin legt die Vorgaben für die Dateioptimierung fest, darunter:
	•	Maximale Dateigröße
	•	Maximale Auflösung für Bild- oder Videodateien
	•	Komprimierungsgrad und spezifische Einstellungen für verschiedene Dateiformate
6.  Der Admin definiert das Upload-Guthaben für den Kunden, das die Anzahl der Dateien oder das maximale Datenvolumen begrenzt.
7.  Der Admin legt die Zeitspanne fest, in der der personalisierte Link aktiv und nutzbar sein soll.
8.  Der Admin speichert die festgelegten Vorgaben und Einstellungen, um die Konfiguration für diesen Kunden zu sichern.
9.  Nach dem Speichern generiert das System automatisch einen personalisierten Upload-Link, der alle festgelegten Parameter enthält. Der Admin stellt dem Kunden den Link übers Kunden Dashboard bereit.

Ergebnis:
Der Kunde erhält einen personalisierten Link mit den festgelegten Vorgaben zur Dateioptimierung und kann über diesen Link Dateien hochladen, die gemäß den Admin-Einstellungen optimiert werden.



# Use Case für Kunden

Titel: Upload und Download von optimierten Dateien

 Akteur: Kunde 

Beschreibung: Der Kunde erhält vom Admin einen personalisierten Link, über den er Dateien hochladen kann. Diese Dateien werden automatisch nach den Vorgaben des Admins optimiert und stehen anschließend zum Download bereit.

Ablauf:
1.  Der Kunde erhält einen personalisierten Link vom Admin und öffnet diesen in einem Browser.
2.  Nach dem Öffnen des Links wird der Kunde zur Startseite der Anwendung geleitet, wo eine kurze Anleitung angezeigt wird, die den Upload- und Optimierungsprozess erklärt.
3.  Der Kunde sieht den Upload-Bereich mit der Option, Dateien per Drag-and-Drop hinzuzufügen oder über eine Schaltfläche gezielt von seinem Gerät auszuwählen.
4.  Der Kunde zieht Dateien in den Upload-Bereich oder klickt auf „Dateien auswählen“
5.  Die Anwendung startet den Upload-Prozess automatisch. Währenddessen zeigt eine Fortschrittsanzeige den aktuellen Status des Uploads und der Optimierung an, damit der Kunde den Fortschritt nachvollziehen kann.
6.  Sobald der Upload abgeschlossen ist, beginnt die Anwendung mit der Optimierung der Dateien. Eine visuelle Anzeige weist den Kunden darauf hin, dass der Vorgang noch läuft
7.  Nach Abschluss der Optimierung erhält der Kunde eine Abschlussmeldung.
8.  Eine Download-Schaltfläche erscheint, über die der Kunde die optimierten Dateien direkt auf sein Gerät herunterladen kann.
9.  Falls das vom Admin festgelegte Guthabenlimit erreicht ist, wird der Kunde darüber informiert und erhält ggf. eine Nachricht, wie er weitere Uploads anfragen kann.

Ergebnis:
 Der Kunde erhält die optimierten Dateien, die er ohne weitere Anpassungen direkt in das CMS hochladen kann. Der gesamte Vorgang ist schnell und benutzerfreundlich und erfordert kein technisches Vorwissen.


# User Flow Account-Manager und Kunde

Account-Manager
1. Anmeldung im Adminbereich 
2. Definition der Vorgaben für Dateigröße/Auflösung
3. Auswahl des Kunden
4. Definition bzw. Prüfen des Guthabens für jeden einzelnen Kunden
5. Definition bzw. Prüfen des Gültigkeitszeitraumes personalisierter Links
6. Generierung des personalisierten Zugriffslinks
7. Änderungen speichern

Kunde
1. Anmeldung in der Anwendung
2. Dashboard-Übersicht

3a. erhält Information, ob noch genügend Guthaben vorhanden ist

3b. Exception: weitere Verkleinerung nicht möglich

4a. Hochladen der gewünschten Mediendatei

4b. Möglichkeit Vorgang abzubrechen

5. Visuelle Bestätigung und Erhalten des fertigen Ergebnisses als Download

