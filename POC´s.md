# Unsere POC´s

**1. Prüfen, ob die Frameworks die Option einer Qualitätsanpassung bei der Verkleinerung anbieten**

**2. Prüfen, ob das System mehrere gleichzeitige Datei-Uploads stabil und performant verarbeitet**

**3. Prüfen, ob verschiedene Komprimierungsalgorithmen eine akzeptable Qualitätsstufe bei unterschiedlichen Dateiformaten (JPEG, PNG, MP3 und MP4) gewährleisten**

**4. Prüfen, ob Nutzer während des Upload- und Verarbeitungsprozesses durch Fortschrittsanzeigen und Rückmeldungen ausreichend informiert werden**

https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/pages/audio-komprimierung/readme.md
https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/pages/bild-komprimierung/readme.md
https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/pages/video-komprimierung/readme.md

**5. Prüfen, ob lesender und schreibender Zugriff auf Datenbank (Google Firebase) funktioniert**

https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/pages/zugriff-firebase/readme.md

** 6. Prüfen, ob der Content Manager einen eindeutigen Link erzeugen kann, der Parameter enthält, die an die Optimierungsseite übergeben und verarbeitet werden.

Alle Prüfungen sollen für alle Medientypen durchgeführt werden (JPEG, PNG, MP3, MP4)



# Durchführung aller POC´s
[POC für Bildkomprimierung (Frontend)](https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/pages/compress-images.vue)

[POC für Bildkomprimierung (API)](https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/server/api/compress-images.ts)

[POC für Videokomprimierung (Frontend)](https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/pages/compress-video.vue)

[POC für Videokomprimierung (API)](https://github.com/HendrikRunde/EPWS24-25_ZellmannRunde/blob/main/poc/src/server/api/compress-video.ts)

# 3. POC
Zuallererst wurde der **3. POC´s** geprüft und somit ob verschiedene Komprimierungsalgorithmen eine akzeptable Qualitätsstufe für die Dateiformate JPEG, PNG, und MP4 gewährleisten. Es wurden folgende Bibliotheken für typescript verwendet: 

* JPEG und PNG: sharp (https://www.npmjs.com/package/sharp)
* MP4: fluent-ffmpeg (https://www.npmjs.com/package/fluent-ffmpeg) befinden sich im Ordner POC

Zunächst wurden die JPEG- und PNG-Dateiformate mithilfe vorliegender Testdateien komprimiert (80%). Es kam zu folgenden Ergebnissen:
![18941_en_1](https://github.com/user-attachments/assets/fd9258cd-5a06-4252-bcb6-ecebd903fa15)
![cf992604690b75bb1233b1300_compressed](https://github.com/user-attachments/assets/97cf9314-5029-486c-bc69-86ea50afe685)
![compress-images](https://github.com/user-attachments/assets/625dbdb2-9ce4-47d3-b35e-5ec916a0f593)

![file_example_PNG_3MB](https://github.com/user-attachments/assets/486cb1d4-06a7-45d6-8c4f-11b65abd459d)
![4234b01caa7c029165bd2f500_compressed](https://github.com/user-attachments/assets/20967f58-f628-41e1-aea6-49783ebd043d)
![image](https://github.com/user-attachments/assets/e3d9a7be-a735-4e61-9182-8e33b9e6cf0e)

![compress-video](https://github.com/user-attachments/assets/c2b26c10-b447-41b7-a903-8b8f68270b3f)

Alle Fail- bzw. Fallback-Kriterien konnten mit der Durchführung und den anschließenden Ergebnissen ausgeschlossen werden.

# 1. POC
Als nächstes wurde der **1. POC** geprüft. Dabei wurde die Option einer Qualitätsanpassung durch verwendete Framework getestet. Erneut wurde bei Bilddateien mit einer Qualitätsrate von 80% gearbeitet. Bei Videodateien gibt es sowohl die Option die Qualität der Komprimierung als auch die Qualität anhand der Geschwindigkeit des Komprimierungsvorgangs zu bestimmen (ultrafast, superfast, veryfast, faster, fast, medium, slow, slower, veryslow). Die Ergebnisse befinden sich auch hier im Ordner POC. Fail- und Fallback-Kriterien konnten erneut ausgeschlossen werden.

# 2. und 4. POC
Des Weiteren wurden der **2. und 4. POC** geprüft. Hierbei soll das System mehrere Datei-Uploads gleichzeitig stabil und performant verarbeiten. Durch den 4. POC ist auch eine Fortschrittsanzeige über jeden einzelnen Upload inkludiert. Die Ergbnisse werden in den folgenden Bildern deutlich:

![compress-images-muptiple-upload](https://github.com/user-attachments/assets/b7bb3899-da0e-4a82-98ba-9b58f5e78fa6)


4. POC

![compress-images-muptiple-upload-progress](https://github.com/user-attachments/assets/7e1de86b-4163-41c1-a08d-b6afe275ef78)

Auch hier konnten alle Fail- als auch Fallback-Kriterien ausgeschlossen werden.

# 5. POC
Im 5. POC wurde nun getestet, ob Daten aus unserer Datenbank gelesen und in diese geschrieben werden können. Dabei wurde bei Google Firebase ein Projekt (shrinkIT) erstellt, um diese Realtime Datenbank nutzen zu können. Über ein Nuxt-Projekt wurde dann eine Verbindung zur Datenbank hergestellt und daraufhin eine Seite angelegt über die es möglich ist Daten in die Datenbank zu schreiben. Was genau in die Datenbank geschrieben wird, lässt sich innerhalb der Firebase Console beobachten. Der Beispieltext "Persona Anna Müller" wird ausgelesen, auf der Seite dargestellt und stimmt mit dem Text in der Firebase Console überein.

![image](https://github.com/user-attachments/assets/b13cc298-214e-4f29-a6a0-d5609d8ac7d6)
![image](https://github.com/user-attachments/assets/2ae6e3fa-3da0-4932-a38c-ddfe96cca4b2)

# 6. POC

Im 6. POC wurde getestet, ob der Content Manager einen eindeutigen Link erzeugen kann, in dem er Parameter festlegen kann. Dieser Link soll auf die Optimierungsseite führen, welche die übergebenen Parameter entgegen nimmt und verarbeitet. Auf dem ersten Bild ist zu erkennen das der Content Manager einen Link mit den vorläufigen Parametern Max Uploads, Validity(Gültigkeit) und Quality festlegen kann.

![Bildschirmfoto 2025-01-17 um 06 40 38](https://github.com/user-attachments/assets/8af4b9ad-7174-4c51-8a89-b16c82b759fa)

Auf dem zweiten Bild sieht man die durch generierten Link erreichte Optimierungsseite, welche auf Grundlage der übergebenen Parameter erzeugt wird. Die Optimierungsseite zeigt die verfügbaren Uploads und zeigt Kaufgrundlage des Gültigkeitszeitraums entweder die Optimierungsseite oder eine Fehlermeldung das der Link abgelaufen ist.

![Bildschirmfoto 2025-01-17 um 06 41 54](https://github.com/user-attachments/assets/bd9189d9-a688-4022-84b4-ec1c48b41dce)


