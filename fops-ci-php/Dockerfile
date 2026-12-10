ARG FOPS_IMAGE_VERSION
ARG NODE_IMAGE=node:26-trixie
ARG NODE_MIN_VERSION=26.15.0
ARG CDPX_IMAGE=ghcr.io/inem0o/cdpx:0.3.1@sha256:91e49d374273999fba9db985fb3cd6710b766a85cd9b7f60f1011dc0f62f81b6

FROM ${CDPX_IMAGE} AS cdpx

FROM ${NODE_IMAGE} AS node

FROM composer/composer:2-bin AS composer
FROM mlocati/php-extension-installer:latest AS php_extension_installer

FROM php:${FOPS_IMAGE_VERSION}-cli


#
# PHP deps
#


COPY --from=php_extension_installer --link /usr/bin/install-php-extensions /usr/local/bin/

RUN apt-get update && apt-get install -y --no-install-recommends \
    openssh-client \
    git \
    bash \
    libxslt1-dev \
    libpng-dev \
    libicu-dev \
    libzip-dev \
    libbz2-dev \
    file \
    curl \
    make \
    sudo \
    ca-certificates \
    rsync \
    jq \
    python3 \
    && rm -rf /var/lib/apt/lists/* \
    && set -eux; \
    install-php-extensions \
        intl \
        zip \
        apcu \
        opcache \
        sockets \
        xsl \
        gd \
        bz2 \
        bcmath \
        fileinfo \
        pcntl \
        pcov \
        pdo \
        pdo_mysql \
        soap \
        redis \
        amqp



COPY --link ./php.ini $PHP_INI_DIR/conf.d/

ENV COMPOSER_ALLOW_SUPERUSER=1
ENV PATH="${PATH}:/root/.composer/vendor/bin"
ENV CASTOR_DISABLE_VERSION_CHECK=1
COPY --from=composer --link /composer /usr/bin/composer

ARG FOPS_IMAGE_VERSION
ARG CASTOR_VERSION=v1.9.0
ARG CASTOR_SHA256=2f5feb73a96714cc31c73979be9c6d78c320ce3ef543163d243d9123de61e59f
# Castor 1.9 requires PHP >=8.4.1; retain the compatible PHAR on PHP 8.3.
ARG CASTOR_VERSION_PHP_83=v1.5.0
ARG CASTOR_SHA256_PHP_83=379fa31b4c4b13a69a18a92b073bdfcf2606807baadb70909435ca2166c4c015

RUN set -eux; \
    if [ "$FOPS_IMAGE_VERSION" = "8.3" ]; then \
        CASTOR_VERSION="$CASTOR_VERSION_PHP_83"; \
        CASTOR_SHA256="$CASTOR_SHA256_PHP_83"; \
    fi; \
    curl "https://github.com/jolicode/castor/releases/download/$CASTOR_VERSION/castor.linux-amd64.phar" -Lfso /usr/bin/castor; \
    echo "$CASTOR_SHA256  /usr/bin/castor" | sha256sum -c -; \
    chmod 755 /usr/bin/castor; \
    castor --version

#
# Nodes deps
#
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    tar \
    gzip \
    && rm -rf /var/lib/apt/lists/*

COPY --from=node /usr/lib /usr/lib
COPY --from=node /usr/local/lib /usr/local/lib
COPY --from=node /usr/local/include /usr/local/include
COPY --from=node /usr/local/bin /usr/local/bin

ENV PATH="/usr/local/lib/node_modules/.bin:${PATH}"

ARG NODE_MIN_VERSION
RUN set -eu; \
    actual="$(node -p 'process.versions.node')"; \
    echo "Node.js ${actual} (minimum ${NODE_MIN_VERSION})"; \
    test "${actual%%.*}" = "${NODE_MIN_VERSION%%.*}"; \
    dpkg --compare-versions "$actual" ge "$NODE_MIN_VERSION"; \
    npm --version; \
    npx --version


#
# Docker client deps
#



RUN apt-get update
RUN apt-get install -y ca-certificates curl
RUN install -m 0755 -d /etc/apt/keyrings
RUN curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
RUN chmod a+r /etc/apt/keyrings/docker.asc

RUN echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null
RUN apt-get update

RUN apt-get install -y docker-ce-cli docker-buildx-plugin docker-compose-plugin




#
# Tools / System
#

RUN apt-get update && apt-get install -y --no-install-recommends \
    libnss3-tools \
    && rm -rf /var/lib/apt/lists/* \
    && set -eux; \
    mkdir -p /root/.pki/nssdb \
    && certutil -d /root/.pki/nssdb -N


# cdpx embedded bundle
# Invoke the real installer path so the embedded bundle root stays independent
# from the destination symlink.
COPY --from=cdpx /opt/cdpx /opt/cdpx

RUN set -eux; \
    /opt/cdpx/bin/embedded-install --link /usr/local/bin/cdpx; \
    cdpx --version; \
    php -S 127.0.0.1:8099 -t /opt/cdpx/site-packages \
        >/tmp/cdpx-smoke-server.log 2>&1 & \
    server_pid=$!; \
    trap 'cdpx session stop >/dev/null 2>&1 || true; kill "$server_pid" 2>/dev/null || true' 0; \
    attempts=0; \
    until curl -fsS http://127.0.0.1:8099/cdpx/__init__.py >/dev/null; do \
        attempts=$((attempts + 1)); \
        [ "$attempts" -lt 50 ]; \
        sleep 0.1; \
    done; \
    eval "$(cdpx session start \
        --run-id fops-ci-image-smoke \
        --authority observation \
        --origins 'http://127.0.0.1:8099' \
        --ttl 60 \
        --export)"; \
    cdpx goto http://127.0.0.1:8099/cdpx/__init__.py >/dev/null; \
    cdpx wait body >/dev/null; \
    cdpx session stop >/dev/null; \
    kill "$server_pid"; \
    wait "$server_pid" 2>/dev/null || true; \
    rm -f /tmp/cdpx-smoke-server.log; \
    trap - 0


COPY --from=gitlab/glab:latest /usr/bin/glab /usr/local/bin/glab
