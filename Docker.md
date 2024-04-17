# Welcome to the Docker wiki!

```php
docker version     # Проверяет работоспособность dockr
docker help        # Показывает все команды
docker run --help  # Конкретная справка по команде
```
## Install Docker on Ubuntu 18.04
```php
sudo apt-get update
sudo apt-get install apt-transport-https
# Скачиваем и устанавливаем ключ
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -  
# Говорит, что хотим скачивать только стабильные версии
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update              # Обновление list repository
sudo apt-get install docker-ce   # Устанавливаем docker
sudo systemctl status docker     # Проверка, что docker engine "бежит"
docker -v
# Чтоб каждый раз не писать sudo перед docker. Затем нужно перегрузить сервер или перезойти
sudo usermod -aG docker $USER    // вместо $USER добавляется текущий пользователь
sudo service docker restart      // Перезапускаем сервис докер
```
[Get Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
## How to use Docker Image
```php
docker images                       # Просматривает все images 
docker image ls                     # аналогично предыдущему
docker run hello-world              # Скачивает и запускает image
docker search tomcat                # Поиск дистрибутива tomcat
docker pull tomcat                  # Скачивает дистр. tomcat (просто скачивает)
docker rmi [image name]             # Удаление image
docker tag uniqcle:v1 uniqcle:v2    # Создание копии image
```

## How to use Containers ##
```php
docker ps                                  # Показывает какие контейнеры сейчас бегут
docker ps -a                               # Показать все контейнеры, кот. когда-то бежали
docker ps -n 2                             # Выводит 2 последних запущенных контейнера
docker ps -l                               # Выводит последний запущенный контейнер
docker run -d --name port-export -p <port_on_host_machine>:<port_inside_container> image
docker run -it -p 1234:8080 tomcat         # Запускает контейнер tomcat интерактивно (-it) на порту 1234
docker run -d -p 1234:8080 tomcat          # Запускает "в фоне" 
docker run -d -p 7171:80 nginx             # Запускаем nginx с 80 порта
docker start [container name]              # Запуск контейнера, если он был остановлен
docker stop [container name]               # Остановка контейнера
docker rm   [container name]               # Удаление контейнера
docker exec -it [container name] /bin/bash # Заходим в сам контейнер
docker attach [container name]             # Также можно зайти
docker run -i -t ubuntu /bin/bash          # Запускаем конт. с Ubuntu и входим в него
docker run --name NameOfContainer -i -t ubuntu /bin/bash #Запускаем с новым именем
docker run --rm --name newNameContainer -it ubuntu:14.04 # ключ --rm указывает на то, что после завершения работы контейнер будет удален.
docker run -h uniq -it ubuntu bash        # инициализируем контейнер под своим именем (с флагом -h)
```

## How to use Demon Containers ##
```php
# Данный скрипт работает "в фоне"
docker run --name [ContainerNameDemon] -d  [image name]  /bin/bash -c "while true; do echo hello world; sleep 1; done" 
docker logs ContainerNameDemon             # Смотрим что бежит "в фоне"
docker logs --tail 10 [ContainerNameDemon] # Сколько последних записей хотим вывести. 10 последних записей
docker top [ContainerNameDemon]            # Показывает какие процессы запущены
docker inspect [ContainerNameDemon]        # Вся информация по контейнеру
docker inspect [ContainerID]               # Вся информация по контейнеру по ID
docker inspert [ContainerID] | grep MacAddress # Фильтрация инфы, но работает команда на Ubuntu (не под Windows)   
docker inspect --format='{{.State.Running}}' [ContainerNameDemon] # Информация по определенному формату
```
## Mounting Volume Containers ##
Host Data Volumes (Примонтированные директории хоста)

```
docker volume ls
docker volume create infos  # создаем volume
docker volume rm <volume>
```

Как процессу, запущенному внутри контейнера, получить доступ к файлам хост машины
```php
echo Hello! > hello           # Создаем файл 
# Монтируем в данном случае всю директорию, в кот. работаем. 
# -v Опция монтирования директории хоста
#До :  директория, которую монтируем, после : точка монтирования внутри контейнера
docker run -it --rm -v $(pwd):/home   ubuntu
docker run -it --rm -v /home:/home ubuntu:14.04 # Первый аргумент – откуда происходит монтирование, второй – куда. В приведенном примере директория /home доступна из контейнера.
```
Data Volume (Файловая система 1го запущенного контейнера. Данные не сохраняются)
```php
docker run -v /srv -it --rm ubuntu  # Для каждого контейнера создается свой Data Volume
```
Dedicated Data Volume Containers (Можно подключаться из др. контейнеров)
```php
# Сначала создаем Data Volume Container, с данными которыми мы работаем, в отличие от run он не стартует
docker create -v /srv --name store ubuntu 
# Запускаем новый контейнер и получаем доступ к томам, хранящимся в контейнере store, используя ключ --volumes-from
docker run -it --rm --volumes-from store ubuntu  
# Работаем с этим томом. 
echo 'testing' > /srv/message
# Запускать новый контейнер и заходить на этот том, там данные сохраняются
```
Docker никогда не удаляет data volumes, даже если контейнеры, которые их создали, удалены.
```php
docker volume ls -qf dangling=true                     # Для того чтобы посмотреть список осиротевших томов 
docker volume rm $(docker volume ls -qf dangling=true) # Для удаления таких томов 
```


## Creating Images via Commits ##
```php
apt-get update
apt-get -y install vim                     # Устанавливаем необходимые пакеты
docker commit [container name] uniqcle:v3  # Создание image из поправленного контейнера
docker commit -m="new message" --author="uniqcle" [container name] uniqcle:v3 # [container name] или id который поправили
```
еще пример
```php
# Создаем контейнер 
docker run -it --name myapp --hostname myapp ubuntu bash  # Создаем контейнер с hostname
apt-get update # Заходим в контейнер и обновляем пакеты
apt-get install cowsay # Ставим приложение
ln -s /usr/games/cowsay /usr/bin/cowsay # Устанавливаем симв. ссылку, чтобы не писать полный путь к приложению
cowsay "test"          # Запускаем приложение

# Создаем образ из контейнера (не важно работает контейнер или остановлен)
docker commit myapp uniqcle/myapp # Создаем образ с именем контейнера, кот. указывали при создании, а далее [имя пользователя]/[назв.прилож.на dockerhub] 
docker images # Просмотре всех образов
docker uniqcle/myapp cowsay "hi"  # Запускаем наш образ

#Запушим в DockerHub
docker login              # Заходим в докер
docker push uniqcle/myapp # пушим в репозиторий 
```

## Creating Images via Dockerfile ##
Создаем в любой папке ```touch Dockerfile```-> ```nano Dockerfile```

```php
#---------------------------------------------------------------------------
# Dockefile to build Docker Image of Apache WebServer running on Ubuntu
#---------------------------------------------------------------------------
// Скачиваем image
FROM ubuntu:16.04
MAINTAINER Andrey "uniqcle@yandex.ru"
// Устанавливаем apache
RUN apt-get -y update
RUN apt-get -y install apache2
// Делаем приложение
RUN echo 'Hello World from Docker!' > /var/www/html/index.html

// Запускам в фоновом режиме apache
CMD ["/usr/sbin/apache2ctl", "-D","FOREGROUND"]
// Открываем 80 порт
EXPOSE 80
```
``` docker build -t="uniqcle:v1" . ```

``` docker run -d -p 7777:80 uniqcle:v1 ```

еще пример
```php
FROM ubuntu

RUN apt-get update && apt-get install -y cowsay && ln -s /usr/games/cowsay /usr/bin/cowsay

ENTRYPOINT ["cowsay"]
```

Создаем образ
```docker build -t uniqcle/myapp .```

После запускаем без указания команды 
```docker run uniqcle/myapp "test"```
 

## Dockerfile Commands  

```php
CMD /bin/bash              # Параметры которые используются при запуске
CMD ["/bin/bash"]          # либо так 
ENTRYPOINT /bin/bash       # аналог CMD, только не переопределяется при запуске контейнера
WORKDIR /home              # аналог cd, директория в которую хотим попасть. Напр, cd home
ENV JAVA_HOME /var/lib/jvm # Создает переменные среды окружения
USER uniqcle               # Если нужно выполнять от имени пользователя
VOLUME /opt/project        # Подмонтирует к-л директории
ADD temp.txt /home         # Добавляет temp.txt в папку /home
COPY temp.txt /home        # ADD и COPY Делают практически одно и тоже. temp.txt должен находиться в той же папке что и Dockerfile
ONBUILD ADD . /app/src     # добавляет тригеры на image
```
В Dockerfile избегайте команд  apt-get upgrade и  apt-get dist-upgrade, оптимальный синтаксис команды для установки пакетов выглядит так:
```php
RUN apt-get update && apt-get install -y \
    bzr \
    cvs \
    git \
    mercurial \
    subversion
```
## Docker Network ## 
```php
docker network ls          # Смотрим какие сети докер есть
# none - взаимодействие с другими контейнерами невозможно, когда хотим изолировать сетевое взаимодействие
# host - когда сетевое устройство хоста переносится в контейнер
# bridge - по умолч., возможно сетевое взаимодействие между контейнерами
docker run -it --rm --name one ubuntu:latest # Запускаем 1-й контейнер
ifconfig                                     # Узнаем ip
apt-get update && apt-get install iproute2 net-tools inetutils-ping netcat -y # Если ifconfig сразу не заработает
ip route                                     # Узнаем ip маршрутизатора
docker run -it --rm --name two ubuntu:latest # Запускаем 2-й контейнер
nc -l -p 12345                               # На 2-м контейнере создаем подключение на порту 12345 и слушаем входящий
nc 172.17.0.3 12345                          # В первом 1-м контейнере подключаемся ко 2-му
```
Создание своей сети
```php
docker network create customname                    # Создаем свою собственную сеть
docker network inspect customname | more            # Анализируем параметры сети
docker run -it --name one --rm --network=customname [container image] # Создаем 1 контейнер и подключаем его к сети customname
docker run -it --name two --rm --network=customname [container image] # Создаем 2 контейнер и подключаем его к сети customname
ping two                                            # Обращаемся из 1го контейнеру ко 2-му
```
## Push to hub ##
```php
docker login                    # Заходим
docker logout                   # Выходим
# Для того, чтобы запушить у image должно быть имя. Создаем копию с именем
docker tag [container image] uniqcle/[container image]:[version]
docker push uniqcle/ubuntu:v3   # Пушим в репозиторий
```

## Docker Compose 
```php
docker-compose build   # Собрать контейнеры на основе Dockerfile
docker-compose build --no-cache
docker-compose up      # Поднять контейнеры в интерактивном режиме
docker-compose up -d   # Поднять контейнеры в режиме демона
docker-compose down    # "Убить" контейнеры
docker system prune -a # Удаление кэша
```
## Hello world
Создаем папку, запускаем в ней
```docker run hello-world```

## Образ Ubuntu 
Получаем образ Ubuntu и заходим внутрь контейнера
```docker run -it ubuntu bash```

## php + apache

```https://hub.docker.com/_/php/```
Создадим директорию проекта:

project
- src
- docker-compose.yml

```docker-compose.yml```

```
version: '3'

services:
  web:
    image: php:7.2-apache
    ports:
      - 80:80
    volumes:
      - ./src:/var/www/html
```
Создаем файл ```src/index.php``` в рабочей директории с содержимым:
```php
<?php
phpinfo();
```
Проверяем ```localhost/```
