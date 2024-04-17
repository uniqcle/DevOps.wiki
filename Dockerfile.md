 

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

## Docker Compose 
```php
docker-compose build   # Собрать контейнеры на основе Dockerfile
docker-compose build --no-cache
docker-compose up      # Поднять контейнеры в интерактивном режиме
docker-compose up -d   # Поднять контейнеры в режиме демона
docker-compose down    # "Убить" контейнеры
docker system prune -a # Удаление кэша
```