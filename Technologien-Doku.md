# Frontend: Svelte & SvelteKit
## Warum Svelte?
Svelte ist ein modernes Frontend-Framework, das sich grundlegend von Frameworks wie React oder Vue unterscheidet. Es verschiebt viel Logik vom Browser in den Build-Prozess: Statt eines Virtual DOM erzeugt Svelte optimierten, reinen JavaScript-Code, der direkt mit dem DOM interagiert.
Das führt zu:
## ✔ Höherer Performance
Kein Virtual DOM → keine diffing-Operationen zur Laufzeit
Kompilierter Output ist schlank und effizient
UI-Updates geschehen ohne zusätzlichen Overhead
## ✔ Sehr kleine Bundle-Größe
Da Svelte unnötigen Runtime-Code vermeidet, bleiben Bundles extrem kompakt
Resultat: sehr kurze Ladezeiten und ideale Bedingungen für leichte, performante Web-Apps
## ✔ Einfache Syntax & sauberer Code
HTML, CSS und JavaScript befinden sich strukturiert in einer einzelnen .svelte-Datei
Keine JSX-Komplexität, kein zusätzliches templating
Geringere Lernkurve → Teams steigen schneller ein
## ✔ Reaktivität ohne Zusatzlogik
Sveltes Reaktivitätssystem ist direkt in die Sprache integriert ($:-Statements, Stores)
Änderungen an Variablen führen automatisch zu UI-Updates
Keine Boilerplate, keine komplexen State-Management-Konstrukte nötig
## ✔ Kaum externe Abhängigkeiten
State-Management direkt integriert (Stores)
Animations- und Transition-System eingebaut
Sehr wenig „Framework-Ballast“ → stabilere, wartungsärmere Codebase
# Warum SvelteKit?
SvelteKit ist das offizielle Meta-Framework für Svelte und bietet alles, was man für moderne Full-Stack-Webanwendungen benötigt. Es erweitert Svelte sinnvoll um Routing, Server-Rendering und API-Funktionalität.
## ✔ Dateibasiertes Routing
Automatisch generierte Seiten basierend auf dem Dateisystem
Kein externes Router-Package nötig
Schnell, intuitiv, leicht erweiterbar
## ✔ Server-Side Rendering (SSR), Static Generation, SPA – frei kombinierbar
SvelteKit unterstützt SSR, SSG, CSR und Hybrid-Modelle
Optimal für SEO, Performance und flexible Deployment-Strategien
Endpoints ermöglichen serverseitige Logik ohne zusätzliche Backend-Frameworks
## ✔ Eingebaute API-Funktionen
Endpoints können als REST-Endpunkte oder serverseitige Actions genutzt werden
Direkt im Projekt integriert, ohne separate Server-Setups
Perfekt für kleine bis mittelgroße Backends
## ✔ Automatisches Code-Splitting & Prefetching
SvelteKit splittet Code optimal zur Build-Zeit
Prefetching sorgt für nahezu sofortige Navigation zwischen Seiten
Performance standardmäßig auf einem sehr hohen Niveau
## ✔ Erstklassige DX (Developer Experience)
Vite als Build-Tool → ultraschneller Dev-Server
Hot Module Reloading (HMR)
Flexibles Adapter-System für jede Hosting-Umgebung (Node, Serverless, Cloudflare, Static Hosting usw.)

# Vergleich mit anderen Frameworks
## React
Verwendet JSX → zusätzlicher Lernaufwand
Virtual DOM → mehr JavaScript zur Laufzeit
Oft nötig: externe Libraries wie React Router, Redux, Zustand, TanStack Query usw.
Mehr Setup, mehr Boilerplate
## Vue
Ebenfalls reaktiv, aber komplexer und umfangreicher als Svelte
Größere Runtime
Vielfältiges Ökosystem, aber dadurch auch mehr Abhängigkeiten
Single-File Components ähneln Svelte, aber mit mehr Framework-Overhead
# Svelte / SvelteKit
Kleiner, schneller, weniger Abhängigkeiten, weniger Overhead
Fokus auf Einfachheit und Performance
Ideal für Projekte, die schnell sein und schnell bleiben sollen
SvelteKit deckt Routing, SSR und API out-of-the-box ab – ohne externe Tools
Fazit
Svelte + SvelteKit bieten ein modernes, hocheffizientes Frontend-Ökosystem, das sich ideal für performante Web-Apps eignet. Die Kombination aus kompiliertem Output, nativer Reaktivität, minimalem Overhead und integrierten Full-Stack-Features macht es zu einer der leichtgewichtigsten und zugleich leistungsfähigsten Lösungen im aktuellen JavaScript-Ökosystem.

# ✅ Warum SvelteKit + Go sinnvoll ist
SvelteKit als "Frontend-App + Routing-Framework"

## SvelteKit bietet dir:
- Dateibasiertes Routing <br>
- SSR (Server-Side Rendering) falls du es brauchst
- Prefetching / Navigationslogik
- Form-Handling
- Adapter zum Bauen statischer Seiten oder hybrider Apps
- Keine Config-Hölle → „batteries included“
## Du nutzt dann Go für:
- API (REST / GraphQL)
- Auth
- Datenbank
- Business-Logik
### Frontend und Backend sind sauber getrennt.


# backend-möglichkeiten: Vergleich Python vs. Go

## Python (mit FastAPI):
dynamische Typisierung → sehr schneller Schreibfluss, aber Fehler (z.B. Typen) fallen oft erst zur Laufzeit auf
Interpreter-basiert → benötigt Python-Runtime, `venv` und viele Dateien auf dem Server
Framework-lastig → nutzt viele Decorators, Logik ist oft implizit
Deployment → Docker-Image ist größer (~150MB+), da OS + Python + Libraries enthalten sein müssen

## Go (Golang):
statische Typisierung → Compiler fängt Fehler ab, bevor das Programm startet (Quality Assurance)
Single Static Binary → kompiliert zu einer einzigen ausführbaren Datei
Standard Library → benötigt kein großes Framework, nutzt native `http.Handler` und Middleware
Deployment → Docker-Image ist winzig (~15MB), da nur das kompilierte Programm enthalten ist


# Datenbank: PostgreSQL (via Docker)
Relationale Integrität (RDBMS) → erzwingt saubere Verknüpfungen (Foreign Keys) zwischen Kunden und Projekten
ACID-Konformität → garantiert Datensicherheit auch bei Abstürzen (Transaktionssicherheit)
Infrastructure as Code → Nutzung des offiziellen Docker-Images garantiert identische Umgebung für alle Entwickler
Trennung der Schichten → Datenlogik (Tabellen, Relationen) ist sauber vom Anwendungscode getrennt


# Backend-Entscheidung: Golang
Beide Programmiersprachen erfüllen die Anforderungen an das Backend.
Wir entscheiden uns jedoch für **Go**, weil es **mehr Struktur bietet**:

1. **Sicherheit & Stabilität:** Die statische Typisierung erzwingt saubere Schnittstellen (DTOs) und verhindert Flüchtigkeitsfehler.
2. **Einfaches Deployment:** Wir liefern nur ein minimales Binary aus, was die Wartung drastisch vereinfacht.
3. **Explizitheit:** Der Verzicht auf Frameworks und macht den Kontrollfluss transparenter.