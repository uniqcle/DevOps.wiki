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