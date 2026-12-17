# syntax=docker/dockerfile:1

ARG PHP_VERSION=8.3
FROM php:${PHP_VERSION}-apache

LABEL org.opencontainers.image.title="SMF Forum PHP-Apache Image"
LABEL org.opencontainers.image.description="PHP-Apache Image optimiert für Simple Machines Forum (SMF) mit Memcached"
LABEL org.opencontainers.image.source="https://github.com/heinz-otto/docker"

# Standardwerte für PHP (anpassbar über compose.yaml)
ENV PHP_MEMORY_LIMIT=256M \
    PHP_UPLOAD_MAX_FILESIZE=32M \
    PHP_POST_MAX_SIZE=32M \
    PHP_MAX_EXECUTION_TIME=60 \
    PHP_DISPLAY_ERRORS=Off \
    PHP_TIMEZONE=Europe/Berlin \
    PHP_SESSION_SAVE_HANDLER=files \
    PHP_SESSION_SAVE_PATH=""

# Systempakete für SMF (GD mit JPEG/WebP, Zip, Intl, Memcached) installieren
RUN apt-get update && apt-get install -y --no-install-recommends \
        curl \
        unzip \
        libzip-dev \
        libpng-dev \
        libjpeg62-turbo-dev \
        libwebp-dev \
        libicu-dev \
        libonig-dev \
        libmemcached-dev \
        zlib1g-dev \
        libssl-dev \
    && docker-php-ext-configure gd --with-jpeg --with-webp \
    && docker-php-ext-install -j$(nproc) \
        pdo_mysql \
        mysqli \
        gd \
        zip \
        intl \
        mbstring \
        opcache \
        exif \
    && pecl install memcached \
    && docker-php-ext-enable memcached \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Apache Module rewrite und remoteip aktivieren
RUN a2enmod rewrite remoteip

# Dynamische PHP-Konfiguration beim Start erzeugen
RUN printf '#!/bin/sh\n\
cat <<EOF > /usr/local/etc/php/conf.d/smf-custom.ini\n\
memory_limit = ${PHP_MEMORY_LIMIT}\n\
upload_max_filesize = ${PHP_UPLOAD_MAX_FILESIZE}\n\
post_max_size = ${PHP_POST_MAX_SIZE}\n\
max_execution_time = ${PHP_MAX_EXECUTION_TIME}\n\
display_errors = ${PHP_DISPLAY_ERRORS}\n\
date.timezone = ${PHP_TIMEZONE}\n\
session.save_handler = ${PHP_SESSION_SAVE_HANDLER}\n\
EOF\n\
if [ -n "${PHP_SESSION_SAVE_PATH}" ]; then\n\
    echo "session.save_path = \"${PHP_SESSION_SAVE_PATH}\"" >> /usr/local/etc/php/conf.d/smf-custom.ini\n\
fi\n\
exec docker-php-entrypoint "$@"\n' > /usr/local/bin/custom-entrypoint.sh \
    && chmod +x /usr/local/bin/custom-entrypoint.sh

WORKDIR /var/www/html

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -fsS http://localhost/ > /dev/null || exit 1

EXPOSE 80

ENTRYPOINT ["/usr/local/bin/custom-entrypoint.sh"]
CMD ["apache2-foreground"]
