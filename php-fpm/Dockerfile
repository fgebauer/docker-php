# syntax=docker/dockerfile:1.2

### ---------------------------base--------------------------------------
### Build the base Debian image that will be used in every other image
ARG DEBIAN_VERSION="bookworm-slim"
FROM debian:$DEBIAN_VERSION as base

ARG DEBIAN_FRONTEND=noninteractive

RUN ls -l $(which dpkg-split) && ls -l $(which dpkg-deb)
RUN for item in dpkg-split dpkg-deb; do \
  if [ ! -f /usr/sbin/$item ]; then \
    ln -sf /usr/bin/$item /usr/sbin/$item; \
  fi; \
done
RUN for item in tar rm; do \
  if [ ! -f /usr/sbin/$item ]; then \
    ln -sf /bin/$item /usr/sbin/$item; \
  fi; \
done

RUN ls -l /usr/sbin/dpkg-split /usr/sbin/dpkg-deb /usr/sbin/tar /usr/sbin/rm

ENV TZ Europe/Berlin
ENV LC_ALL en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US:en

# Pull in Debian security updates for packages already in the base image;
# debian:bookworm-slim is only refreshed every few weeks.
RUN apt -qq update && apt -qq -y upgrade
RUN apt -qq install --no-install-recommends --no-install-suggests -y \
    lsb-release \
    tzdata \
    locales \
    ca-certificates \
    bzip2 \
    curl

# set locale
RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# en_GB.UTF-8 UTF-8/en_GB.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# de_DE.UTF-8 UTF-8/de_DE.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# en_IE.UTF-8 UTF-8/en_IE.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# es_ES.UTF-8 UTF-8/es_ES.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# fr_FR.UTF-8 UTF-8/fr_FR.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# it_IT.UTF-8 UTF-8/it_IT.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# pl_PL.UTF-8 UTF-8/pl_PL.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# ru_RU.UTF-8 UTF-8/ru_RU.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# tr_TR.UTF-8 UTF-8/tr_TR.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# uk_UA.UTF-8 UTF-8/uk_UA.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# zh_CN.UTF-8 UTF-8/zh_CN.UTF-8 UTF-8/' /etc/locale.gen && \
    sed -i -e 's/# ar_EG.UTF-8 UTF-8/ar_EG.UTF-8 UTF-8/' /etc/locale.gen && \
    locale-gen
#END base

### ---------------------------s6-overlay--------------------------------------
FROM base AS s6-overlay
ARG S6_OVERLAY_VERSION=3.2.1.0

RUN apt -qq update
RUN apt -qq install --no-install-recommends --no-install-suggests -y \
    xz-utils

# determine the archticture for s6-overlay dowwnload
RUN set -eux; \
    case $(uname -m) in \
        x86_64  ) export S6_OVERLAY_ARCH='x86_64' ;; \
        aarch64 ) export S6_OVERLAY_ARCH='aarch64' ;; \
        arm64   ) export S6_OVERLAY_ARCH='aarch64' ;; \
        armhf   ) export S6_OVERLAY_ARCH='armhf'   ;; \
        arm*    ) export S6_OVERLAY_ARCH='arm'     ;; \
        i4*     ) export S6_OVERLAY_ARCH='i486'    ;; \
        i6*     ) export S6_OVERLAY_ARCH='i686'    ;; \
        riscv64 ) export S6_OVERLAY_ARCH='riscv64' ;; \
        s390*   ) export S6_OVERLAY_ARCH='s390x'   ;; \
        *       ) export S6_OVERLAY_ARCH='x86_64'  ;; \
    esac; \
    curl -L https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch.tar.xz  \
        --output /tmp/s6-overlay-noarch.tar.xz ; \
    curl -L https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz  \
        --output /tmp/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz ; \
    mkdir -p /tmp/s6/ ; \
    tar -C /tmp/s6/ -Jxpf /tmp/s6-overlay-noarch.tar.xz ; \
    tar -C /tmp/s6/ -Jxpf /tmp/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz ;
#END s6-overlay

### ---------------------------jwilder-dockerize--------------------------------------
FROM golang:1.27-bookworm AS jwilder-dockerize

RUN apt -qq update
RUN apt -qq install --no-install-recommends --no-install-suggests -y \
    git \
    openssl

WORKDIR /go/src/github.com/jwilder/dockerize
ARG DOCKERIZE_VERSION="v0.15.2"
RUN git clone --depth 1 --branch "$DOCKERIZE_VERSION" https://github.com/jwilder/dockerize.git .

ENV GO111MODULE=on
RUN go mod tidy
RUN go install

#END jwilder-dockerize

### ---------------------------php-base--------------------------------------
FROM base AS php-base
ARG PHP_VERSION="8.5"
# TARGETPLATFORM is Docker buildx's target platform (e.g. linux/arm64 or linux/amd64)
ARG TARGETPLATFORM

SHELL ["/bin/bash", "-c"]

# PHP comes from packages.sury.org. PHP 8.1 is EOL upstream (no php.net releases);
# Sury backports security fixes into its 8.1.34-N revisions instead (e.g. 8.1.34-13
# carries the fixes from 8.2.36). Rebuilds pick these up automatically.
RUN install -d /etc/apt/keyrings && \
    curl -fsSL https://packages.sury.org/php/apt.gpg --output /etc/apt/keyrings/php.gpg && \
    echo "deb [signed-by=/etc/apt/keyrings/php.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list

RUN apt -qq update
RUN apt -qq install --no-install-recommends --no-install-suggests -y \
    file \
    ghostscript \
    imagemagick \
    graphicsmagick \
    mariadb-client

# The number of permutations of php packages available on each architecture because
# too much to handle, so has been codified here instead of in obscure logic
# json is part of the core package and xmlrpc comes from PECL from php8.0 onward
ENV php81_amd64="apcu bcmath bz2 curl cli common fpm gd fileinfo imagick intl ldap mbstring memcached mysql opcache pgsql readline redis soap sqlite3 uploadprogress xml xmlrpc yaml zip"
ENV php81_arm64=$php81_amd64

ENV php82_amd64=$php81_amd64
ENV php82_arm64=$php82_amd64

ENV php83_amd64=$php81_amd64
ENV php83_arm64=$php83_amd64

ENV php84_amd64=$php81_amd64
ENV php84_arm64=$php84_amd64

# As of php8.5 Zend OPcache is compiled into the php8.5-cli/php8.5-fpm SAPIs;
# there is no php8.5-opcache package in the sury.org repo.
ENV php85_amd64="apcu bcmath bz2 curl cli common fpm gd fileinfo imagick intl ldap mbstring memcached mysql pgsql readline redis soap sqlite3 uploadprogress xml xmlrpc yaml zip"
ENV php85_arm64=$php85_amd64

RUN targetarch=${TARGETPLATFORM#linux/}; \
    pkgvar=php${PHP_VERSION//.}_${targetarch}; \
    pkgs=$(echo ${!pkgvar} | awk -v v="php$PHP_VERSION" ' BEGIN {RS=" "; }  { printf "%s-%s ",v,$0 ; }' ); \
    [[ ${pkgs// } != "" ]] && (apt-get -qq install --no-install-recommends --no-install-suggests -y $pkgs || exit $?)

RUN apt-get -qq autoremove -y
RUN apt-get -qq autoremove && apt-get -qq clean -y && rm -rf /var/lib/apt/lists/*
RUN update-alternatives --set php /usr/bin/php${PHP_VERSION}
RUN ln -sf /usr/sbin/php-fpm${PHP_VERSION} /usr/sbin/php-fpm
RUN mkdir -p /run/php && chown -R www-data:www-data /run

# copies from s6-overlay build stage
COPY --from=s6-overlay /tmp/s6/ /

# copies from jwilder-dockerize build stage
COPY --from=jwilder-dockerize /go/bin/dockerize /usr/local/bin


# files
ADD php-files/etc/php/$PHP_VERSION/ /etc/php/$PHP_VERSION/
ADD s6-files /
ADD misc-files /

# add unprivileged user and group (can be overridden at runtime via WWW_UID/WWW_GID env vars)
ARG UID=1000
ARG GID=1000
RUN groupadd -r -g $GID www
RUN useradd  -r -g $GID -G root,www-data --no-log-init \
    -d /var/www -s /bin/bash -u $UID www

# Make init-user.sh executable
RUN chmod +x /usr/local/bin/init-user.sh
#END php-base

### ---------------------------php-prod--------------------------------------
### Build php-prod from php-base as a single layer
### There aren't any differences
FROM scratch AS prod

ENV TZ Europe/Berlin
ENV LC_ALL en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US:en

COPY --from=php-base / /

# exposes port
EXPOSE 9000

# sets default entrypoint
ENTRYPOINT ["/init"]
#END php-prod