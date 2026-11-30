Wichtige Befehle für den Betrieb

Erster Start & Build:
```
docker compose build
docker compose up -d --build
```

Wenn du das Dockerfile auf GitHub aktualisiert hast: Docker cached den Git-Stand. Um Änderungen von GitHub neu zu ziehen und zu bauen, nutze:

```
docker compose build --no-cache && docker compose up -d
```

Verbindungsdaten in der Settings.php von SMF:

$db_server = 'db'; (der Service-Name aus der compose.yaml) 

Memcached-Server im SMF-Adminpanel: memcached:11211
