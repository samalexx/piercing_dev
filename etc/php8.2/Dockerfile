FROM php:8.2-apache

# Устанавливаем расширения
RUN docker-php-ext-install pdo_mysql mysqli

# Включаем mod_rewrite
RUN a2enmod rewrite

# Копируем скрипт запуска Apache
COPY ./etc/apache/apache-start.sh /usr/local/bin/apache-start.sh
RUN chmod +x /usr/local/bin/apache-start.sh

# Копируем и включаем конфиг ws
COPY ./etc/apache/conf-available/ws.conf /etc/apache2/conf-available/ws.conf
RUN a2enconf ws

# Отключаем дефолтный сайт
RUN a2dissite 000-default.conf

CMD ["apache-start.sh"]