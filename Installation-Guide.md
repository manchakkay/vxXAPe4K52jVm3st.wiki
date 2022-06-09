# Инструкция по установке CMS

## 1 - Установка PHP и Nginx

### 1.1 - PHP и библиотеки
Подключение репозитория с явным версионированием PHP и актуальными версиями и установка PHP с дополнениями
```sh
sudo apt install software-properties-common && sudo add-apt-repository ppa:ondrej/php -y && sudo add-apt-repository ppa:ondrej/nginx -y
sudo apt-get -y install php8.1 php8.1-bcmath php8.1-ctype php8.1-fileinfo php8.1-json php8.1-mbstring php8.1-pdo php8.1-tokenizer php8.1-xml php8.1-curl php8.1-mysql
```

Установка библиотек для сжатия изображений
```sh
sudo apt-get -y install jpegoptim optipng pngquant gifsicle webp
sudo npm install -g svgo@1.3.2
```
  
Установка библиотек для кодирования изображений в современные форматы
```sh
sudo apt-get -y install imagemagick php8.1-imagick libavif-dev libgd-dev
```

### 1.2 - PHP-FPM и Nginx

Установка PHP-FPM и Nginx из дистрибутива
```shell
sudo apt-get -y install php8.1-fpm nginx
```

Установка официального репозитория Nginx
```shell
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring

curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/mainline/ubuntu `lsb_release -cs` nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list

echo -e "Package: *\nPin: origin nginx.org\nPin: release o=nginx\nPin-Priority: 900\n" \
    | sudo tee /etc/apt/preferences.d/99nginx
```

Обновление Nginx до актуальной версии
```shell
sudo apt update
sudo apt install nginx
```

## 2 - Настройка PHP-FPM и Nginx
### 2.1 Конфигурация Nginx: 
`/etc/nginx/nginx.conf`
```shell
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
	worker_connections 768;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	keepalive_timeout 65;
	types_hash_max_size 2048;
	client_max_body_size 100M;

	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	##
	# SSL Settings
	##

	ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;

	##
	# Logging Settings
	##

	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	##
	# Gzip Settings
	##

	gzip on;

	##
	# Virtual Host Configs
	##

	include /etc/nginx/conf.d/*.conf;
	include /etc/nginx/sites-enabled/*;
}
```

### 2.2 Конфигурация PHP-FPM 
`/etc/php/8.1/fpm/php.ini`

```shell
# Изменить строчки
post_max_size = 100M
upload_max_filesize = 100M
max_file_uploads = 50
```

### 2.3 Конфигурация сайта: 
`/etc/nginx/sites-available/default`

```shell

server {
	server_name site.com;

	# Хедеры
	add_header X-Frame-Options "SAMEORIGIN";
	add_header X-XSS-Protection "1; mode=block";
	add_header X-Content-Type-Options "nosniff";
	# Кодировка сервера
	charset utf-8;

	# Конфигурация SSL
	listen 443 default ssl default_server http2;
	listen [::]:443 ssl default_server http2 ipv6only=on;

	# Корневная папка сервера 
	root /var/www/html/REPO/public/;
	# Первичные файлы
	index index.html index.html index.php;
	# Страница ошибки
	error_page 404 /index.php;

	# Максимальный размер файла
	client_max_body_size 100M;

	# Обработка запросов, включая Query
	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}

	# Работа с FastCGI
	location ~ \.php$ {
	    include snippets/fastcgi-php.conf;
	    add_header Access-Control-Allow-Origin *;
	
	# Настройки PHP-FPM 
	    fastcgi_pass unix:/run/php/php8.1-fpm.sock;
            include fastcgi_params;
	}

	# Настройки кэша
	location ~* \.(woff2|woff|eot|ttf|svg)$ {
		expires 30d;
		add_header Cache-Control "public, no-transform";
	}

	# Не записывать robots и favicon в логи
        location = /robots.txt  { access_log off; log_not_found off; }

	# Запрет на доступ в сторонние места
	location ~ /\.(?!well-known).* {
        deny all;
    }

    # Сертификат SSL (для HTTPS)
    ssl_certificate /etc/letsencrypt/live/fbki.isu.ru/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/fbki.isu.ru/privkey.pem; # managed by Certbot
    # HTTP 2
    ssl_ciphers EECDH+CHACHA20:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;
    add_header Strict-Transport-Security "max-age=15768000" always;
}


server {
    if ($host = site.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80 default_server;
    listen [::]:80 default_server;
    server_name site.com
    return 404; # managed by Certbot
}

``` 

### 2.4 Установка SSL-сертификата
```shell
sudo ufw allow ssh
sudo apt-get install certbot python3-certbot-nginx

sudo ufw allow 'Nginx Full'
sudo ufw delete allow 'Nginx HTTP'
sudo certbot --nginx -d site.com -d www.site.com
```

# 3 - Настройка базы данных и Node.js

### 3.1 - База данных

Установка MySQL
```shell
sudo apt update
sudo apt -y install mysql-server
```
Установка пароля   
Пароль для root в примере - `00000000`  
Пароль для сайта в примере - `88888888`
```shell
sudo mysql_secure_installation

sudo su
mysql

ALTER USER 'root'@'localhost' IDENTIFIED WITH sha256_password BY '00000000';
CREATE USER 'fbki_db_user'@'localhost' IDENTIFIED WITH sha256_password BY '88888888';
FLUSH PRIVILEGES;

CREATE DATABASE fbki_isu_ru;

GRANT ALL PRIVILEGES ON *.* TO 'fbki_db_user'@'localhost' WITH GRANT OPTION;
```

Вход в БД
```shell
mysql -u root -p
```

Драйвер для БД
```shell
sudo apt-get -y install php8.1-mysql
```
### 3.2 - NPM

```
sudo apt-get install -y xz-utils
sudo curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g npm@latest
```

## 4 - Размещение сайта

### 4.1 - Composer и репозиторий
Composer
```shell
sudo curl -s https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

composer diagnose
```
Получение репозитория
```shell
cd /var/www/html

# Версия для разработчика
sudo git clone -b dev https://github.com/AUTHOR/REPO.git
# Версия для подготовки к выпуску
sudo git clone -b alpha https://github.com/AUTHOR/REPO.git
# Продакшн версия
sudo git clone -b main https://github.com/AUTHOR/REPO.git
```

Установка пакетов
```shell
composer install
```
### 4.2 - Настройка сайта: 
`/var/www/html/REPO/.env`
```shell
APP_NAME=fbki-isu-ru
APP_ENV=local
APP_KEY= # Сгенерируется автоматически
APP_DEBUG=true # true - режим отладки
APP_URL=https://site.com

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=fbki_isu_ru
DB_USERNAME=fbki_db_user
DB_PASSWORD=88888888

DB_CONNECTION_IMPORT=mysql
DB_HOST_IMPORT=127.0.0.1
DB_PORT_IMPORT=3306
DB_DATABASE_IMPORT=wp_dump
DB_USERNAME_IMPORT=fbki_db_user
DB_PASSWORD_IMPORT=88888888

BROADCAST_DRIVER=log
CACHE_DRIVER=file
QUEUE_CONNECTION=database
SESSION_DRIVER=database
SESSION_LIFETIME=120
STORAGE_FOLDER=files

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=mailhog
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=null
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

ADMIN_USER_EMAIL=# Почта для входа системного администратора
ADMIN_USER_PASS=# Пароль для входа системного администратора
```
### 4.3 - Первичная настройка
```shell
npm run development
php artisan key:generate
php artisan storage:link

# Если нужен Telescope - средство отладки
php artisan telescope:install

# Ссылка на папку, если storage:link не сработал и папка public/files не появилась
ln -sr ./storage/app/public ./public/files
```
### 4.4 - Миграция БД
```shell
cd /var/www/html/REPO
npm run hard-update
```
### 4.5 - Права в файловой системе
```shell
sudo usermod -aG "www-data" "user"
sudo usermod -aG "www-data" "www-data"

sudo find -L "/var/www/html/REPO" -type d -not -path "*/vendor/*" -not -path "*/node_modules/*" -exec setfacl --default -m g::rwX {} \;
sudo find -L "/var/www/html/REPO" -type f -not -path "*/vendor/*" -not -path "*/node_modules/*" -exec chmod 664 {} \;

sudo find -L "/var/www/html/REPO" -type f -not -path "*/vendor/*" -not -path "*/node_modules/*" -exec chown "user":"www-data" {} \;
sudo find -L "/var/www/html/REPO" -type d -not -path "*/vendor/*" -not -path "*/node_modules/*" -exec chmod 2775 {} \;

sudo find -L "/var/www/html/REPO" -type d -not -path "*/vendor/*" -not -path "*/node_modules/*" -exec chown "user":"www-data" {} \;
```
Проверьте, что сайт может как создавать, так и удалять файлы  
Если одно из этого невозможного, сначала введите команды ниже, затем повторите команды сверху
```shell
sudo usermod -a -G www-data www-data
sudo chown -R $USER:www-data /var/www/html/REPO
sudo chgrp -R www-data /var/www/html/REPO

sudo find /var/www/html/REPO -type f -exec chmod 664 {} \;
sudo find /var/www/html/REPO -type d -exec chmod 775 {} \;

cd /var/www/html/REPO
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache

sudo setfacl -R -d -m g::rwx storage
sudo setfacl -R -d -m g::rwx bootstrap/cache
```
### 4.6 - Установка автозапуска очереди обработки
Установка supervisor
```shell
sudo apt-get install -y supervisor
cd /etc/supervisor/conf.d
sudo touch fbki-worker.conf
sudo nano fbki-worker.conf
```
Конфигурация supervisor: `/etc/supervisor/conf.d/fbki-worker.conf`
```shell
[program:fbki-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/html/fbki-isu-ru/artisan queue:work --sleep=3 --tries=10 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=user
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/html/fbki-isu-ru/storage/logs/worker.log
stopwaitsecs=3600
```
Запуск supervisor
```shell
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start fbki-worker:*
```

Установка окончена, поздравляем 😎✊
