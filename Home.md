Welcome to the install-composer-wordpress-to-bitrixvm wiki!

Install composer wordpress to BitrixVM

Установка через composer wordpress на BitrixVM.

***

#Установим виртуальную машину BitrixVM

#Подключаемся по SSH к серверу.

#Перед установкой отредактировать файл:

cat << EOF >> /etc/php.d/20-phar.ini

extension = phar.so

EOF

#Установить пакет unzip

yum install unzip

#Создадим временную папку для скачивания пакета

mkdir /home/bitrix/tmp/

#переместимся в папку с нашим проектом

cd /home/bitrix/tmp/ 

#скачиваем себе на сервер пакет установки Composer

curl -sS https://getcomposer.org/installer | php 

#перенесем данный файл в директорию /usr/local/bin/ для этого выполним команду

mv composer.phar /usr/local/bin/composer

#Все готово composer установлен на VMBitrix

#Далее для проверки установки выполним следующую команду

composer

# Создаем пользователя в MySQL

mysql

CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'PASSWORDwordpress';

CREATE DATABASE IF NOT EXISTS wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';

FLUSH PRIVILEGES;

\q

#Очистим дирректорию www куда будем устанавливать wordpress

rm -rf -R /home/bitrix/www/

#Создадим файл composer.json

cat << EOF >> /home/bitrix/composer.json

{

	"require": {

	 "johnpbloch/wordpress": ">=5.4",

		"wpackagist-plugin/woocommerce": "*",

		"wpackagist-plugin/elementor": "*"

	},

	"extra": {

	 "installer-paths": {

	 "www/wp-content/plugins/{$name}/": [

	 "type:wordpress-plugin"

	 ],

	 "www/wp-content/themes/{$name}/": [

	 "type:wordpress-theme"

	 ]

	 },

	 "wordpress-install-dir": "www"

	},

	"repositories": [

	 {

	 "type": "composer",

	 "url": "https://wpackagist.org"

	 }

	],

	"config": {

		"allow-plugins": {

			"johnpbloch/wordpress-core-installer": true,

			"composer/installers": true

		}

	}

}

EOF

#Переходим в проект /home/bitrix/

cd /home/bitrix/

#Запускаем установку

composer install

#Назначаем права на каталог /home/bitrix/www

chown bitrix:bitrix -R /home/bitrix/www/

#Переходим на вебсайт

http://91.228.221.107/

#Для завершения установки нужно указать данные для подключения к базе данных.

#В нашем случае это будет:

База Данных: wordpress

Пользователь: wordpress

Пароль: PASSWORDwordpress