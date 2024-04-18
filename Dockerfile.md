 

### Dockerfile Commands  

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


<details>
<summary> nginx dockerfile </summary>

```
FROM ubuntu:22.04
LABEL author=uniqcle
RUN apt-get update
RUN apt-get install nginx -y
EXPOSE 80
EXPOSE 443/tcp
CMD ["nginx", "-g", "daemon off;"]  
```

</details>

<details>
<summary> apache2 dockerfile </summary> 

```
FROM ubuntu:22.04
LABEL author=uniqcle
RUN apt-get update
RUN apt-get install apache2 -y
EXPOSE 80
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

```
docker run --rm -d --name containera -p 80:80 -v c:\docker\files\:/var/www/html imagea:v1
```

</details>

### Сборка

```
docker build -t myimage:v01 .              # устанавливаем с версией
docker build .                       # устанавливаем без версии
docker tag <image id> mydocker:v01   # потом устанавливаем название image

docker images                        # просмотр всех образов
docker image inspect mydocker:v01

docker run --rm --name mydocker_container mydocker:v01 # запуск image -d
docker run -it --rm --name myimageit myimage:v01 /bin/bash  # запуск в it режиме

docker rmi mydocker:v01 # удаление
```





### Docker Compose
 
```php
docker-compose build   # Собрать контейнеры на основе Dockerfile
docker-compose build --no-cache
docker-compose up      # Поднять контейнеры в интерактивном режиме
docker-compose up -d   # Поднять контейнеры в режиме демона
docker-compose down    # "Убить" контейнеры
docker system prune -a # Удаление кэша
```