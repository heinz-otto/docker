ARG MEDIAWIKI_VERSION=1.39.13
FROM mediawiki:${MEDIAWIKI_VERSION}

LABEL org.opencontainers.image.title="Mediawiki Image angepasst"
LABEL org.opencontainers.image.description="Mediawiki Image mit der Erweiterung pygments"
LABEL org.opencontainers.image.source="https://github.com/heinz-otto/docker"

# Pygments installieren (für SyntaxHighlight)
RUN apt-get update && \
    apt-get install -y python3-pygments && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
    
# Apache Module rewrite und remoteip aktivieren
RUN a2enmod rewrite remoteip

# Git installieren (falls im Base-Image nicht vorhanden), Extension klonen und aufräumen
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && git clone --depth 1 https://wikimedia.org /var/www/html/extensions/CrawlerProtection \
    && rm -rf /var/www/html/extensions/CrawlerProtection/.git \
    && chown -R www-data:www-data /var/www/html/extensions/CrawlerProtection \
    && apt-get purge -y --auto-remove git \
    && rm -rf /var/lib/apt/lists/*
