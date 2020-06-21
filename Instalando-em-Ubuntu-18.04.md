## Adicionando repositórios para PHP7.4 e demais dependências 
```bash
apt install software-properties-common
add-apt-repository ppa:ondrej/php
add-apt-repository universe
add-apt-repository multiverse
apt update
apt upgrade
```

## Instalando LAMP
```bash
apt install wget unzip curl mysql-server git-core php7.4-cli php7.4-zip php7.4-mysql \
libapache2-mod-php7.4 php7.4-mbstring php7.4-xml php7.4-gd
```

## Instalando Composer
```bash
curl -sS https://getcomposer.org/installer |php
mv composer.phar /usr/local/bin/composer
```

## baixando o código
```bash
cd /var/www/html/
git clone https://github.com/Quijaua/seacole.git
cd seacole/
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan storage:link
chown -R www-data: ../seacole/
php artisan config:cache
php artisan migrate
a2enmod rewrite
a2dissite 000-default.conf
/etc/init.d/apache2 restart
```

Em /var/www/html/seacole/public/js/functions.js altere as duas variáveis do sistema