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
