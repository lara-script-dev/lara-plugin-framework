# CI only: the official CLI image for the matrix PHP version plus what Composer needs (git for
# VCS sources, unzip for dist archives) and the Composer binary from its official image. Every
# base is pinned by digest; PHP_VERSION picks the stage (declared before the first FROM so it
# is visible to every FROM).
ARG PHP_VERSION
FROM php:8.2.36-cli@sha256:1d8c35f82a26f80a10e03d990509f9d29976070bce2a88a2f3c5fb6462ec40be AS php-8.2
FROM php:8.3.37-cli@sha256:551a1dc058a0670db918a6e2fd1de70a124591dc057e3262f7573bd6111af9a8 AS php-8.3
FROM php:8.4.28-cli@sha256:1afd622efcdd7623feca3562344097fb60c8078926e9961679f0c54657fac603 AS php-8.4

FROM php-${PHP_VERSION}

RUN apt-get update \
    && apt-get install -y --no-install-recommends git unzip \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2@sha256:af98f42dfff7c68ba8d53c2164fd9fde1087b7d449514baa38c418b1f6bc4bac /usr/bin/composer /usr/bin/composer
