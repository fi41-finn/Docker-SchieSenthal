# Lokale Intranet- & IT-Tool-Umgebung (`wp-int-SchieSenthal`)

Lokale, containerisierte Entwicklungs- und Integrationsplattform für die interne IT-Abteilung auf Basis von **Docker** und **Docker Compose** – bestehend aus **WordPress**, **MariaDB**, **phpMyAdmin**, einem internen **Wiki (Wiki.js)**, dem Monitoring-System **Grafana** sowie einem zentralen **Reverse Proxy (Nginx Proxy Manager)** mit eigener **MariaDB** für Subdomain-Routing, **HTTPS/TLS** und **Access Control (Basic Auth)**.

## Motivation

In der Vergangenheit kam es wiederholt zu Ausfällen im produktiven Intranet, da Änderungen direkt am Produktivsystem durchgeführt wurden. Mit dem Ausbau um weitere interne Werkzeuge (**Wiki.js** und **Grafana**) zeigte sich zudem ein neues Betriebsproblem:

- Viele unterschiedliche Host-Ports (`8080`, `8081`, `3000`, `3001`) waren unübersichtlich und fehleranfällig.
- Interne Web-Tools sollten konsistent über sprechende **Subdomains** (`*.localhost`) und verschlüsselt per **HTTPS** erreichbar sein.
- Sensible Administrationsoberflächen wie **phpMyAdmin** sollten zusätzlich durch **Basic-Auth-Passwortschutz** am Proxy abgesichert werden.

Durch die Integration von **Nginx Proxy Manager (NPM)** laufen nun alle Anwendungen gekapselt ohne direkte Host-Port-Mappings im gemeinsamen Docker-Netzwerk `wp-net` und werden zentral über Port `80`/`443` bereitgestellt.

---

## Services & Architektur

Alle sieben Container laufen im gemeinsamen Docker-Netzwerk **`wp-net`** und kommunizieren intern über ihre Servicenamen (`npm`, `npm-db`, `db`, `wordpress`, `phpmyadmin`, `wiki`, `grafana`). **Ausschließlich `npm` exponiert Host-Ports (`80`, `443`, `81`)** – sämtliche anderen Services mappen keine Ports mehr nach außen.

| Service | Image | Interner Port | Host-Port / Zugriff | Persistenz / Sync | Abhängigkeit |
| --- | --- | --- | --- | --- | --- |
| **`npm`** | `jc21/nginx-proxy-manager:2` | `80`, `443`, `81` | `80:80` (HTTP), `443:443` (HTTPS), `81:81` ([Admin-UI](http://localhost:81)) | Bind-Mounts `./proxy/data:/data`, `./proxy/letsencrypt:/etc/letsencrypt` | Startet erst, wenn `npm-db` **healthy** ist |
| **`npm-db`** | `mariadb:10.5` | `3306` | *(nur intern in `wp-net`, ausschließlich für NPM)* | Named Volume `npm_db_data:/var/lib/mysql` | Healthcheck (`mysqladmin ping`) |
| **`wordpress`** | `wordpress:6.7-php8.3-apache` | `80` | [https://wp.localhost](https://wp.localhost) *(via NPM)* | Bind-Mount `./wordpress/wp-content:/var/www/html/wp-content` | Startet erst, wenn `db` **healthy** ist |
| **`db`** | `mariadb:11.4` | `3306` | *(nur intern in `wp-net`, ausschließlich für WordPress)* | Named Volume `db_data:/var/lib/mysql` | Healthcheck (`healthcheck.sh`) |
| **`phpmyadmin`** | `phpmyadmin:5.2-apache` | `80` | [https://pma.localhost](https://pma.localhost) *(via NPM + Basic Auth)* | – | Startet erst, wenn `db` **healthy** ist |
| **`wiki`** | `ghcr.io/requarks/wiki:2` | `3000` | [https://wiki.localhost](https://wiki.localhost) *(via NPM)* | Named Volume `wiki_data:/wiki/data` (SQLite) | Keine (läuft unabhängig) |
| **`grafana`** | `grafana/grafana:10.4.19` | `3000` | [https://grafana.localhost](https://grafana.localhost) *(via NPM)* | Named Volume `grafana_data:/var/lib/grafana` | Keine (läuft unabhängig) |

### Warum keine Anwendungs-Ports mehr nach außen gemappt werden müssen

1. **Interne Docker-DNS-Auflösung im Netzwerk `wp-net`:** Da sich Nginx Proxy Manager und alle Ziel-Container im selben benannten Docker-Netzwerk (`wp-net`) befinden, erreicht NPM jeden Dienst direkt über seinen Servicenamen und internen Container-Port (z. B. `wordpress:80`, `phpmyadmin:80`, `wiki:3000`, `grafana:3000`). Ein `ports:`-Mapping auf dem Host ist dafür nicht erforderlich.
2. **Domain-basiertes Routing (Host-Header & SNI):** Sämtlicher Browser-Traffic geht zentral über die Standardports `80` (automatischer Redirect auf HTTPS) und `443` (HTTPS) an den Reverse Proxy. Anhand der angefragten Subdomain (`wp.localhost`, `pma.localhost`, `wiki.localhost`, `grafana.localhost`) leitet NPM die Anfrage intern an den passenden Container weiter.
3. **Keine Port-Konflikte mehr:** Selbst wenn mehrere Container intern identische Ports nutzen (z. B. `wiki:3000` und `grafana:3000` oder `wordpress:80` und `phpmyadmin:80`), müssen keine ausweichenden Host-Ports (`8080`, `8081`, `3001`) mehr vergeben oder gemerkt werden.
4. **Erhöhte Sicherheit (kleinere Angriffsfläche):** Kein Anwendungs-Container ist mehr direkt über den Host erreichbar. Sicherheitsmechanismen wie **TLS/HTTPS**, **Force SSL**, **Block Common Exploits** und **HTTP Basic Auth** (für phpMyAdmin) werden zentral am Reverse Proxy erzwungen und können nicht über offene Direktports umgangen werden.

---

## Projektstruktur

```text
wp-int-SchieSenthal/
├─ docker-compose.yml
├─ .env.example
├─ .gitignore
├─ README.md
├─ KI_PROMPTS.md
├─ proxy/
│  ├─ data/              # NPM-Laufzeitdaten (per .gitignore ausgeschlossen, .gitkeep versioniert)
│  ├─ letsencrypt/       # Zertifikatsdaten (per .gitignore ausgeschlossen, .gitkeep versioniert)
│  └─ .gitkeep
├─ docs/
│  └─ screenshots/
│     ├─ .gitkeep
│     ├─ npm-proxy-hosts.png
│     ├─ npm-proxy-host-config.png
│     ├─ npm-proxy-host-ssl.png
│     ├─ npm-access-list.png
│     ├─ https-wordpress.png
│     ├─ https-phpmyadmin-auth.png
│     ├─ https-phpmyadmin.png
│     ├─ https-wiki.png
│     └─ https-grafana.png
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
- Freie lokale Host-Ports **`80`**, **`443`** und **`81`**
- Lokale Auflösung von `*.localhost` auf `127.0.0.1` / `::1` (unter Windows 10/11, macOS und modernen Browsern gemäß RFC 6761 standardmäßig aktiv; bei älteren Systemen ggf. in `/etc/hosts` bzw. `C:\Windows\System32\drivers\etc\hosts` eintragen).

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

Ersetze in `.env` mindestens die Platzhalter für:
- WordPress-MariaDB: `MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD`
- NPM-MariaDB: `NPM_DB_PASSWORD`, `NPM_DB_ROOT_PASSWORD`
- optional `GRAFANA_ADMIN_PASSWORD`

> **Wichtig:** `.env` steht in `.gitignore` und darf **niemals** ins Repository committed werden.

### 3. Container starten

```bash
docker compose up -d
```

Status und Netzwerkzugehörigkeit prüfen:

```bash
docker compose ps
docker network inspect wp-net
```

Sobald `npm-db` und `db` den Status `healthy` erreichen, starten `npm`, `wordpress` und `phpmyadmin` automatisch. `wiki` und `grafana` starten parallel dazu.

---

## Einrichtung des Nginx Proxy Managers (Proxy Hosts, TLS & Access Control)

Nach dem ersten Start ist die Verwaltungsoberfläche unter **[http://localhost:81](http://localhost:81)** erreichbar:

### 1. Admin-Konto anlegen & anmelden
- Beim Erststart von `jc21/nginx-proxy-manager:2` (v2.17.1) wird auf `http://localhost:81` der Ersteinrichtungs-Dialog angezeigt. Dort wird das lokale Admin-Konto angelegt (z. B. `admin@example.com` mit eigenem Passwort) und angemeldet.

### 2. Lokales selbstsigniertes SAN-Zertifikat erstellen & hochladen
Da `.localhost`-Domains nicht öffentlich per Let's Encrypt HTTP-01 validiert werden können, wurde ein lokales selbstsigniertes **SAN-Zertifikat** (Subject Alternative Names für `*.localhost`, `wp.localhost`, `pma.localhost`, `wiki.localhost`, `grafana.localhost`, `localhost`) erzeugt:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout local.key -out local.crt \
  -subj "/C=DE/ST=NRW/L=Duesseldorf/O=SchieSenthal-IT/CN=*.localhost" \
  -addext "subjectAltName=DNS:*.localhost,DNS:wp.localhost,DNS:pma.localhost,DNS:wiki.localhost,DNS:grafana.localhost,DNS:localhost"
```

Anschließend im NPM-UI unter **Certificates → Add SSL Certificate → Custom**:
- **Name:** `Localhost Self-Signed SAN (*.localhost)`
- **Certificate Key:** `local.key`
- **Certificate:** `local.crt`

### 3. Basic-Auth Access List für phpMyAdmin anlegen
Unter **Access Lists → Add Access List**:
- **Name:** `phpMyAdmin Basic-Auth`
- **Details:** `Pass Auth to Host` deaktiviert (damit der Proxy-Basic-Auth-Header nicht an phpMyAdmin durchgereicht wird)
- **Authorization:** Benutzername und Passwort anlegen (z. B. `pma-admin` / lokales Passwort)

### 4. Proxy Hosts konfigurieren
Unter **Hosts → Proxy Hosts → Add Proxy Host** wurden folgende vier Weiterleitungen eingerichtet:

| Subdomain (HTTPS) | Scheme | Forward Hostname | Forward Port | SSL-Zertifikat & Optionen | Access List | Websockets |
| --- | --- | --- | --- | --- | --- | --- |
| `wp.localhost` | `http` | `wordpress` | `80` | `Localhost Self-Signed SAN (*.localhost)`, **Force SSL**, **HTTP/2**, **Block Common Exploits** | Public | Aktiviert |
| `pma.localhost` | `http` | `phpmyadmin` | `80` | `Localhost Self-Signed SAN (*.localhost)`, **Force SSL**, **HTTP/2**, **Block Common Exploits** | **`phpMyAdmin Basic-Auth`** | Deaktiviert |
| `wiki.localhost` | `http` | `wiki` | `3000` | `Localhost Self-Signed SAN (*.localhost)`, **Force SSL**, **HTTP/2**, **Block Common Exploits** | Public | Aktiviert |
| `grafana.localhost` | `http` | `grafana` | `3000` | `Localhost Self-Signed SAN (*.localhost)`, **Force SSL**, **HTTP/2**, **Block Common Exploits** | Public | Aktiviert |

> **Hinweis zu selbstsignierten Zertifikaten:** Beim ersten Aufruf einer `https://*.localhost`-Subdomain zeigt der Browser eine Zertifikatswarnung an, da das lokale Zertifikat selbst signiert ist. Nach einmaliger Bestätigung (*Erweitert → Weiter zu ...*) wird die Verbindung verschlüsselt aufgebaut.

---

## Screenshots (Reverse Proxy & HTTPS-Dienste)

### Nginx Proxy Manager – Proxy Hosts Übersicht (`http://localhost:81`)

![NPM Proxy Hosts Übersicht](docs/screenshots/npm-proxy-hosts.png)

### Nginx Proxy Manager – Proxy Host Konfiguration (`pma.localhost` Details & Access List)

![NPM Proxy Host Details](docs/screenshots/npm-proxy-host-config.png)

### Nginx Proxy Manager – SSL-Konfiguration (`Force SSL` & selbstsigniertes SAN-Zertifikat)

![NPM Proxy Host SSL-Tab](docs/screenshots/npm-proxy-host-ssl.png)

### Nginx Proxy Manager – Access Lists (`phpMyAdmin Basic-Auth`)

![NPM Access Lists](docs/screenshots/npm-access-list.png)

### WordPress über HTTPS (`https://wp.localhost`)

![WordPress Installer über HTTPS](docs/screenshots/https-wordpress.png)

### phpMyAdmin über HTTPS – Basic-Auth-Schutz (`https://pma.localhost`)

Ohne gültige Basic-Auth-Zugangsdaten blockiert Nginx Proxy Manager den Zugriff mit **HTTP `401 Authorization Required`**:

![phpMyAdmin Basic Auth 401](docs/screenshots/https-phpmyadmin-auth.png)

Nach erfolgreicher Basic-Auth-Anmeldung erscheint die phpMyAdmin-Oberfläche über HTTPS:

![phpMyAdmin nach Basic Auth über HTTPS](docs/screenshots/https-phpmyadmin.png)

### Internes Wiki (Wiki.js) über HTTPS (`https://wiki.localhost`)

![Wiki.js Setup über HTTPS](docs/screenshots/https-wiki.png)

### Monitoring (Grafana) über HTTPS (`https://grafana.localhost`)

![Grafana Dashboard über HTTPS](docs/screenshots/https-grafana.png)

---

## Funktionstest (Ergebnisübersicht)

Nach dem Start mit `docker compose up -d` wurden alle Weiterleitungen, TLS-Redirects, Access Control und Port-Absicherungen verifiziert:

| Prüfung | Ergebnis |
| --- | --- |
| **HTTP → HTTPS Auto-Redirect** (`http://wp/pma/wiki/grafana.localhost`) | Alle vier Subdomains liefern `301 Moved Permanently` auf `https://<subdomain>.localhost/` |
| **WordPress (`https://wp.localhost`)** | `302` → `https://wp.localhost/wp-admin/install.php` (`HTTP 200`), WordPress-Installer lädt fehlerfrei über HTTPS |
| **phpMyAdmin ohne Auth (`https://pma.localhost`)** | `HTTP 401 Unauthorized` mit `WWW-Authenticate: Basic realm="Authorization required"` |
| **phpMyAdmin mit Basic Auth (`https://pma.localhost`)** | `HTTP 200 OK`, Secure-Cookies (`__Secure-phpMyAdmin_https`), Login-Maske lädt über HTTPS |
| **Wiki.js (`https://wiki.localhost`)** | `HTTP 200 OK`, Wiki.js `2.5.317` Setup-Oberfläche lädt über HTTPS |
| **Grafana (`https://grafana.localhost`)** | `302` → `/login`, Anmeldung erfolgreich (`admin`/`admin`), Home-Dashboard lädt über HTTPS |
| **Direkte Anwendungs-Ports (`8080`, `8081`, `3000`, `3001`)** | Alle vier alten Host-Ports sind geschlossen (`TcpTestSucceeded = False`) |
| **Datenbanktrennung** | `npm` nutzt ausschließlich `npm-db` (`mariadb:10.5`, Volume `npm_db_data`); WordPress/phpMyAdmin nutzen ausschließlich `db` (`mariadb:11.4`, Volume `db_data`) |
| **Gemeinsames Docker-Netzwerk (`wp-net`)** | Alle sieben Container (`npm`, `npm-db`, `db`, `wordpress`, `phpmyadmin`, `wiki`, `grafana`) befinden sich im Netzwerk `wp-net` |

---

## Lokale Entwicklung & Persistenz

- **WordPress Plugins & Themes:** Bind-Mount `./wordpress/wp-content:/var/www/html/wp-content`.
- **Reverse-Proxy-Konfiguration & Zertifikate:** Bind-Mounts `./proxy/data:/data` und `./proxy/letsencrypt:/etc/letsencrypt` (Laufzeitdateien per `.gitignore` ausgeschlossen, Ordnerstruktur über `.gitkeep` versioniert).
- **Datenbank- & Tool-Persistenz:**
  - `npm_db_data`: MariaDB-Datenbank ausschließlich für Nginx Proxy Manager (`npm-db`).
  - `db_data`: MariaDB-Datenbank für WordPress (`db`).
  - `wiki_data`: SQLite-Datenbank von Wiki.js (`wiki`).
  - `grafana_data`: Dashboards, Datenquellen und Benutzer von Grafana (`grafana`).
- **Umgebung stoppen (Daten behalten):**
  ```bash
  docker compose down
  ```
- **Kompletter Reset inkl. aller Volumes (Achtung: löscht alle Daten in beiden DBs, Wiki und Grafana!):**
  ```bash
  docker compose down -v
  ```

---

## Sicherheitshinweise

- **Keine Passwörter in Git:** Zugangsdaten werden ausschließlich lokal in `.env` gepflegt und durch `.gitignore` geschützt.
- **Fail-Fast-Konfiguration:** Fehlende Pflichtvariablen in `.env` brechen den Start mit einer klaren Fehlermeldung ab (`${VAR:?...}`).
- **Strikte Datenbanktrennung:** Nginx Proxy Manager nutzt eine eigene MariaDB-Instanz (`npm-db`, `mariadb:10.5`) mit eigenem Volume `npm_db_data` – vollständig getrennt von der WordPress-Datenbank (`db`, `mariadb:11.4`).
- **Keine exponierten Backend-Ports:** Weder Datenbanken (`3306`) noch Web-Anwendungen (`wordpress`, `phpmyadmin`, `wiki`, `grafana`) mappen Ports auf den Host.
- **Verschlüsselung & Zugriffskontrolle:** Alle vier Dienste erzwingen HTTPS (`Force SSL`), und `pma.localhost` ist zusätzlich durch eine NPM Basic-Auth Access List geschützt.

---

## Fehlerbehebung

- **Ports `80`, `443` oder `81` bereits belegt:**  
  Prüfen, ob lokal ein anderer Webserver (z. B. IIS, Apache, Nginx, Skype/WSL-Proxy) auf Port 80/443 lauscht (`netstat -ano | findstr :80`).
- **Container-Logs anzeigen:**
  ```bash
  docker compose logs -f npm npm-db
  docker compose logs -f wordpress phpmyadmin wiki grafana
  ```
- **Netzwerkzugehörigkeit prüfen:**
  ```bash
  docker network inspect wp-net
  ```
- **Zertifikatswarnung im Browser:**  
  Bei einem lokal selbstsignierten Zertifikat ist die Sicherheitswarnung erwartet. Für dauerhaft vertrauenswürdige lokale Zertifikate kann optional eine lokale CA (z. B. `mkcert`) verwendet werden.

---

## Git-Workflow (Team `SchieSenthal`)

1. **Repository:** `wp-int-SchieSenthal` (`Docker-SchieSenthal` auf GitHub).
2. **Branch-Schutz für `main`:** Direkte Pushes auf `main` sind gesperrt; mindestens **1 Review** vor jedem Merge erforderlich.
3. **Collaborators:** Alle Teammitglieder sind als Collaborators im Repository hinzugefügt.
4. **Entwicklungsablauf:**
   - Änderungen auf einem Feature-Branch entwickeln (z. B. `feature/docker-setup`, `feature/wiki-grafana`, `feature/reverse-proxy-npm`).
   - Pull-Request gegen `main` erstellen und im Team reviewen.
   - Nach Freigabe in `main` mergen und optional mit einem Release-Tag versehen (z. B. `v0.3.0`).

---

## Dokumentation der KI-Zusammenarbeit

Die wichtigsten Prompts, Entscheidungen und KI-Empfehlungen zur Erstellung und Erweiterung der `docker-compose.yml` sind in [KI_PROMPTS.md](KI_PROMPTS.md) dokumentiert.
