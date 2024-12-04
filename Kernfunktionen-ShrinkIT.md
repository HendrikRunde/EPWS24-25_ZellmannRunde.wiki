# Funktionen ShrinkIT

## Wird:

- Das System wird personalisierte Optimierungslinks bereitstellen, die zeitlich begrenzt sind und eine automatische Weiterleitung zur Upload-Seite ermöglichen.
- Das System wird den Datei-Upload von Bildern, Videos und Audioformaten über Drag & Drop oder Dateiauswahl ermöglichen.
- Das System wird die hochgeladenen Dateien optimieren, indem es sie gemäß vorgegebenen Parametern wie Größe, Auflösung und Qualität anpasst, und den Fortschritt anzeigt.
- Das System wird die optimierten Dateien zum Download bereitstellen und dem Nutzer Informationen zur Dateigröße vor und nach der Optimierung anzeigen.
- Das System wird dem Content Manager ermöglichen, personalisierte Links mit spezifischen Optimierungsparametern und Upload-Limits zu erstellen.
- Das System wird eine Benutzerverwaltung anbieten, mit der Kundenkonten erstellt, bearbeitet und gelöscht werden können.
- Das System wird ein Admin-Dashboard bereitstellen, das eine intuitive und übersichtliche Navigation für die Verwaltung aller Funktionen bietet.

## Soll:

- Das System soll das Upload-Limit prüfen und den Nutzer informieren, wenn das Maximum erreicht ist, mit der Option, den Content Manager zu kontaktieren.
- Das System soll Fehlermeldungen bei technischen Problemen wie ungültigen Links oder abgelaufenem Guthaben anzeigen und Lösungsvorschläge anbieten.
- Das System soll Monitoring- und Statistikfunktionen bereitstellen, um dem Content Manager Einblicke in die Nutzung von Links, hochgeladene Dateien und verbleibendes Guthaben zu geben.
- Das System soll die Bearbeitung und Anpassung von Links ermöglichen, indem Upload-Limits, Gültigkeitszeiträume oder Optimierungsparameter aktualisiert werden können.

## Kann:

- Das System könnte ermöglichen, dass personalisierte Links mehrfach genutzt werden, wenn dies durch verbleibendes Guthaben und den Gültigkeitszeitraum gedeckt ist.
- Das System könnte Sicherheitsmaßnahmen wie die Verschlüsselung hochgeladener und optimierter Dateien sowie Zugangskontrollen für berechtigte Benutzer integrieren.
- Das System könnte Fehlerbehandlungs- und Supportfunktionen für den Content Manager bereitstellen, um bei Kundenanfragen oder Problemen schnell reagieren zu können.




# Kernfunktionen: Nutzer/Kundenseite (Service Nutzer)

**1. Personalisierter Optimierungslink**

- Zugriff über einen individuellen, zeitlich begrenzten Link.
- Automatische Weiterleitung zur Upload-Seite bei gültigem Link.

**2. Datei-Upload**

- Möglichkeit, Dateien per Drag & Drop oder Dateiauswahl hochzuladen.
- Unterstützung gängiger Medienformate (z. B. Bilder: JPEG, PNG; Videos: MP4, MOV; Audio: MP3, WAV).

**3. Prüfung des Upload-Limits**

- Überprüfung, ob das Upload-Maximum oder verbleibendes Guthaben erreicht ist.
- Fehlermeldung bei Überschreitung mit Hinweis, den Content Manager zu kontaktieren.

**4. Optimierungsprozess starten**

- Automatische Anpassung der Mediendateien gemäß vorgegebenen Parametern.
- Fortschrittsanzeige während der Optimierung.


**5. Download der optimierten Dateien**

- Möglichkeit, optimierte Dateien einzeln oder gesammelt herunterzuladen.
- Anzeige von Dateiinformationen (z. B. ursprüngliche Größe vs. optimierte Größe, Speicherplatzeinsparung).

**6. Fehlermeldungen und Hinweise**

- Klare Meldungen bei technischen Problemen (z. B. ungültiger Link, abgelaufenes Guthaben).
- Anleitungen zur Fehlerbehebung (z. B. neuen Link anfordern).

**7. Mehrfachnutzung des Links**

- Möglichkeit, weitere Dateien hochzuladen und zu optimieren (abhängig von Guthaben und Gültigkeitszeitraum).

# Kernfunktionen: Content Manager/Admin-Seite

**1. Benutzerverwaltung**

- Anlegen, Bearbeiten und Löschen von Kundenkonten.
- Verwaltung mehrerer Kunden über ein zentrales Dashboard.

**2. Erstellung personalisierter Links**

- Definition von Optimierungsparametern (z. B. Dateiformat, maximale Größe, gewünschte Auflösung).
- Festlegen von Upload-Limits und Gültigkeitszeiträumen.
- Generierung und Zuweisung von personalisierten Optimierungslinks an Kunden.

**3. Monitoring und Statistiken**

- Übersicht über aktive Links, hochgeladene Dateien und verbleibendes Guthaben.


**4. Bearbeitung und Anpassung von Links**

- Guthaben aktualisieren: Erhöhung oder Verringerung des Upload-Limits.
- Gültigkeit verlängern: Anpassung des Gültigkeitszeitraums nach Kundenanforderungen.
- Parameter ändern: Anpassung von Optimierungsvorgaben für bestehende Links.
- Reaktivierung oder Deaktivierung: Links vorzeitig deaktivieren oder erneut aktivieren.
	

**5. Fehlerbehandlung und Support**

- Unterstützung bei Kundenanfragen (z. B. abgelaufenes Guthaben, Probleme beim Upload).
	

**6. Sicherheit und Zugangskontrolle**

- Sicherstellung, dass nur berechtigte Benutzer Zugriff auf die Plattform haben.
- Verschlüsselung hochgeladener und optimierter Dateien, um Datenschutzvorgaben zu erfüllen.



**7. Admin-Dashboard**

- Übersichtlich gestaltete Oberfläche zur effizienten Verwaltung aller Funktionen.
- Intuitive Navigation und Workflows, um den administrativen Aufwand zu reduzieren.


# Kernfunktionen sortiert nach ihrer Priorität

## Kunden/ Nutzer Seite

**Höchste Priorität**

- Personalisierter Optimierungslink
- Datei-Upload
- Optimierungsprozess starten
- Download der optimierten Dateien

**Mittlere Priorität**

- Prüfung des Upload-Limits
- Fehlermeldungen und Hinweise

**Niedrige Priorität**

- Mehrfachnutzung des Links


## Content Manager Seite

**Höchste Priorität**

- Erstellung personalisierter Links
- Benutzerverwaltung
- Admin-Dashboard

**Mittlere Priorität**

- Monitoring und Statistiken
- Bearbeitung und Anpassung von Links

**Niedrige Priorität**

- Sicherheit und Zugangskontrolle
- Fehlerbehandlung und Support




