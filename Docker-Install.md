### Установка через скрипт 

> ```https://docs.docker.com/engine/install/debian/```

```
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Добавляем пользователя uniqcle в гр. docker
useradd -m -s /bin/bash uniqcle  
usermod -aG docker uniqcle
id uniqcle              # просмотр групп
su - uniqcle            # смена пользователя

systemctl status docker
```

### Port Mapping Управление портами

```
# apache2
docker pull php:7.2-apache
docker run -v c:\docker\:/var/www/html/ -p 80:80 php:7.2-apache

#nginx 
docker run -v c:\docker\:/var/www/html/ -p 80:80 nginx
docker run -d --name nginx2 -p 8080:80 nginx
/usr/share/nginx/html
echo "nginx 1" > test.html

# запуск БД
docker run -p 3306:3306 -d --rm -e MYSQL_ROOT_PASSWORD="123" mysql

docker run -it  --rm mysql mysql -hsome-mysql -uroot -p
docker ps 
docker inspect 0dc2dc49d58f  # IP 172.17.0.2 для дальнейших настроек cms
```

docker system prune -a --volumes # удаление всего вместе с volumes 

### Environment Variables переменные

```
docker run --name umysql -e MYSQL_ROOT_PASSWORD=123 -d mysql
docker exec -it <containerID> /bin/bash
mysql -u root -p

env  # просмотр переменных
export TEST_VAR=blabla  # добавление переменных

docker exec -it umysql mysql -uroot -p    # входим
```

### Volumes 

```
docker volume ls

# host volumes 
docker run -v /opt/mysql_data:/var/lib/mysql mysql 
docker run -v /opt/app_conf:/etc/app/configs app

# anonymous volumes
docker run -v /var/lib/mysql mysql # на хосте /var/lib/docker/volumes/HASH/_data
docker run -v /etc/app/configs app # на хосте /var/lib/docker/volumes/HASH/_data

# named volumes 
docker run -v mysql_data:/var/lib/mysql mysql # на хосте /var/lib/docker/volumes/mysql_data/_data
docker run -v app_conf:/etc/app/configs app # на хосте /var/lib/docker/volumes/app_conf/_data

#nginx 
docker run --name web -p 80:80 -d -v c:\docker\:/usr/share/nginx/html nginx
```

<details>
<summary> пример с неск.volumes </summary> 

```
# ставим nextcloud 
docker run -d \
-v nextcloud:/var/www/html \
-v apps:/var/www/html/custom_apps \
-v config:/var/www/html/config \
-v data:/var/www/html/data \
nextcloud

# смотрим nextcloud  apps  config data
/var/lib/docker/volumes/
```

</details> 