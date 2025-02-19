**ShrinkIT in 14 Schritten**

1. Content Manager meldet sich in seinem persönlichen Bereich an.

2. Er legt den Standardspeicherplatz pro Benutzer fest sowie die Qualitätsangaben der zu komprimierenden Mediendateien (separate Angabe pro Medientyp: Bilder, Videos, Audios). Alle von ihm erstellten Systeminformationen werden in der Datenbank abgespeichert.

3. Benutzer registrieren sich im System. Eingaben zu Vor- und Nachname, E-Mail, Beruf und Firma (optional) werden dafür benötigt. Es wird ein Datensatz innerhalb der Datenbank angelegt.

4. Content-Manager erhält Informationen zu möglichen Neuregistrierungen von Benutzern.

5. Jeder neue Benutzer fordert mit seiner Registrierung einen persönlichen Zugriffslink an, welcher vom Content-Manager erstellt und im nächsten Schritt per Mail an den Benutzer gesendet wird. Zugriffslinks besitzen eine Gültigkeitsdauer und können dementsprechend ablaufen.

6. Benutzer meldet sich mit dem personalisierten Link in der Anwendung an.

7. Dem Benutzer wird standardmäßig ein Speicherplatz zur Verfügung gestellt.

8. Benutzer wählt gewünschte Mediendateien per Drag & Drop bzw. durch Dateiauswahl zum Upload aus.

9. Ausgewählte Dateien werden automatisch hochgeladen und stehen zur Komprimierung bereit.

10. Ausgewählte Dateien können vor der Komprimierung beliebig oft entfernt, ausgetauscht bzw. hinzugefügt werden, solange es der Speicherplatz erlaubt.

11. Benutzer startet den Prozess und wird durch eine Fortschrittsanzeige über den Ablauf der Komprimierung informiert.

12. Der Prozess kann auch abgebrochen werden.

13. Nach Ablauf des Prozesses wird der Benutzer über die erfolgreiche Komprimierung informiert und sieht zudem sein verbleibendes Guthaben ein.

14. Fertig komprimierte Dateien werden automatisch heruntergeladen und sind mit einem Downloadlink zu jeder einzelnen Datei versehen.

### Komprimierungslogik im ShrinkIT-Projekt

**1. Überblick**

Die Komprimierungslogik von ShrinkIT wurde entwickelt, um Mediendateien (Bilder, Videos und Audio) effizient zu optimieren. Der Schwerpunkt liegt auf einer flexiblen Parameterübergabe, minimalem Qualitätsverlust, Unterstützung verschiedener Eingabeformate und einer konsistenten Ausgabe. Die Komprimierung erfolgt serverseitig nach dem Upload über generierte Links.

**2. Unterstützte Dateiformate**

2.1. Eingabeformate

    - Bilder: JPEG, PNG, WebP, BMP, TIFF
    - Videos: MP4, MOV, AVI, MKV, FLV, WMV, WebM
    - Audio: MP3, WAV, AAC, OGG

2.2. Ausgabeformate (nach Komprimierung)

    - Bilder: JPEG , PNG bleibt PNG 
    - Videos: Immer MP4 (für maximale Kompatibilität mit den meisten CMS und Browsern)
    - Audio: Immer MP3 (Breite Unterstützung und effiziente Komprimierung)

Entscheidung:

    MP4 und MP3 wurden als Ausgabeformate für Videos und Audio gewählt, da sie branchenweit unterstützt werden.
    Für Bilder wurden JPEG (hohe Kompatibilität) und PNG berücksichtigt.

**3. Komprimierungsparameter**

Die Komprimierung wird über spezifische Parameter gesteuert, die über die generierten Links übergeben werden. Diese Parameter bestimmen, wie stark die Datei reduziert wird, ohne die Qualität unverhältnismäßig zu beeinträchtigen.

3.1. Qualitätsparameter (quality)

Der quality-Parameter gibt an, wie stark eine Datei komprimiert wird. Er kann einen der drei Werte annehmen: low, medium oder high.
Bei low wird die Datei stark komprimiert, um die kleinstmögliche Dateigröße zu erreichen. Dies führt zu einem merkbaren Qualitätsverlust, eignet sich aber für Szenarien, in denen die Dateigröße wichtiger als die Qualität ist. Medium stellt einen ausgewogenen Kompromiss zwischen Qualität und Dateigröße her und wird standardmäßig verwendet, wenn kein Wert angegeben wird. High bedeutet minimale Komprimierung, um die bestmögliche Qualität zu erhalten, während die Dateigröße dennoch reduziert wird.
Dieser Parameter beeinflusst bei Bildern die Komprimierungsrate, bei Videos die Bitrate und bei Audio die Audioqualität.

3.2. Resize-Parameter (resize)

Der resize-Parameter ist optional und wird verwendet, um die Auflösung von Bildern und Videos zu ändern. Er wird im Format Breite x Höhe angegeben, zum Beispiel 1280x720. Wenn dieser Parameter gesetzt ist, werden die hochgeladenen Dateien auf die angegebene Größe skaliert. Fehlt er, bleibt die Originalauflösung der Datei erhalten. Dies ermöglicht den Nutzern, die Auflösung gezielt an Anforderungen (wie bestimmte CMS-Formate oder Webgrößen) anzupassen.

3.3. Gültigkeitsparameter (validity)

Der validity-Parameter bestimmt, wie lange der generierte Upload-Link gültig ist. Die Dauer wird als Zeitspanne angegeben und kann Tage (d), Stunden (h), Minuten (m) oder Sekunden (s) beinhalten. Beispiele:

    - 7d bedeutet, der Link ist für 7 Tage gültig.
    - 12h entspricht einer Gültigkeit von 12 Stunden.
    - 30m setzt eine Gültigkeit von 30 Minuten.

Wenn der Link nach der festgelegten Zeit abläuft, kann er nicht mehr für Uploads verwendet werden. Dieser Parameter ist verpflichtend, um sicherzustellen, dass Links nicht unbegrenzt gültig sind.

3.4. Maximale Uploads (maxUploads)

Der maxUploads-Parameter legt fest, wie viele Dateien über den generierten Link hochgeladen werden dürfen. Der Wert wird als ganze Zahl angegeben, beispielsweise 3 für maximal drei Uploads. Ist das Limit erreicht, können keine weiteren Dateien mehr hochgeladen werden. Dieser Parameter dient dazu, den Uploadprozess zu begrenzen und Missbrauch zu verhindern. Auch dieser Parameter ist zwingend erforderlich.

**4. Komprimierungsprozess**

4.1. Komprimierung von Bildern (über Sharp)

    Schritte:
        Datei wird eingelesen.
        Wenn resize vorhanden, wird die Bildgröße angepasst.
        Qualität wird basierend auf quality-Wert gesetzt.
        Bild wird im JPEG- oder PNG-Format gespeichert.

    Warum Sharp?
        Sehr schnell und speziell für Node.js optimiert
        Bietet verlustbehaftete und verlustfreie Komprimierung

4.2. Komprimierung von Videos (über Fluent-ffmpeg)

    Schritte:
        Eingabedatei wird validiert und geöffnet.
        Bitrate wird je nach quality-Parameter gesetzt.
        Falls resize vorhanden, wird das Video auf die Zielauflösung skaliert.
        Komprimiertes Video wird im MP4-Format ausgegeben.

    Warum Fluent-ffmpeg?
        Unterstützt eine Vielzahl von Videoformaten
        Bietet präzise Kontrolle über Bitraten und Auflösung
        Weit verbreitet und regelmäßig gewartet

4.3. Komprimierung von Audio (über Fluent-ffmpeg)

    Schritte:
        Eingabedatei wird geprüft und eingelesen.
        Bitrate wird basierend auf quality gesetzt.
        Audio wird ins MP3-Format konvertiert.

    Warum MP3 als Ausgabe?
        Höchste Kompatibilität für Webanwendungen
        Gute Balance zwischen Qualität und Dateigröße

**5. Entwurfsentscheidungen & Begründungen**

5.1. Warum Query-Parameter für die Komprimierung?

    Ermöglicht einfache Weitergabe von Einstellungen über Links.
    Reduziert Komplexität – keine zusätzlichen Sitzungen oder Tokens notwendig.
    Schnell in URL-Parsing implementierbar.

5.2. Warum bestimmte Eingabe- und Ausgabeformate?

    Eingabeformate decken die gängigsten Medienformate ab, um maximale Nutzerfreundlichkeit zu gewährleisten.
    Ausgabeformate (MP4, MP3, JPEG/PNG) sind kompatibel mit den meisten CMS und Webbrowsern.

5.3. Ressourcenoptimierung

    Bilder werden mit Sharp komprimiert, da es erheblich schneller als andere Bibliotheken ist.
    Videos & Audio verwenden Fluent-ffmpeg, da es flexible Transcodierung ermöglicht.

**6. Fazit**

Die aktuelle Komprimierungslogik im ShrinkIT-Projekt ist darauf ausgerichtet, ein Gleichgewicht zwischen Dateigröße und Qualität herzustellen. Unterstützt durch robuste Tools (Sharp, Fluent-ffmpeg) und flexible Parametersteuerung bietet sie eine vielseitige Lösung für die Dateikomprimierung in Webanwendungen.