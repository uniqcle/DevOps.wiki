### Installing LAMP  
 
```php
sudo su                          # Переход в режим супер пользователя. Затем ввод пароля
apt-get update                   # Обновление пакетов 
apt-get install apache2          # Установка вебсервера Apache
apache2  -v                      # Проверка установленной версии. Также проверить можно перейти на localhost/ в браузере.
service apache2 stop             # Остановка вебсервера Apache
service apache2 start            # Запуск вебсервера Apache
apt-get install mysql-server     # Установка БД MySQL. Установка пароля root для MySQL
mysql –V                         # Проверка установки
mysql –uroot –p                  # Работа с MySQL из командой строки. Пароль root
apt-get install php php-mcrypt php-mysql libapache2-mod-php7.0    # Установка php
```
*[Основные операции при использовании LAMP в Ubuntu 16.04](http://deepark.ru/post_12_%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D1%8B%D0%B5+%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D0%B8+%D0%BF%D1%80%D0%B8+%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B8+LAMP+%D0%B2+Ubuntu+16.04.html)

### Installing LEMP
Установка nginx, php, mysql в ОС Linux
```php
 
sudo apt-get update                    # Сначала обновляем репозиториии
sudo apt-get install nginx              
nginx –v                                
sudo apt-get install mysql-server      #Устанавливаем mysql. Пароль root
sudo apt-get install php7.0 php7.0-fpm php-mysql   #Устанавливаем php

#Если возникают проблемы с установкой, используем команды (иначе пропускаем):
sudo apt-add-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php7.0 php7.0-fpm
service php7.0-fpm status             # Проверка установки пакета php-fpm
```

## Settings LAMP/LEMP

### Local settings website LAMP

```php
sudo su                         # Переходим в режим супер пользователя
cd  /var/www                    # Переходим в папку var/www   там лежат сайты
mkdir  test-lamp.local          # Создаем папку с сайтом
nano index.php                  # Создаем файл index.php
cd  /etc/apache2/sites-available/  # Переходим к конфигурационным файлам, где апач их хранит
cp 000-default.conf  test-lamp.local.conf  # Копируем конфигурационный файл по умолч. 000-default.conf  в файл [имя сайта].conf

# Редактирование конфигурационного файла. 
# Server Name test-lamp.local   
# DocumentRoot  /var/www/test-lamp.local
nano test-lamp.local.conf 

a2ensite test-lamp.local       # Теперь необходимо сайт включить. Есть сайты доступные sites-available, а есть активированные (включенные)sites-enabled

nano /etc/hosts                # Теперь необходимо сайт включить в службе ДНС
# Также не забыть правки в файле hosts C:\Windows\System32\drivers\etc\  
# Все! В браузере вводим test-lamp.local/
```

### Local settings website LEMP
```php
sudo su                       # Переходим в режим супер пользователя
cd  /var/www                  # Переходим в папку var/www   там лежат сайты
mkdir  test-lemp.local        # Создаем папку с сайтом
nano index.php                # Создаем файл index.php
nano /etc/hosts               # Создаем настройку в файле hosts 127.0.0.1
cd /etc/nginx                 # Переходим к настройке конфигурации на сервере
cd  /etc/nginx/sites-available/  # Переходим к конфигурационным файлам, где nginx их хранит. Есть сайты доступные sites-available, а есть активированные (включенные)sites-enabled
cp default  test-lemp.local   # Создадим копию конфигурационного файла
nano test-lemp.local          # Подправляем файл с настройками
nginx -t                      # Проверяем настройки на валидность
#Теперь сайт необходимо активировать. Ln –s говорит, что нужно сделать ссылку на файл и поместить ее в следующую директорию
ln –s /etc/nginx/sites-available/test-lemp.local  /etc/nginx/sites-enabled/test-lemp.local/
Service nginx restart        # Далее необходимо перезагрузить вебсервер
```