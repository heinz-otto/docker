Stack for smf 2.1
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

Download the latest smf Version
```
 curl -L \
   -A "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" \
   -e "https://download.simplemachines.org/" \
   -o smf_latest_install.tar.gz \
   https://www.simplemachines.org/download/index.php/latest/install/
```
Download a special but current (not archived) File
```
curl -L \
   -A "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" \
   -e "https://download.simplemachines.org/" \
   -o smf_2-1-8_install.tar.gz \
   https://download.simplemachines.org/index.php/smf_2-1-8_install.tar.gz
```
extract to the directory
```
mkdir -p ./smf-files
tar -xzf smf_latest_install.tar.gz -C ./smf-files
sudo chown -R 33:33 ./smf-files
rm smf_latest_install.tar.gz
```
