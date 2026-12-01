# WordPress Integration Environment

Lokale WordPress-Entwicklungsumgebung mit MariaDB und phpMyAdmin. Datenbankdaten bleiben in einem Docker Named Volume; `wp-content` liegt im Repository und wird in den WordPress-Container eingebunden.

## Voraussetzungen

- Docker Engine mit Docker Compose-Plugin in WSL 2 (Ubuntu); Docker Desktop wird nicht verwendet
- Freie lokale Ports 8080 und 8081 (bei Konflikten in `.env` anpassen)

## Start

1. In PowerShell `.env.example` nach `.env` kopieren und beide Beispielpasswörter durch unterschiedliche, starke lokale Passwörter ersetzen:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Eine Ubuntu-Shell in WSL öffnen:

   ```powershell
   wsl -d Ubuntu -u root
   ```

3. In der WSL-Shell ins Repository wechseln (Windows-Laufwerk `C:` liegt unter `/mnt/c`) und starten:

   ```bash
   cd /mnt/c/<pfad-zum-repository>
   docker compose config
   docker compose up -d
   docker compose ps
   ```

4. WordPress unter <http://localhost:8080> öffnen und den Installer abschließen.
5. phpMyAdmin unter <http://localhost:8081> öffnen. Mit `WORDPRESS_DB_USER` und `WORDPRESS_DB_PASSWORD` aus `.env` anmelden.

Der Docker-Dienst startet in Ubuntu über systemd. Zum Stoppen in der WSL-Shell `docker compose down` verwenden. Die Datenbank bleibt dabei erhalten. `docker compose down -v` löscht das Datenbank-Volume und damit alle lokalen Daten.

## Dienste und Persistenz

| Dienst | Image | Zweck |
| --- | --- | --- |
| `wordpress` | `wordpress:php8.3-apache` | WordPress mit PHP 8.3 und Apache |
| `db` | `mariadb:11.8` | MariaDB mit Healthcheck und dauerhaftem `db_data`-Volume |
| `phpmyadmin` | `phpmyadmin:5.2-apache` | Browserzugriff auf die Datenbank |

WordPress und phpMyAdmin warten auf den erfolgreichen Datenbank-Healthcheck. Die Ports sind an `127.0.0.1` gebunden und damit nicht direkt im lokalen Netzwerk verfügbar. Der Compose-Standard verbindet die drei Dienste in einem gemeinsamen Netzwerk.

`./wordpress/wp-content` wird nach `/var/www/html/wp-content` eingebunden. Eigene Plugins gehören in `wordpress/wp-content/plugins`, Themes in `wordpress/wp-content/themes` und Medien in `wordpress/wp-content/uploads`. Uploads werden nicht versioniert.

## Screenshots

### WordPress-Installer

![WordPress-Installer](docs/screenshots/wordpress-installer.png)

### phpMyAdmin

![phpMyAdmin-Anmeldung](docs/screenshots/phpmyadmin.png)

## Git-Workflow

- Änderungen auf einem Feature-Branch committen.
- Pull Request gegen `main` erstellen.
- Mindestens ein Team-Review abwarten und erst danach mergen.
- `.env` und echte Zugangsdaten niemals committen.