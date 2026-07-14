FROM docker.m.daocloud.io/php:8.3.13-fpm
RUN apt-get update && apt-get install -y \
		libfreetype-dev \
		libjpeg62-turbo-dev \
		libpng-dev \
  && docker-php-ext-install mysqli pdo pdo_mysql \
	&& docker-php-ext-configure gd --with-freetype --with-jpeg \
	&& docker-php-ext-install -j$(nproc) gd \
  && docker-php-ext-install mysqli pdo pdo_mysql bcmath\
  && pecl install redis-5.3.7 \
  && docker-php-ext-enable redis \
  && pecl install xdebug-2.9.0 \
  && docker-php-ext-enable xdebug \
  && rm -rf /var/lib/apt/lists/*