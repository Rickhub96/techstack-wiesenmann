# Stack-Kurzdokumentation

## Laufende Services

| Service | Läuft wo? | Zugriff / Verbindung |
| --- | --- | --- |
| Docker Engine + Compose | Ubuntu 26.04 in WSL 2; Docker Desktop wird nicht verwendet | `docker`-Befehle in der Ubuntu-WSL-Shell ausführen |
| WordPress | Container `wordpress` | [http://localhost:8080](http://localhost:8080) |
| phpMyAdmin | Container `phpmyadmin` | [http://localhost:8081](http://localhost:8081) |
| MariaDB | Container `db`, nur im Compose-Netzwerk | Hostname `db:3306`; kein Host-Port veröffentlicht |

WordPress wartet auf den erfolgreichen Datenbank-Healthcheck. Die Datenbank liegt im Named Volume `db_data`; `wordpress/wp-content` ist als lokaler Ordner in den WordPress-Container eingebunden. Die Webports sind nur an `127.0.0.1` gebunden.

## Stack aktivieren

### Einmalig in PowerShell

Im Repository-Ordner `.env.example` kopieren und die Beispielpasswörter in `.env` durch eigene starke Passwörter ersetzen:

```powershell
Copy-Item .env.example .env
wsl -d Ubuntu -u root
```

`.env` bleibt lokal und darf nicht committet werden.

### Bei jedem Start in Ubuntu/WSL

```bash
cd /mnt/c/REPOS/EVP/techstack-wordpress
systemctl start docker
docker compose config
docker compose up -d
docker compose ps
```

`systemctl start docker` startet den Engine-Dienst, falls er noch nicht läuft. Danach WordPress unter `http://localhost:8080` und phpMyAdmin unter `http://localhost:8081` im Windows-Browser öffnen. Für phpMyAdmin die Werte `WORDPRESS_DB_USER` und `WORDPRESS_DB_PASSWORD` aus `.env` verwenden.

## Stoppen und Daten

In derselben Ubuntu-Shell:

```bash
docker compose down
```

Das stoppt die Services, erhält aber die Datenbank. `docker compose down -v` löscht zusätzlich das Named Volume `db_data` und damit die Daten.