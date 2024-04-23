
### Docker Compose
 
```php
docker-compose build   # Собрать контейнеры на основе Dockerfile
docker-compose build --no-cache
docker-compose up      # Поднять контейнеры в интерактивном режиме
docker-compose up -d   # Поднять контейнеры в режиме демона
docker-compose down    # "Убить" контейнеры
docker system prune -a # Удаление кэша
```