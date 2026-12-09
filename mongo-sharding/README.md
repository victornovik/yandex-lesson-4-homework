# mongo-sharding

## 1. Запуск

```
docker compose up -d --build
```

## 2. Инициализация replica set

```bash
# Инициализируем replica set сервера конфигураций
docker compose exec configSrv mongosh --port 27017 --eval "rs.initiate({_id:'config_server',configsvr:true,members:[{_id:0,host:'configSrv:27017'}]})"

# Инициализируем replica set шардов
docker compose exec shard1 mongosh --port 27018 --eval "rs.initiate({_id:'shard1',members:[{_id:0,host:'shard1:27018'}]})"
docker compose exec shard2 mongosh --port 27019 --eval "rs.initiate({_id:'shard2',members:[{_id:0,host:'shard2:27019'}]})"
docker compose exec shard3 mongosh --port 27020 --eval "rs.initiate({_id:'shard3',members:[{_id:0,host:'shard3:27020'}]})"
```

## 3. Инициализация шардирования и наполнение данными

```bash
# Добавляем шарды и включаем шардирование somedb.helloDoc
docker compose exec mongos_router mongosh --port 27021 --eval "sh.addShard('shard1/shard1:27018'); sh.addShard('shard2/shard2:27019'); sh.addShard('shard3/shard3:27020'); sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', {name:'hashed'})"

# Заполняем БД данными, они должны разложиться по шардам
docker compose exec mongos_router mongosh --port 27021 --eval "for (let i = 0; i < 1000; i++) db.getSiblingDB('somedb').helloDoc.insertOne({age: i, name: 'ly' + i})"
```

## 4. Проверка

1. Открываем http://localhost:8080
2. В ответе должно быть три шарда и в `helloDoc` должно быть 1000 документов.

3. Проверяем состояние кластера и число документов в каждом шарде. В сумме должно давать 1000.

```bash
docker compose exec mongos_router mongosh --port 27021 --quiet --eval "sh.status()"
```

## 5. Остановка

```bash
# Удалить контейнеры (данные сохраняются в volumes)
docker compose down

# Удалить контейнеры вместе с volumes (данные будут удалены)
docker compose down -v
```
