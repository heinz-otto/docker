Wichtige Befehle für den Betrieb

• Erster Start & Build: docker compose up -d --build
• Wenn du das Dockerfile auf GitHub aktualisiert hast: Docker cached den Git-Stand. Um Änderungen von GitHub neu zu ziehen und zu bauen, nutze:bash
docker compose build --no-cache && docker compose up -d
Verwende Code mit Vorsicht.
• Verbindungsdaten in der Settings.php von SMF:
	• $db_server = 'db'; (der Service-Name aus der compose.yaml)
	• Memcached-Server im SMF-Adminpanel: memcached:11211
Läuft dein HAProxy auf demselben Host (oder ebenfalls als Docker-Container im selben Netzwerk) wie das SMF-Setup? Wenn du mir sagst, ob du für dein Dockerfile in heinz-otto/docker noch das source-Label (https://github.com/heinz-otto/docker) aktualisiert haben möchtest oder Fragen zur Migration der bestehenden SMF-Datenbank hast, helfe ich dir gerne weiter.
