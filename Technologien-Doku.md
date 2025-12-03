# frontend: Svelte + Vite
## Svelte:
kompiliert zu reinem JavaScript → kein Virtual DOM, höhere Performance 
kleine Bundle-Größe → schnelle Ladezeiten, optimal für leichtgewichtige Web-App
einfache Syntax (HTML, CSS, JS in einer Datei) → geringe Lernkurve, übersichtlicher Code
keine externen State-Management-Bibliotheken nötig → weniger Abhängigkeiten
reines Reaktivitätssystem integriert → sofortige UI-Aktualisierung ohne Zusatzcode
## Vite:
modernes Build-Tool mit sehr schneller Entwicklungsumgebung
nutzt ES-Modules → kein aufwendiges Bundling im Dev-Modus
Hot Module Replacement (HMR) → Änderungen sofort sichtbar
einfacher und schneller als ältere Tools wie Webpack
## Andere Frameworks:
React: benötigt JSX, mehr Setup & externe Libraries (z. B. Router, Redux)
Vue: ebenfalls reaktiv, aber umfangreicher, mehr Abhängigkeiten
Svelte: deutlich leichter, schneller, weniger Overhead
## Fazit:
Ideal für kleine bis mittlere, performante Web-Apps
Wartungsarm, schnell aufgesetzt, minimalistisch und effizient


# backend-möglichkeiten: Vergleich Python vs. Go

## Python (mit FastAPI):
dynamische Typisierung → sehr schneller Schreibfluss, aber Fehler (z.B. Typen) fallen oft erst zur Laufzeit auf
Interpreter-basiert → benötigt Python-Runtime, `venv` und viele Dateien auf dem Server
Framework-lastig ("Magie") → nutzt viele Decorators, Logik ist oft implizit
Deployment → Docker-Image ist größer (~150MB+), da OS + Python + Libraries enthalten sein müssen

## Go (Golang):
statische Typisierung → Compiler fängt Fehler ab, bevor das Programm startet (Quality Assurance)
Single Static Binary → kompiliert zu einer einzigen ausführbaren Datei (keine "Dependency Hell")
Standard Library → benötigt kein großes Framework, nutzt native `http.Handler` und Middleware
Deployment → Docker-Image ist winzig (~15MB), da nur das kompilierte Programm enthalten ist


# database: PostgreSQL (via Docker)
Relationale Integrität (RDBMS) → erzwingt saubere Verknüpfungen (Foreign Keys) zwischen Kunden und Projekten
ACID-Konformität → garantiert Datensicherheit auch bei Abstürzen (Transaktionssicherheit)
Infrastructure as Code → Nutzung des offiziellen Docker-Images garantiert identische Umgebung für alle Entwickler
Trennung der Schichten → Datenlogik (Tabellen, Relationen) ist sauber vom Anwendungscode getrennt


# backend-entscheidung: Golang
Beide Programmiersprachen erfüllen die Anforderungen an das Backend.
Wir entscheiden uns jedoch für **Go**, weil es **mehr Struktur bietet**:

1. **Sicherheit & Stabilität:** Die statische Typisierung erzwingt saubere Schnittstellen (DTOs) und verhindert Flüchtigkeitsfehler.
2. **Einfaches Deployment:** Dank "Multistage Builds" liefern wir nur ein minimales Binary aus, was die Wartung drastisch vereinfacht.
3. **Explizitheit:** Der Verzicht auf "Framework-Magie" macht den Kontrollfluss (z.B. Security-Checks in der Middleware) transparenter.