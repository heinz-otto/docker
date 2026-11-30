FROM mediawiki:1.39.13

# Pygments installieren (für SyntaxHighlight)
RUN apt-get update && \
    apt-get install -y python3-pygments && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
    
