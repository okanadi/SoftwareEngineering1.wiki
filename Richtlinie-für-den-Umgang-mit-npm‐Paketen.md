# Richtlinie für den Umgang mit npm-Paketen

Diese Richtlinie definiert den Umgang mit npm im SmartBuilders-Projekt.  
Sie soll einen einheitlichen, sicheren und nachvollziehbaren Einsatz von Abhängigkeiten sicherstellen.

---

## 1. Allgemeine Grundsätze

- Im Frontend wird **ausschließlich npm** als Paketmanager verwendet.
- Das Projekt ist als `private` gekennzeichnet und wird **nicht** auf npm veröffentlicht.
- Änderungen an Abhängigkeiten (package.json / package-lock.json) erfolgen **nur über Pull Requests**.
- Die CI-Pipeline (GitHub Actions) prüft jede Änderung auf:
  - erfolgreiche Installation (`npm ci`)
  - Sicherheitslücken (`npm audit`)
  - Linting (Codequalität)
- Die Datei `package-lock.json` wird **nicht manuell** bearbeitet.

---

## 2. Technische Richtlinien für Pakete & Scripts

- **Paketnamen** sollen sprechend und konsistent sein, keine zufälligen, experimentellen Pakete.
- Die Datei `package.json` ist die zentrale Stelle für:
  - Projektinformationen (Name, Version, Lizenz)
  - Scripts (Build, Dev, Lint, Checks)
  - Abhängigkeiten (dependencies / devDependencies)
- Das `scripts`-Feld wird für standardisierte Aufgaben genutzt:
  - `dev` – Entwicklungsstart
  - `build` – Produktionsbuild
  - `lint` – Codequalität prüfen
  - `check` – Svelte/TypeScript-Checks
- Pakete, die nur in der Entwicklung benötigt werden (z. B. ESLint, Prettier, Svelte-Check), werden als **devDependencies** gepflegt.
- Große Frameworks oder Tools werden nur eingebunden, wenn ihr Nutzen klar ist (kein Overengineering).

---

## 3. Auswahl & Bewertung von Paketen

Bevor ein neues Paket installiert wird, muss es kurz bewertet werden.  
Folgende Kriterien sollen geprüft werden:

- **Lizenz**
  - Erlaubt sind insbesondere: **MIT, Apache-2.0, BSD, ISC**.
  - Kritische Lizenzen wie **GPL/AGPL** sollen vermieden werden.
- **Verbreitung & Aktivität**
  - Das Paket sollte eine erkennbare Nutzerbasis haben (Downloads, GitHub-Stars).
  - Letzte Commits/Veröffentlichungen idealerweise nicht älter als 12–18 Monate.
- **Maintainer & Stabilität**
  - Kein „One-Man-Projekt“, das seit Jahren nicht gepflegt wird, für sicherheitskritische Teile.
  - Offen gemeldete kritische Issues sollten überschaubar sein.
- **Funktionsumfang & Größe**
  - Kein schweres Framework für ein kleines Problem.
  - Wenn einfache Standardlösungen möglich sind, werden sie bevorzugt.
- **Projektpassung**
  - Das Paket muss zum Tech-Stack passen (SvelteKit, Vite, TypeScript, Tailwind).
  - Doppelte Funktionalität vermeiden (nicht 3 verschiedene HTTP-Libraries etc.).

Neue Pakete werden nur nach kurzer Team-Abstimmung (Issue, PR-Kommentar oder kurzer Hinweis im Meeting) eingebunden.

---

## 4. Sicherheitsrichtlinien und -praktiken

- **Integrität von Abhängigkeiten**
  - Pakete werden nur aus der offiziellen npm-Registry bezogen.
  - Bei unbekannten Paketen wird die GitHub-Seite geprüft (Maintainer, Issues, Commits).
- **Sicherheitsscans**
  - Die CI-Pipeline führt `npm audit --audit-level=high` aus.
  - PRs mit kritischen/high-Sicherheitslücken müssen bewertet und nach Möglichkeit bereinigt werden, bevor sie gemergt werden.
- **Versionssicherung**
  - Versionen werden über `package-lock.json` fixiert.
  - In CI wird bevorzugt `npm ci` statt `npm install` verwendet, um reproduzierbare Builds sicherzustellen.
- **Zugangsdaten**
  - API-Keys, Secrets und Zugangsdaten kommen **nicht** in `package.json` oder den Code.
  - Falls später relevant: Nutzung von Umgebungsvariablen oder GitHub Secrets.
- **Kontinuierliche Überwachung**
  - GitHub Dependabot oder ähnliche Mechanismen können genutzt werden, um veraltete oder gefährdete Abhängigkeiten zu melden.
  - Sicherheitsrelevante Hinweise sollen im Team besprochen werden.

---

## 5. Versionierung & Updates

- Es wird die **semantische Versionierung (SemVer)** respektiert (`major.minor.patch`).
- Unkontrollierte Massenupdates (z. B. „einfach npm update laufen lassen“) sind nicht erlaubt.
- Updates erfolgen gezielt:
  - für einzelne Pakete, wenn nötig (Bugfix, Security, neue Funktion)
  - mit anschließendem Test (`npm run build`, `npm run lint`, ggf. `npm run check`)
- Die **aktuellen Versionen** der genutzten Pakete sollen, soweit möglich, verwendet werden, solange:
  - keine Breaking Changes für das Projekt auftreten
  - die CI nach dem Update erfolgreich bleibt

---

## 6. CI-/CD-Integration

- Jede Änderung im Ordner `SmartBuilders/` löst den Workflow **„NPM Policy Check“** aus.
- Der Workflow stellt sicher:
  - Abhängigkeiten werden korrekt installiert (`npm ci`).
  - Sicherheitsanalyse (`npm audit`) läuft durch.
  - Linting sorgt für einheitliche Codequalität.
  - Die `package-lock.json` wird auf Änderungen geprüft (Hinweis im Log).
- Änderungen, die gegen diese Richtlinie verstoßen, sollen im Code-Review aktiv angesprochen und ggf. abgelehnt werden.

---
