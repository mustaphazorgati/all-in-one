FROM docker.io/library/composer:2@sha256:d301f89c4b4af25be5c735b80cac42e3caaa06c638006b10fa81ab39c4d92646

RUN pecl bundle -d /usr/src/php/ext apcu \
 && docker-php-ext-install apcu