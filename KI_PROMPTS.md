# KI-Zusammenarbeit

Die folgenden Prompts und Ergebnisse dokumentieren die Entwurfsentscheidungen für die lokale Entwicklungsumgebung.

## Compose-Entwurf

- **Prompt:** Entwirf eine Docker-Compose-Umgebung mit WordPress, MariaDB und phpMyAdmin. WordPress soll erst nach einem erfolgreichen Datenbank-Healthcheck starten. Nutze ein persistentes Named Volume für MariaDB, einen lokalen Bind-Mount für `wp-content`, Ports 8080/8081 und ein gemeinsames Standardnetzwerk.
- **Ergebnis:** MariaDB erhält den Healthcheck `healthcheck.sh --connect --innodb_initialized`. WordPress und phpMyAdmin warten mit `depends_on: condition: service_healthy`. Datenbankdaten liegen in `db_data`; WordPress-Inhalte werden aus `wordpress/wp-content` eingebunden.

## Images und Versionen

- **Prompt:** Welche Images und Versions-Tags passen für eine lokale WordPress-Übung, ohne unnötig `latest` zu verwenden?
- **Ergebnis:** `wordpress:php8.3-apache` hält die PHP-Laufzeit auf PHP 8.3 fest und folgt der WordPress-Version dieses Tags. `mariadb:11.8` und `phpmyadmin:5.2-apache` verwenden festgelegte Versionslinien. Vor Team-Abgaben Images aktualisieren und Kompatibilität prüfen.

## Sicherheit und Portkonflikte

- **Prompt:** Wie bleiben Zugangsdaten aus Git heraus, und wie begrenze ich die lokalen Webports?
- **Ergebnis:** Zugangsdaten werden nur in der ignorierten `.env` gespeichert; `.env.example` enthält ausschließlich austauschbare Beispiele. Die Ports sind an `127.0.0.1` gebunden. Bei lokalen Portkonflikten können `WORDPRESS_PORT` und `PHPMYADMIN_PORT` in `.env` geändert werden.

## Verifikation

- **Prompt:** Welche lokalen Prüfungen gehören zur Inbetriebnahme?
- **Ergebnis:** Erst `docker compose config`, dann `docker compose up -d` und `docker compose ps`; anschließend WordPress-Installer und phpMyAdmin im Browser prüfen. Screenshots erst nach erfolgreichem Start aufnehmen und in `docs/screenshots/` ablegen.