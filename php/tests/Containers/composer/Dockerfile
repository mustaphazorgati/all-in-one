FROM docker.io/library/composer:2@sha256:7300b1d7254fa3d1db0d6b30f006f7898fc768f28db6720607cb66e59566032f

RUN pecl bundle -d /usr/src/php/ext apcu \
 && docker-php-ext-install apcu