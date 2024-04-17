```
ip a # посмотреть сетевые интерфейсы и IP адреса им присвоенные
docker network ls                                # типы сетей в docker
```

### Тип сети Bridge ```--driver bridge```

тип сети по умолч. ```172.17.0.1/16``` Контейнеры имеют доступ наружу. Возможно сетевое взаимодействие между контейнерами по ip-адресам (только если сеть по-умолч.), если своя сеть создана то по DNS именам (```--name -NAME```) 

```
docker network create --driver bridge MyName      # создали сеть
docker run --net MyName nginx                     # запустили контейнер в сети
```

### Тип сети Host ```--drive host```

когда контейнеры создаются, они получают ip адрес хоста. Соответственно, чтобы подключиться, нужно просто указать ip адрес хоста и порт. Сетевое устройство хоста переносится в контейнер. Не может быть больше одной сети с типом host.

```
docker run nginx --network=host        # запуск образа с типом сети host
```

### Тип сети None ```--driver null```

Никак не подключается к контейнеру извне. Нет IP. Не сможет подключиться и локально. Но можем зайти на него и запустить к-л программы. Не может быть больше одной сети с типом null.

```
docker network create --driver null TestHost # Error response from daemon: only one instance of "null" network is allowed
docker run nginx --network=none        # запуск образа с типом сети none
```

### Тип сети ```macvlan``` и ```ipvlan```

```
macvlan
Сервер eth0: 172.16.10.2
Докер контейнер 1 eth0: 172.16.10.21
Докер контейнер 2 eth0: 172.16.10.22
mac адреса разные 

ipvlan
Сервер eth0: 172.16.10.3
Докер контейнер 1 eth0: 172.16.10.31
Докер контейнер 2 eth0: 172.16.10.32
mac адреса у всех одинаковые
```

### создаем/просматриваем/удаляем своей сети

```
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
