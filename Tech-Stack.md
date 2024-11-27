# Tech Stack
- Frontend: Intuitive Benutzeroberfläche für den Upload und Download von Dateien. Realisierung mit Vue.js
- Backend: Verarbeitung der hochgeladenen Dateien, Durchführung der Optimierungsprozesse, Verwaltung von Kundenkonten und Speicherung der Ergebnisse. Verwendung von Nuxt.js für die Entwicklung des Backends.
-	Cloud-Infrastruktur: Skalierbare Cloud-Lösung für die Datenspeicherung mit Google Firebase (Realtime Database)
- Programmiersprachen: Verwendung von JavaScript bei der Implentierung der Anwendung mit Vue.js und Nuxt.js
- Frameworks: Nutzung von Web-Frameworks wie Bootstrap für die schnelle Entwicklung der Benutzeroberfläche.

# Architektur Decision Records

### ADR 1: Wahl von Vue.js für das Frontend

- **Datum:** 27.11.2024
- **Status:** Final
- **Kontext:** Wir benötigen ein Framework, das eine intuitive, benutzerfreundliche Benutzeroberfläche ermöglicht, modular aufgebaut ist und eine schnelle Entwicklung erlaubt.
- **Entscheidung:** Wir verwenden Vue.js als Frontend-Framework.
- **Begründung:** Vue.js ist einfach zu erlernen, flexibel und wird von einer großen Community unterstützt. Es ermöglicht eine schnelle Entwicklung und bietet eine gute Performance für eine Webanwendung wie ShrinkIT.
- **Alternativen:**
- React: Ebenfalls stark, aber komplexer und eher für größere Projekte gedacht.
- Angular: Leistungsstark, aber überdimensioniert für die Anforderungen von ShrinkIT.
- **Konsequenzen:** Entwickler müssen mit Vue.js vertraut sein. Der Fokus auf Vue.js erleichtert die Integration mit Nuxt.js im Backend.

### ADR 2: Wahl von Nuxt.js für das Backend

- **Datum:** 27.11.2024
- **Status:** Final
- **Kontext:** Das Backend muss die hochgeladenen Dateien verarbeiten, die Optimierung durchführen und Kundenkonten verwalten. Eine enge Integration mit dem Frontend ist wichtig.
- **Entscheidung:** Wir verwenden Nuxt.js als Backend-Framework.
- **Begründung:** Nuxt.js basiert auf Vue.js und bietet serverseitiges Rendering (SSR) sowie eine einfache Integration von API-Endpunkten. Es ist flexibel und ermöglicht eine schnelle Entwicklung.
- **Alternativen:**
- Node.js mit Express: Mehr Kontrolle, aber höhere Komplexität und längere Entwicklungszeit.
- Django (Python): Stärker für datenintensive Anwendungen geeignet, aber weniger kompatibel mit einem Vue.js-Frontend.
- **Konsequenzen:** Die enge Integration mit Vue.js vereinfacht die Entwicklung, könnte aber bei einer späteren Änderung des Frontends zu Abhängigkeiten führen.

### ADR 3: Wahl von Firebase für die Cloud-Infrastruktur

- **Datum:** 27.11.2024
- **Status:** Final
- **Kontext:** Wir benötigen eine skalierbare, serverlose Lösung für die Speicherung von Benutzerdaten, Dateien und Optimierungsergebnissen.
- **Entscheidung:** Wir verwenden Google Firebase (Realtime Database).
- **Begründung:** Firebase bietet eine skalierbare, serverlose Architektur mit eingebauten Funktionen wie Authentifizierung und Datenbankverwaltung. Es lässt sich gut mit JavaScript und Nuxt.js integrieren.
- **Alternativen:**
- AWS S3 mit DynamoDB: Leistungsstark, aber komplexer einzurichten und zu warten.
- MongoDB Atlas: Gut für komplexere Datenmodelle, aber zusätzliche Infrastruktur erforderlich.
- **Konsequenzen:** Firebase ist einfach zu starten, aber die Kosten können bei steigender Nutzung schnell wachsen. Es besteht die Gefahr eines Vendor Lock-ins.

### ADR 4: Wahl von Bootstrap für das UI-Design

- **Datum:** 27.11.2024
- **Status:** Final
- **Kontext:** Wir benötigen ein Framework, das die schnelle Entwicklung einer responsiven und ansprechenden Benutzeroberfläche ermöglicht.
- **Entscheidung:** Wir verwenden Bootstrap für das UI-Design.
- **Begründung:** Bootstrap bietet vorgefertigte Komponenten und eine starke Community-Unterstützung, was die Entwicklungszeit verkürzt.
- **Alternativen:**
- Tailwind CSS: Flexibler, aber höhere Einstiegshürde und längere Implementationszeit.
- Material-UI: Attraktiv, aber komplexer und schwerer anzupassen.
- **Konsequenzen:** Die Anwendung könnte standardisiert wirken, wenn Bootstrap-Komponenten nicht angepasst werden. Langfristig könnte ein Wechsel zu einem individuelleren Framework nötig sein.