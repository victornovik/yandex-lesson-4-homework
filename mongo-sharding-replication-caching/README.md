# mongo-sharding-replication-caching

## 1. Запуск

Команды выполняем в PowerShell из папки `mongo-sharding-replication-caching`.

```powershell
docker compose up -d --build
```

## 2. Инициализация replica set

```powershell
# Инициализируем replica set сервера конфигураций
docker compose exec configSrv mongosh --port 27017 --eval "rs.initiate({_id:'config_server',configsvr:true,members:[{_id:0,host:'configSrv:27017'}]})"

# Инициализируем replica set шардов (по 3 реплики, shardX-1 — primary)
docker compose exec shard1-1 mongosh --port 27018 --eval "rs.initiate({_id:'shard1',members:[{_id:0,host:'shard1-1:27018',priority:2},{_id:1,host:'shard1-2:27018'},{_id:2,host:'shard1-3:27018'}]})"
docker compose exec shard2-1 mongosh --port 27019 --eval "rs.initiate({_id:'shard2',members:[{_id:0,host:'shard2-1:27019',priority:2},{_id:1,host:'shard2-2:27019'},{_id:2,host:'shard2-3:27019'}]})"
docker compose exec shard3-1 mongosh --port 27020 --eval "rs.initiate({_id:'shard3',members:[{_id:0,host:'shard3-1:27020',priority:2},{_id:1,host:'shard3-2:27020'},{_id:2,host:'shard3-3:27020'}]})"
```

## 3. Инициализация шардирования и наполнение данными

```powershell
# Добавляем шарды и включаем шардирование somedb.helloDoc
docker compose exec mongos_router mongosh --port 27021 --eval "sh.addShard('shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018'); sh.addShard('shard2/shard2-1:27019,shard2-2:27019,shard2-3:27019'); sh.addShard('shard3/shard3-1:27020,shard3-2:27020,shard3-3:27020'); sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', {name:'hashed'})"

# Заполняем БД данными, они должны разложиться по шардам
docker compose exec mongos_router mongosh --port 27021 --eval "for (let i = 0; i < 1000; i++) db.getSiblingDB('somedb').helloDoc.insertOne({age: i, name: 'ly' + i})"
```

## 4. Проверка шардирования и репликации

1. Открываем http://localhost:8080
2. В ответе должно быть три шарда, 1000 документов в `helloDoc` и `"cache_enabled": true`.
3. Проверяем состояние кластера и репликацию

```powershell
docker compose exec mongos_router mongosh --port 27021 --quiet --eval "sh.status()"

# Смотрим репликацию в каждом шарде. Там должно быть 3 реплики (1 PRIMARY и 2 SECONDARY).
docker compose exec shard1-1 mongosh --port 27018 --quiet --eval "rs.status().members.map(m => m.name + ' ' + m.stateStr)"
docker compose exec shard2-1 mongosh --port 27019 --quiet --eval "rs.status().members.map(m => m.name + ' ' + m.stateStr)"
docker compose exec shard3-1 mongosh --port 27020 --quiet --eval "rs.status().members.map(m => m.name + ' ' + m.stateStr)"
```

## 5. Проверка кэширования

1. Открываем http://localhost:8080/docs
2. Вызываем в Swagger ендпойнт /helloDoc/users для коллекции `helloDoc` или напрямую вызываем http://localhost:8080/helloDoc/users
3. Первый вызов работает _более 1 секунды_, поскольку читает данные из Mongo и наполняет ими кэш Redis.
   Следующие вызовы ендпойнта отрабатывают _практически моментально_, поскольку читают данные из кэша Redis.
   При взятии данных из кэша в HTTP респонсе мы должны увидеть заголовк `Cache-Control: max-age=NN`, означающий что ответ взят из Redis и до истечения срока жизни ключа остается NN секунд.
   После истечения NN секунд кэш инвалидируется и обращение к ендпойнту опять займет более 1 секунды.

4. Аналогичные проверки можно сделать из терминала.
   `redis-cli` вернет имя ключа в Redis, под которым закэшированы данные.

```powershell
curl.exe -fsS -o NUL -D - http://localhost:8080/helloDoc/users
curl.exe -fsS -o NUL -D - http://localhost:8080/helloDoc/users
docker compose exec redis redis-cli --scan --pattern "api:cache:*"
```

## 6. Остановка

```powershell
# Удалить контейнеры (данные сохраняются в volumes)
docker compose down

# Удалить контейнеры вместе с volumes (данные будут удалены)
docker compose down -v
```
