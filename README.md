# Lokale Intranet- & IT-Tool-Umgebung (`wp-int-SchieSenthal`)

Lokale, containerisierte Entwicklungs- und Integrationsplattform für die interne IT-Abteilung auf Basis von **Docker** und **Docker Compose** – bestehend aus **WordPress**, **MariaDB**, **phpMyAdmin**, einem internen **Wiki (Wiki.js)** und dem Monitoring-System **Grafana**.

## Motivation

In der Vergangenheit kam es wiederholt zu Ausfällen im produktiven Intranet, da Entwicklungsarbeiten, Theme-/Plugin-Anpassungen und Konfigurationsänderungen direkt am Produktivsystem durchgeführt wurden.  
Mit dieser Docker-Compose-Umgebung erhält die interne IT-Abteilung eine reproduzierbare, isolierte lokale Plattform, um neben dem WordPress-Intranet auch zusätzliche interne Werkzeuge (**Wissensdatenbank** und **Monitoring**) parallel und unabhängig voneinander zu testen.

---

## Services & Architektur

Alle fünf Container laufen im gemeinsamen Compose-Standardnetzwerk (`wp-int-schiesenthal_default`) und können sich intern über ihre Servicenamen (`db`, `wordpress`, `phpmyadmin`, `wiki`, `grafana`) erreichen. `wiki` und `grafana` laufen vollständig unabhängig von `wordpress`, `phpmyadmin` und `db`.

| Service | Image | Container-Port | Host-URL | Persistenz / Sync | Abhängigkeit |
| --- | --- | --- | --- | --- | --- |
| **`wordpress`** | `wordpress:6.7-php8.3-apache` | `80` | [http://localhost:8080](http://localhost:8080) | Bind-Mount `./wordpress/wp-content:/var/www/html/wp-content` | Startet erst, wenn `db` **healthy** ist |
| **`db`** | `mariadb:11.4` | `3306` | *(nur intern im Docker-Netzwerk)* | Named Volume `db_data:/var/lib/mysql` | Healthcheck (`healthcheck.sh --connect --innodb_initialized`) |
| **`phpmyadmin`** | `phpmyadmin:5.2-apache` | `80` | [http://localhost:8081](http://localhost:8081) | – | Startet erst, wenn `db` **healthy** ist |
| **`wiki`** | `ghcr.io/requarks/wiki:2` | `3000` | [http://localhost:3000](http://localhost:3000) | Named Volume `wiki_data:/wiki/data` (SQLite) | Keine (läuft unabhängig) |
| **`grafana`** | `grafana/grafana:10.4.19` | `3000` | [http://localhost:3001](http://localhost:3001) | Named Volume `grafana_data:/var/lib/grafana` | Keine (läuft unabhängig) |

### Einsatzmöglichkeiten der neuen Tools in der IT-Abteilung

- **Internes Wiki (`Wiki.js`):** Zentrale Wissensdatenbank für IT-Runbooks, System- und Netzwerkdokumentationen, Onboarding-Leitfäden, Troubleshooting-Anleitungen sowie die Dokumentation von Änderungen am WordPress-Intranet.
- **Monitoring-System (`Grafana`):** Visualisierung und Überwachung von Infrastruktur-, Container- und Anwendungsmetriken (z. B. CPU-/RAM-Auslastung, Antwortzeiten des Intranets, Datenbank-Performance und Alerting in Kombination mit Datenquellen wie Prometheus oder Loki).

---

## Projektstruktur

```text
wp-int-SchieSenthal/
├─ docker-compose.yml
├─ .env.example
├─ .gitignore
├─ README.md
├─ KI_PROMPTS.md
├─ docs/
│  └─ screenshots/
│     ├─ .gitkeep
│     ├─ wordpress-setup.png
│     ├─ phpmyadmin-login.png
│     ├─ wiki-setup.png
│     └─ grafana-home.png
└─ wordpress/
   └─ wp-content/
      ├─ plugins/        # Eigene Plugins (.gitkeep für Versionierung)
      ├─ themes/         # Eigene Themes / Child-Themes (.gitkeep für Versionierung)
      └─ uploads/        # Lokale Medien (Inhalt per .gitignore ausgeschlossen, .gitkeep versioniert)
```

---

## Voraussetzungen

- **Docker Engine** / **Docker Desktop** (laufender Docker-Daemon)
- **Docker Compose** (v2 oder neuer, Befehl `docker compose`)
- **Git**

---

## Inbetriebnahme (Schnellstart)

### 1. Repository klonen

```bash
git clone https://github.com/fi41-finn/Docker-SchieSenthal.git
cd Docker-SchieSenthal
```

### 2. Lokale `.env`-Datei anlegen

Kopiere die Vorlage `.env.example` zu `.env` und vergib eigene lokale Passwörter:

**PowerShell (Windows):**
```powershell
Copy-Item .env.example .env
```

**Bash (Linux / macOS):**
```bash
cp .env.example .env
```

Öffne `.env` und ersetze mindestens die Platzhalter `MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD` sowie optional `GRAFANA_ADMIN_PASSWORD`.

> **Wichtig:** Die Datei `.env` ist in `.gitignore` eingetragen und darf **niemals** in Git eingecheckt oder gepusht werden.

### 3. Container starten

```bash
docker compose up -d
```

Status und Healthcheck aller Container prüfen:

```bash
docker compose ps
```

Sobald `db` den Status `healthy` erreicht, starten `wordpress` und `phpmyadmin` automatisch. `wiki` und `grafana` starten unabhängig davon sofort.

### 4. Dienste im Browser prüfen (URLs aller Tools)

Alle vier Web-Anwendungen sind gleichzeitig erreichbar:

- **WordPress:** [http://localhost:8080](http://localhost:8080)  
  WordPress-Installer bzw. lokales Intranet.
- **phpMyAdmin:** [http://localhost:8081](http://localhost:8081)  
  Login mit dem in `.env` hinterlegten Datenbankbenutzer (`MARIADB_USER` und `MARIADB_PASSWORD`).
- **Internes Wiki (Wiki.js):** [http://localhost:3000](http://localhost:3000)  
  Einrichtungsassistent (Administrator-Konto und Site-URL beim Erststart anlegen).
- **Monitoring (Grafana):** [http://localhost:3001](http://localhost:3001)  
  Standard-Login: Benutzer `admin`, Passwort `admin` (oder gemäß `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` in `.env`). Beim ersten Login bietet Grafana eine Passwortänderung an.

---

## Screenshots (Inbetriebnahme & Funktionstest)

### WordPress-Installer (`http://localhost:8080`)

![WordPress Setup-Screen](docs/screenshots/wordpress-setup.png)

### phpMyAdmin (`http://localhost:8081`)

![phpMyAdmin Login & Datenbankübersicht](docs/screenshots/phpmyadmin-login.png)

### Internes Wiki – Wiki.js (`http://localhost:3000`)

![Wiki.js Setup-Assistent im Browser](docs/screenshots/wiki-setup.png)

### Monitoring – Grafana (`http://localhost:3001`)

![Grafana Home-Dashboard nach erfolgreichem Login](docs/screenshots/grafana-home.png)

---

## Funktionstest (Ergebnisübersicht)

Nach dem Start mit `docker compose up -d` wurden alle Services geprüft:

| Prüfung | Ergebnis |
| --- | --- |
| **WordPress (`http://localhost:8080`)** | Erreichbar (HTTP 200), Weiterleitung zum Installer, Reload fehlerfrei |
| **phpMyAdmin (`http://localhost:8081`)** | Erreichbar (HTTP 200), Login-Maske lädt sauber, Reload fehlerfrei |
| **Wiki.js (`http://localhost:3000`)** | Erreichbar (HTTP 200), SQLite-Verbindung erfolgreich (`Wiki.js 2.5.317`), Setup-Formular & Reload fehlerfrei |
| **Grafana (`http://localhost:3001`)** | Erreichbar (HTTP 200), Login (`admin`/`admin`) erfolgreich, Dashboard lädt, Session bleibt nach Reload erhalten |
| **Container-Logs (`docker compose logs`)** | Keine Fehler in `db`, `wordpress`, `phpmyadmin`, `wiki` und `grafana` |
| **Gemeinsames Docker-Netzwerk** | Alle fünf Container befinden sich im Netzwerk `wp-int-schiesenthal_default` |

---

## Aufgetretene Konflikte & Probleme (Dokumentation)

Während der Erweiterung um Wiki.js und Grafana traten folgende technische Konflikte bzw. Besonderheiten auf:

### 1. Port-Konflikt auf Container-Port `3000` (Wiki.js vs. Grafana)
- **Problem:** Sowohl **Wiki.js** (`ghcr.io/requarks/wiki:2`) als auch **Grafana** (`grafana/grafana:10.4.19`) nutzen innerhalb des Containers standardmäßig Port `3000`. Würden beide Services unverändert auf Host-Port `3000` gemappt (`3000:3000`), schlägt der Start des zweiten Containers mit einem Port-Bindungsfehler (`Bind for 127.0.0.1:3000 failed: port is already allocated`) fehl.
- **Aktuelle Lösung:** Unterschiedliche Host-Ports in `docker-compose.yml` (`127.0.0.1:${WIKI_PORT:-3000}:3000` für `wiki` und `127.0.0.1:${GRAFANA_PORT:-3001}:3000` für `grafana`). Dadurch sind alle vier Anwendungen gleichzeitig erreichbar.
- **Ausblick:** Da mit jedem weiteren Tool zusätzliche Host-Ports gemerkt und verwaltet werden müssen (`8080`, `8081`, `3000`, `3001`), ist diese Port-Aufteilung nur eine Übergangslösung. Eine zentrale technische Lösung (z. B. ein **Reverse Proxy** mit einheitlichem Port `80`/`443` und sprechenden Pfaden/Subdomains) folgt in den nächsten Schritten.

### 2. Image-Tag `grafana/grafana:10` auf Docker Hub nicht vorhanden
- **Problem:** Der Start mit dem im Arbeitsauftrag genannten Major-Tag `grafana/grafana:10` schlug beim Image-Pull mit `failed to resolve reference "docker.io/grafana/grafana:10": not found` fehl. Grafana veröffentlicht auf Docker Hub keine reinen Major-Tags (`:10`), sondern vollständige SemVer-Tags (`10.x.y`).
- **Lösung:** Verwendung des offiziellen, gepinnten 10er-Releases `grafana/grafana:10.4.19`. Dies sorgt gleichzeitig für reproduzierbare Builds im gesamten Team.

### 3. Datenbank-Anforderung von Wiki.js (`ghcr.io/requarks/wiki:2`)
- **Problem:** Ohne explizite Datenbank-Umgebungsvariablen versucht Wiki.js beim Start standardmäßig eine Verbindung zu einem PostgreSQL-Server auf `localhost:5432` herzustellen und startet nicht.
- **Lösung:** Konfiguration von Wiki.js auf die integrierte SQLite-Datenbank (`DB_TYPE: sqlite`, `DB_FILEPATH: /wiki/data/wiki.sqlite`) mit eigenem Named Volume (`wiki_data:/wiki/data`). Dadurch läuft das Wiki stabil und komplett unabhängig von WordPress und der MariaDB-Instanz (`db`).

---

## Lokale Entwicklung & Persistenz

- **WordPress Plugins & Themes:** Durch den Bind-Mount `./wordpress/wp-content:/var/www/html/wp-content` stehen Änderungen an eigenen Plugins (`wordpress/wp-content/plugins/`) und Themes (`wordpress/wp-content/themes/`) sofort im Container zur Verfügung.
- **Datenbank- & Tool-Persistenz:**
  - `db_data` speichert die MariaDB-Datenbank von WordPress.
  - `wiki_data` speichert die SQLite-Datenbank und Inhalte von Wiki.js.
  - `grafana_data` speichert Dashboards, Datenquellen und Benutzer von Grafana.
- **Umgebung stoppen (Daten behalten):**
  ```bash
  docker compose down
  ```
- **Kompletter Reset inkl. aller Volumes (Achtung: löscht alle Daten in DB, Wiki und Grafana!):**
  ```bash
  docker compose down -v
  ```

---

## Sicherheitshinweise

- **Keine Passwörter in Git:** Zugangsdaten werden ausschließlich lokal in `.env` gepflegt und durch `.gitignore` geschützt.
- **Fail-Fast-Konfiguration:** Fehlende Pflichtvariablen in `.env` brechen den Start von MariaDB/WordPress mit einer klaren Fehlermeldung ab (`${VAR:?...}`).
- **Lokale Port-Bindung:** Alle vier Web-Oberflächen (`8080`, `8081`, `3000`, `3001`) sind explizit an `127.0.0.1` gebunden und nicht im lokalen Netzwerk exponiert.
- **Geschützte Datenbank:** Der MariaDB-Port `3306` ist nicht auf dem Host freigegeben, sondern nur intern über das Docker-Netzwerk erreichbar.
- **Kein Auto-Login in phpMyAdmin:** Die Anmeldung erfolgt bewusst interaktiv über den DB-Benutzer.

---

## Fehlerbehebung & Port-Konflikte

- **Host-Port bereits belegt (`8080`, `8081`, `3000` oder `3001`):**  
  Passe in deiner lokalen `.env` einfach `WP_PORT`, `PMA_PORT`, `WIKI_PORT` bzw. `GRAFANA_PORT` an (z. B. `WIKI_PORT=3010`, `GRAFANA_PORT=3011`) und starte neu mit `docker compose up -d`.
- **Container-Logs anzeigen (alle oder pro Service):**
  ```bash
  docker compose logs -f
  docker compose logs -f wiki grafana
  ```
- **Netzwerkzugehörigkeit prüfen:**
  ```bash
  docker network inspect wp-int-schiesenthal_default
  ```
- **Healthcheck-Status von `db` im Detail prüfen:**
  ```bash
  docker inspect --format '{{json .State.Health}}' $(docker compose ps -q db)
  ```

---

## Git-Workflow (Team `SchieSenthal`)

1. **Repository:** `wp-int-SchieSenthal` (`Docker-SchieSenthal` auf GitHub).
2. **Branch-Schutz für `main`:** Direkte Pushes auf `main` sind gesperrt; mindestens **1 Review** vor jedem Merge erforderlich.
3. **Collaborators:** Alle Teammitglieder sind als Collaborators im Repository hinzugefügt.
4. **Entwicklungsablauf:**
   - Änderungen auf einem Feature-Branch entwickeln (z. B. `feature/docker-setup`, `feature/wiki-grafana`).
   - Pull-Request gegen `main` erstellen und im Team reviewen.
   - Nach Freigabe in `main` mergen und optional mit einem Release-Tag versehen (z. B. `v0.2.0`).

---

## Dokumentation der KI-Zusammenarbeit

Die wichtigsten Prompts, Entscheidungen und KI-Empfehlungen zur Erstellung und Erweiterung der `docker-compose.yml` sind in [KI_PROMPTS.md](KI_PROMPTS.md) dokumentiert.
