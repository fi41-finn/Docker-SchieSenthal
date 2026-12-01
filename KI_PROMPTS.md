# Dokumentation der KI-Zusammenarbeit (`KI_PROMPTS.md`)

**Projekt:** `wp-int-SchieSenthal` – Lokale WordPress-Entwicklungsumgebung mit Docker Compose  
**Ziel:** Strukturierte Erstellung und Absicherung der `docker-compose.yml`, `.env.example` und Projektstruktur mithilfe einer KI.

---

## 1. Imageauswahl & Versionierung

### Prompt (Auszug)
> „Welche offiziellen Docker-Images und Versionen sollten wir für eine stabile lokale WordPress-Entwicklungsumgebung mit MariaDB und phpMyAdmin verwenden? Sollten wir `:latest` nutzen?“

### Wichtigste Antworten & Entscheidungen
- **Kein `:latest`-Tag verwenden:** Feste Versions-Tags (Pinning) verhindern unerwartete Breaking Changes zwischen Entwicklerrechnern.
- **Gewählte Images:**
  - `mariadb:11.4` – LTS-Version von MariaDB 11 mit langfristiger Wartung und modernem Healthcheck-Skript.
  - `wordpress:6.7-php8.3-apache` – Offizielles WordPress-Image mit festgelegter WordPress- und PHP-Version (8.3) inklusive Apache-Webserver.
  - `phpmyadmin:5.2-apache` – Offizielles, stabiles phpMyAdmin-Image auf Apache-Basis.
- **Compose-Format:** Das veraltete Top-Level-Attribut `version:` wird in modernen Docker-Compose-Versionen (v2+) weggelassen, um Warnungen zu vermeiden.

---

## 2. Healthchecks & Service-Abhängigkeiten (`depends_on`)

### Prompt (Auszug)
> „Wie stellen wir in Docker Compose sicher, dass WordPress erst startet, wenn MariaDB wirklich bereit für Datenbankverbindungen ist – nicht nur wenn der Container gestartet wurde?“

### Wichtigste Antworten & Entscheidungen
- Ein einfaches `depends_on: [db]` wartet nur auf den Container-Start, nicht auf die Betriebsbereitschaft von MariaDB (Race Condition beim Erststart).
- **Lösung mit Healthcheck bei `db`:**
  ```yaml
  healthcheck:
    test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
    interval: 10s
    timeout: 5s
    retries: 5
    start_period: 30s
  ```
- **Warum `healthcheck.sh` statt `mysqladmin ping`?**  
  Ab MariaDB 11.x ist das offizielle `healthcheck.sh`-Skript im Image enthalten. Es prüft sowohl die Verbindung (`--connect`) als auch die vollständige InnoDB-Initialisierung (`--innodb_initialized`), ohne Passwörter über die Kommandozeile übergeben zu müssen.
- **Warum `start_period: 30s`?**  
  Beim allerersten Start legt MariaDB die Systemtabellen und die Datenbank an. Die Karenzzeit verhindert, dass der Container während dieser Initialisierung fälschlicherweise als `unhealthy` markiert wird.
- **Abhängigkeiten:** Sowohl `wordpress` als auch `phpmyadmin` verwenden:
  ```yaml
  depends_on:
    db:
      condition: service_healthy
  ```

---

## 3. Volumes, Persistenz & Sync zwischen Host und Container

### Prompt (Auszug)
> „Wie kombinieren wir dauerhafte Speicherung der Datenbank mit lokalem Arbeiten an eigenen WordPress-Plugins und Themes?“

### Wichtigste Antworten & Entscheidungen
- **Named Volume für MariaDB (`db_data:/var/lib/mysql`):**
  - Bessere Performance und geringere Rechteprobleme (insbesondere unter Windows/macOS) als ein Host-Bind-Mount für Datenbankdateien.
  - Datenbankinhalte bleiben über `docker compose down` und Neustarts hinweg erhalten.
- **Bind-Mount für WordPress-Content (`./wordpress/wp-content:/var/www/html/wp-content`):**
  - Ermöglicht direktes lokales Entwickeln in `plugins/` und `themes/` mit sofortiger Synchronisation im Container.
- **Git-Versionierung der Ordnerstruktur:**
  - Da Git keine leeren Verzeichnisse speichert, erhalten `plugins/`, `themes/` und `uploads/` jeweils eine `.gitkeep`-Datei.
  - Hochgeladene lokale Medien unter `wordpress/wp-content/uploads/*` werden über `.gitignore` ausgeschlossen (`!wordpress/wp-content/uploads/.gitkeep` behält den Ordner bei).

---

## 4. Security-Hinweise & Secrets-Management

### Prompt (Auszug)
> „Welche Sicherheitsaspekte sollten wir bei einer lokalen Docker-Compose-Umgebung beachten, insbesondere beim Umgang mit Passwörtern und Git?“

### Wichtigste Antworten & Entscheidungen
- **Strikte Trennung von Vorlage und Secrets:**
  - `.env.example` enthält nur dokumentierte Platzhalter und wird ins Repository eingecheckt.
  - `.env` wird von jedem Teammitglied lokal angelegt und über `.gitignore` explizit ausgeschlossen.
- **Fail-Fast-Variablenprüfung:**  
  Durch `${MARIADB_PASSWORD:?...}` bricht Docker Compose sofort mit einer klaren Meldung ab, falls die `.env`-Datei fehlt oder Variablen leer sind.
- **Minimale Netzwerk-Exposition:**
  - Der Datenbank-Port `3306` wird **nicht** über `ports:` auf den Host gemappt – Zugriff erfolgt nur containerintern über das Compose-Netzwerk.
  - `wordpress` und `phpmyadmin` werden über `127.0.0.1:<PORT>:80` ausschließlich an das lokale Loopback-Interface gebunden (kein unbeabsichtigter Zugriff aus dem Firmen-WLAN/LAN).
- **Kein automatischer Login in phpMyAdmin:**  
  `PMA_USER` und `PMA_PASSWORD` werden bewusst nicht gesetzt, sodass eine reguläre Anmeldung mit dem DB-Benutzer erforderlich ist.

---

## 5. Port-Konflikte & Netzwerk

### Prompt (Auszug)
> „Wie vermeiden wir Port-Konflikte bei unterschiedlichen Entwicklerrechnern (z. B. wenn Port 8080 bereits belegt ist) und welches Docker-Netzwerk ist nötig?“

### Wichtigste Antworten & Entscheidungen
- **Standard-Ports gemäß Anforderung:**
  - WordPress: `8080` (`http://localhost:8080`)
  - phpMyAdmin: `8081` (`http://localhost:8081`)
- **Flexibilität gegen Port-Konflikte:**  
  Durch `${WP_PORT:-8080}:80` und `${PMA_PORT:-8081}:80` können Entwickler bei lokalen Konflikten (z. B. durch Proxy, IIS, andere Webserver) die Ports einfach in ihrer lokalen `.env` überschreiben, ohne die versionierte `docker-compose.yml` zu verändern.
- **Netzwerk:**  
  Docker Compose legt automatisch ein gemeinsames `default`-Bridge-Netzwerk für das Projekt an. Darüber erreicht WordPress die Datenbank unter `db:3306` und phpMyAdmin über `PMA_HOST: db`.

---

## 6. Zusammenfassung der umgesetzten Maßnahmen

| Bereich | Umsetzung im Projekt |
| --- | --- |
| Images | Gepinnte Versionen (`mariadb:11.4`, `wordpress:6.7-php8.3-apache`, `phpmyadmin:5.2-apache`, `ghcr.io/requarks/wiki:2`, `grafana/grafana:10.4.19`) |
| Startreihenfolge | MariaDB-Healthcheck + `depends_on: condition: service_healthy` (Wiki & Grafana starten unabhängig) |
| Persistenz & Sync | Named Volumes (`db_data`, `wiki_data`, `grafana_data`) + Bind-Mount `./wordpress/wp-content` |
| Sicherheit | `.env` in `.gitignore`, Fail-Fast-Variablen, `127.0.0.1`-Bindung, DB-Port nicht exponiert |
| Port-Konflikte | Konfigurierbare Host-Ports `WP_PORT` (`8080`), `PMA_PORT` (`8081`), `WIKI_PORT` (`3000`), `GRAFANA_PORT` (`3001`) |

---

## 7. Erweiterung um Internes Wiki (Wiki.js) & Monitoring (Grafana)

### Prompt (Auszug)
> „Wie integrieren wir `ghcr.io/requarks/wiki:2` und `grafana/grafana:10` (beide Container-Port 3000) unabhängig von WordPress und phpMyAdmin im gleichen Compose-Netzwerk, und welche Konflikte treten dabei auf?“

### Wichtigste Antworten & Entscheidungen
- **Port-Konflikt auf Port `3000`:** Beide Container nutzen intern Port `3000`. Um beide parallel erreichbar zu machen, erhält `wiki` den Host-Port `3000` (`${WIKI_PORT:-3000}:3000`) und `grafana` den Host-Port `3001` (`${GRAFANA_PORT:-3001}:3000`), jeweils gebunden an `127.0.0.1`. Eine spätere Vereinheitlichung über einen Reverse Proxy ist vorgesehen.
- **Grafana Image-Tag:** Da `grafana/grafana:10` auf Docker Hub nicht existiert, wurde das offizielle gepinnte 10er-Release `grafana/grafana:10.4.19` verwendet.
- **Unabhängige Datenhaltung für Wiki.js:** Durch `DB_TYPE: sqlite` und `DB_FILEPATH: /wiki/data/wiki.sqlite` mit Named Volume `wiki_data` benötigt Wiki.js weder PostgreSQL noch eine Kopplung an die WordPress-MariaDB (`db`).
- **Grafana-Persistenz & Credentials:** Named Volume `grafana_data:/var/lib/grafana` sowie optionale Variablen `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` mit sicheren lokalen Defaults (`admin`/`admin`), damit bestehende `.env`-Dateien kompatibel bleiben.

---

## 8. Integration von Nginx Proxy Manager (Reverse Proxy, HTTPS & Basic Auth)

### Prompt (Auszug)
> „Wie integrieren wir `jc21/nginx-proxy-manager:2` mit eigener `mariadb:10.5`-Datenbank in unsere bestehende `docker-compose.yml`, stellen alle Dienste ohne Host-Port-Mappings über `*.localhost`-Subdomains mit HTTPS bereit und schützen phpMyAdmin zusätzlich per Basic Auth?“

### Wichtigste Antworten & Entscheidungen
- **Eigene Datenbank-Instanz (`npm-db`):** `mariadb:10.5` mit eigenem Named Volume `npm_db_data` und Healthcheck (`mysqladmin ping`), strikt getrennt von der WordPress-MariaDB (`db`), verbunden über `DB_MYSQL_HOST: npm-db` und Fail-Fast-Umgebungsvariablen (`NPM_DB_PASSWORD`, `NPM_DB_ROOT_PASSWORD`).
- **Einheitliches Netzwerk `wp-net`:** Durch `networks: default: name: wp-net` liegen alle sieben Services im selben benannten Docker-Netzwerk. NPM routet intern über Servicenamen (`wordpress:80`, `phpmyadmin:80`, `wiki:3000`, `grafana:3000`).
- **Entfernung aller Backend-Host-Ports:** Nur `npm` exponiert `80`, `443` und `81`. Alle übrigen Services (`wordpress`, `phpmyadmin`, `wiki`, `grafana`, `db`, `npm-db`) mappen keine Host-Ports mehr.
- **Lokales TLS/HTTPS:** Da Let's Encrypt `.localhost`-Domains nicht öffentlich validieren kann, wurde ein lokales selbstsigniertes SAN-Zertifikat (`*.localhost`, `wp.localhost`, `pma.localhost`, `wiki.localhost`, `grafana.localhost`) als Custom SSL Certificate in NPM hinterlegt und für alle vier Proxy Hosts mit `Force SSL` (HTTP→HTTPS Redirect) und `HTTP/2 Support` aktiviert.
- **Access Control für phpMyAdmin:** Über eine NPM Access List (`phpMyAdmin Basic-Auth`) mit `Pass Auth to Host` deaktiviert wird `https://pma.localhost` per HTTP Basic Auth geschützt (`401 Unauthorized` ohne Zugangsdaten), ohne den nachfolgenden Cookie-Login von phpMyAdmin zu stören.
- **Repository-Hygiene (`proxy/`):** Die Ordnerstruktur `proxy/data/`, `proxy/letsencrypt/` und `proxy/.gitkeep` wird über `.gitkeep`-Dateien versioniert, während Laufzeitdateien über `.gitignore` ausgeschlossen bleiben.
