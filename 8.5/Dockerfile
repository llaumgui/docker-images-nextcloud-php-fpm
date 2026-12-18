# My php-fpm image, based on debian Linux, configured and forked from the
# official Nextcloud docker repository.
# @see: https://github.com/nextcloud/docker/blob/master/33/fpm/Dockerfile
FROM php:8.5-fpm-trixie


# -------------------------------------------- Set environment and ARG variables
RUN printf '\n\n%s\n' '⚙️ [setup] Build options ##########################################################'
ENV \
    # Need by pageres
    PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true \
    CHROMIUM_PATH=/usr/bin/chromium \
    # Set default PUID / PGUID \
    PUID=82 \
    PGID=82 \
    # Setup s6 overlay
    S6_CMD_WAIT_FOR_SERVICES_MAXTIME=0 \
    S6_VERBOSITY=2
ARG \
    # Set version for s6 overlay \
    ARG S6_OVERLAY_VERSION="3.2.3.2" \
    ARG S6_OVERLAY_ARCH="x86_64"


# ------------------------------------------------------------------- s6 overlay
RUN printf '\n\n%s\n' '📦 [build] Installing s6-overlay ###################################################'
ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-noarch.tar.xz
ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz
# Optional symlinks
ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-noarch.tar.xz
ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz


# ----------------------------------------------------------------- Install cron
RUN printf '\n\n%s\n' '📦 [build] Installing cron #########################################################'; \
    set -eux; \
    apt-get update; \
    apt-get install --no-install-recommends -y \
        busybox-static; \
    rm -rf /var/lib/apt/lists/*;


# --------------------------------------------- Install Search and LLM utilities
RUN printf '\n\n%s\n' '📦 [build] Installing Search and LLM utilities #####################################'; \
    set -eux; \
    apt-get update; \
    apt-get install --no-install-recommends -y \
        # Install tesseract and ocrmypdf for OCR \
        tesseract-ocr \
        tesseract-ocr-eng \
        ocrmypdf \
        # Install Python for Local Large language model \
        python-is-python3 \
        python3-venv; \
    rm -rf /var/lib/apt/lists/*


# ------------------------------------------------------- Install misc utilities
RUN printf '\n\n%s\n' '📦 [build] Installing misc utilities ###############################################'; \
    set -eux; \
    apt-get update; \
    apt-get install --no-install-recommends -y \
        bzip2 \
        curl \
        chromium \
        ffmpeg \
        git \
        gnupg \
        imagemagick \
        libimage-exiftool-perl \
        libfcgi-bin \
        libldap-common \
        libmagickwand-7.q16-10 \
        libmagickcore-7.q16-10-extra \
        libpng16-16 \
        libpq5 \
        libzip5 \
        nodejs \
        npm \
        openssl \
        procps \
        rsync \
        unzip \
        wget; \
    rm -rf /var/lib/apt/lists/*


# --------------------------------------------------------- Install dependancies
RUN printf '\n\n%s\n' '📦 [build] Installing dependencies #################################################'; \
    set -eux; \
    fetchDeps=" \
        # Dependency for bz2 \
        libbz2-dev \
        # Dependencies for gd \
        libfreetype6-dev  \
        libjpeg-dev\
        libpng-dev \
        libwebp-dev \
        # Build dependency for gmp \
        libgmp-dev \
        # Build dependency for imagick \
        libmagickwand-dev \
        # Build dependency for intl \
        libicu-dev \
        # Build dependency for ldap \
        libldap2-dev \
        # Build dependency for mbstring \
        libonig-dev\
        # Build dependancies for PostgreSQL \
        libpq-dev  \
        # Build dependancies for Redis \
        liblz4-dev \
        # Build dependencies for XML part \
        libxml2-dev \
        # Build dependencies for Zip \
        libzip-dev \
        # Misc build dependencies \
        libcurl4-openssl-dev \
        libevent-dev \
        libmcrypt-dev \
        libpq-dev \
        zlib1g-dev" ; \
    apt-get update ; \
    apt-get install --no-install-recommends -y ${fetchDeps}; \
    rm -rf /var/lib/apt/lists/*


# -------------------------------------- Install php-fpm-healthcheck & cachetool & pie
RUN printf '\n\n%s\n' '📦 [build] Installing php-fpm-healthcheck & cachetool & pie ########################'; \
    sed -i 's#^;pm.status_path = .*#pm.status_path = /status#g' /usr/local/etc/php-fpm.d/www.conf; \
    wget  --progress=dot:giga -O /usr/local/bin/php-fpm-healthcheck https://raw.githubusercontent.com/renatomefi/php-fpm-healthcheck/master/php-fpm-healthcheck; \
    mv /tmp/php-fpm-healthcheck /usr/local/bin/php-fpm-healthcheck; \
    chmod +x /usr/local/bin/php-fpm-healthcheck; \
    wget  --progress=dot:giga -O /tmp/cachetool.phar https://github.com/gordalina/cachetool/releases/latest/download/cachetool.phar; \
    mv /tmp/cachetool.phar /usr/local/bin/cachetool \
    chmod +x /usr/local/bin/cachetool; \
    wget  --progress=dot:giga -O /tmp/pie.phar https://github.com/php/pie/releases/latest/download/pie.phar; \
    mv /tmp/pie.phar /usr/local/bin/pie; \
    chmod +x /usr/local/bin/pie


# ------------------------------------------------------- Install php extensions \
RUN printf '\n\n%s\n' '🔧 [build] Compiling php extensions ################################################'; \
    php -m; \
    debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; \
    docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp; \
    docker-php-ext-configure ldap --with-libdir="lib/${debMultiarch}"; \
    docker-php-ext-install -j "$(nproc)" \
        bcmath \
        bz2 \
        exif \
        gd \
        gettext \
        gmp \
        intl \
        ldap \
        mbstring \
        pcntl \
        pdo_pgsql \
        pgsql \
        shmop \
        soap \
        sysvsem \
        zip ;


# ------------------------------------------------------ Install pie extensions
RUN printf '\n\n%s\n' '🔧 [build] Compiling pie extensions ################################################'; \
    php -m; \
    pie install --no-interaction --no-cache 'apcu/apcu'; \
    pie install --no-interaction --no-cache 'igbinary/igbinary:3.2.17RC1'; \
    pie install --no-interaction --no-cache 'imagick/imagick'; \
    pie install --no-interaction --no-cache phpredis/phpredis \
                --enable-redis-igbinary \
                --enable-redis-zstd --with-libzstd=yes \
                --enable-redis-lz4 --with-liblz4=yes && \
    docker-php-ext-enable \
        apcu \
        igbinary \
        imagick \
        redis; \
    php -m ;


# -------------------------------------------------------------- Install pageres
RUN printf '\n\n%s\n' '📦 [build] Installing pageres-cli ##################################################'; \
    npm install -g pageres-cli;


# ------------------------------------------------------------------ Big cleanup
RUN printf '\n\n%s\n' '🗑️ [build] Big cleanup##################################################'; \
    apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false ${fetchDeps}; \
    rm -rf /var/lib/apt/lists/* \
           /tmp/* \
           /var/tmp/* \
           /usr/share/doc/*


# ---------------------------------------------------------------- Configuration
RUN printf '\n\n%s\n' '⚙️ [setup] Final configuration ####################################################'
# Healthcheck
HEALTHCHECK --interval=1m --timeout=10s --start-period=1m --retries=3 \
    CMD ["env", "FCGI_CONNECT=localhost:9000", "php-fpm-healthcheck"]

# Patch pageres
COPY patch /tmp
RUN cd /usr/local/lib/node_modules/pageres-cli && patch -p0 < /tmp/pageres.patch && rm -f /tmp/pageres.patch

# Remove access log
RUN sed -i 's#^access.log = /proc/self/fd/2#access.log = /dev/null#g' /usr/local/etc/php-fpm.d/docker.conf

# Copy all rootfs files with configuration and others scripts
COPY rootfs/ /
RUN chmod 755 /etc/s6-overlay/s6-rc.d/*/run && \
chmod 755 /etc/s6-overlay/s6-rc.d/*/up && \
    chmod 755 /usr/local/bin/nc_*.sh

EXPOSE 9000
WORKDIR /var/www

ENTRYPOINT ["/init"]
