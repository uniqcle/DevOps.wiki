### Bridge
```
docker network create --drive bridge MyName
docker run --net MyName nginx
```

### Host
```
--drive host 
```

### None
```
--drive none 
```

```
ip a
docker network ls                                # типы сетей в docker
docker network create myNet                      # по умолч. создает с драйвером bridge
docker network create --driver host myNetHost    # должен быть только 1 host
docker network create --driver null myNetNull    # должен быть только 1 null
docker network inspect myNet                     # узнать что-то о сети

# создаем свою сеть 
docker network create -d bridge --subnet 192.168.10.0/24 --gateway 192.168.10.1 myNet192

# удаление
docker network rm myNet myNet192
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
