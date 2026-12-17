ARG MEDIAWIKI_VERSION=1.43.0
FROM mediawiki:${MEDIAWIKI_VERSION}

LABEL org.opencontainers.image.title="Mediawiki Image angepasst"
LABEL org.opencontainers.image.description="Mediawiki Image mit Pygments und CrawlerProtection"
LABEL org.opencontainers.image.source="https://github.com"

# Pygments (für SyntaxHighlight) installieren und CrawlerProtection-Tarball direkt entpacken
# braucht man nicht mehr, ist im Image enthalten
# RUN apt-get update && \
#    apt-get install -y --no-install-recommends python3-pygments && \
#    apt-get clean && \
#    rm -rf /var/lib/apt/lists/*
RUN mkdir -p /var/www/html/extensions/CrawlerProtection && \
    curl -fsSL https://github.com/mywikis/CrawlerProtection/tarball/master | tar -xz --strip-components=1 -C /var/www/html/extensions/CrawlerProtection && \
    chown -R www-data:www-data /var/www/html/extensions/CrawlerProtection 


# Apache Module rewrite und remoteip aktivieren
RUN a2enmod rewrite remoteip
