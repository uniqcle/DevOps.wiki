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

