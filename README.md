# Lokale WordPress-Entwicklungsumgebung (`wp-int-SchieSenthal`)

Lokale, containerisierte Entwicklungs- und Integrationsplattform für das firmeneigene WordPress-Intranet auf Basis von **Docker** und **Docker Compose**.

## Motivation

In der Vergangenheit kam es wiederholt zu Ausfällen im produktiven Intranet, da Entwicklungsarbeiten, Theme-/Plugin-Anpassungen und Konfigurationsänderungen direkt am Produktivsystem durchgeführt wurden.  
Mit dieser Docker-Compose-Umgebung erhält die interne IT-Abteilung eine reproduzierbare, isolierte lokale Plattform mit **WordPress**, **MariaDB** und **phpMyAdmin**, auf der Änderungen sicher entwickelt und getestet werden können.

---

## Services & Architektur

Alle Services laufen im gemeinsamen Compose-Standardnetzwerk und kommunizieren intern über ihre Servicenamen (`db:3306`).

| Service | Image | Host-URL | Persistenz / Sync | Abhängigkeit |
| --- | --- | --- | --- | --- |
| **`wordpress`** | `wordpress:6.7-php8.3-apache` | `http://localhost:8080` | Bind-Mount `./wordpress/wp-content:/var/www/html/wp-content` | Startet erst, wenn `db` **healthy** ist |
| **`db`** | `mariadb:11.4` | *(nur intern im Docker-Netzwerk)* | Named Volume `db_data:/var/lib/mysql` | Healthcheck (`healthcheck.sh --connect --innodb_initialized`) |
| **`phpmyadmin`** | `phpmyadmin:5.2-apache` | `http://localhost:8081` | – | Startet erst, wenn `db` **healthy** ist |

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
│     └─ phpmyadmin-login.png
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

Öffne `.env` und ersetze mindestens die Platzhalter `MARIADB_PASSWORD` und `MARIADB_ROOT_PASSWORD`.

> **Wichtig:** Die Datei `.env` ist in `.gitignore` eingetragen und darf **niemals** in Git eingecheckt oder gepusht werden.

### 3. Container starten

```bash
docker compose up -d
```

Status und Healthcheck der Container prüfen:

```bash
docker compose ps
```

Sobald `db` den Status `healthy` erreicht, starten `wordpress` und `phpmyadmin` automatisch.

### 4. Dienste im Browser prüfen

- **WordPress-Installer:** [http://localhost:8080](http://localhost:8080)
- **phpMyAdmin:** [http://localhost:8081](http://localhost:8081)  
  Login mit dem in `.env` hinterlegten Datenbankbenutzer (`MARIADB_USER` und `MARIADB_PASSWORD`).

---

## Screenshots (Inbetriebnahme)

### WordPress-Installer (`http://localhost:8080`)

![WordPress Setup-Screen](docs/screenshots/wordpress-setup.png)

### phpMyAdmin (`http://localhost:8081`)

![phpMyAdmin Login & Datenbankübersicht](docs/screenshots/phpmyadmin-login.png)

---

## Lokale Entwicklung & Persistenz

- **Plugins & Themes:** Durch den Bind-Mount `./wordpress/wp-content:/var/www/html/wp-content` stehen Änderungen an eigenen Plugins (`wordpress/wp-content/plugins/`) und Themes (`wordpress/wp-content/themes/`) sofort im Container zur Verfügung.
- **Datenbank-Persistenz:** Die MariaDB-Daten liegen im Named Volume `db_data` und bleiben beim Stoppen und Neustarten erhalten.
- **Umgebung stoppen (Daten behalten):**
  ```bash
  docker compose down
  ```
- **Kompletter Reset inkl. Datenbank-Volume (Achtung: löscht alle DB-Daten!):**
  ```bash
  docker compose down -v
  ```

---

## Sicherheitshinweise

- **Keine Passwörter in Git:** Zugangsdaten werden ausschließlich lokal in `.env` gepflegt und durch `.gitignore` geschützt.
- **Fail-Fast-Konfiguration:** Fehlende Pflichtvariablen in `.env` brechen den Start mit einer klaren Fehlermeldung ab (`${VAR:?...}`).
- **Lokale Port-Bindung:** WordPress (`8080`) und phpMyAdmin (`8081`) sind explizit an `127.0.0.1` gebunden und nicht im lokalen Netzwerk exponiert.
- **Geschützte Datenbank:** Der MariaDB-Port `3306` ist nicht auf dem Host freigegeben, sondern nur intern über das Docker-Netzwerk erreichbar.
- **Kein Auto-Login in phpMyAdmin:** Die Anmeldung erfolgt bewusst interaktiv über den DB-Benutzer.

---

## Fehlerbehebung & Port-Konflikte

- **Port `8080` oder `8081` bereits belegt:**  
  Passe in deiner lokalen `.env` einfach `WP_PORT` bzw. `PMA_PORT` an (z. B. `WP_PORT=8082`, `PMA_PORT=8083`) und starte neu mit `docker compose up -d`.
- **Container-Logs anzeigen:**
  ```bash
  docker compose logs -f
  ```
- **Healthcheck-Status von `db` im Detail prüfen:**
  ```bash
  docker inspect --format '{{json .State.Health}}' $(docker compose ps -q db)
  ```

---

## Git-Workflow (Team `SchieSenthal`)

1. **Repository:** `wp-int-SchieSenthal` in der bereitgestellten GitHub-Organisation.
2. **Branch-Schutz für `main`:** Direkte Pushes auf `main` sind gesperrt; mindestens **1 Review** vor jedem Merge erforderlich.
3. **Collaborators:** Alle Teammitglieder sind als Collaborators im Repository hinzugefügt.
4. **Entwicklungsablauf:**
   - Änderungen auf einem Feature-Branch entwickeln (z. B. `feature/docker-setup`).
   - Pull-Request gegen `main` erstellen und im Team reviewen.
   - Nach Freigabe in `main` mergen und optional mit einem Release-Tag versehen (z. B. `v0.1.0`).

---

## Dokumentation der KI-Zusammenarbeit

Die wichtigsten Prompts, Entscheidungen und KI-Empfehlungen zur Erstellung der `docker-compose.yml` sind in [KI_PROMPTS.md](KI_PROMPTS.md) dokumentiert.
