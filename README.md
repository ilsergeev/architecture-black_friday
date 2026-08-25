# Инфраструктура MongoDB: шардирование, репликация, кеширование

Проект демонстрирует построение отказоустойчивой инфраструктуры MongoDB
для сервиса «Мобильный мир»: шардирование, репликация и кеширование запросов.

## Структура репозитория

- `mongo-sharding/` - шардирование MongoDB (2 шарда), задание 2
- `mongo-sharding-repl/` - шардирование + репликация (по 3 реплики на шард), задание 3
- `sharding-repl-cache/` - финальная реализация: шардирование + репликация + кеш Redis, задания 2-4
- `diagrams/` - схемы архитектуры (итоговая — `Task_6_CDN.drawio`)

**Для проверки используется директория `sharding-repl-cache`.**

## Как запустить финальную реализацию

Перейдите в директорию:
```shell
cd sharding-repl-cache
```

Запустите контейнеры:
```shell
docker compose up -d
```

Подождите 20-30 секунд, пока все контейнеры MongoDB стартуют, затем выполните
инициализацию кластера и наполнение данными:
```shell
./scripts/init-repl.sh
```

## Как проверить

Откройте в браузере http://localhost:8080 - приложение отдаст JSON с информацией
о MongoDB, включая топологию, шарды и статус кеша.

Пример вывода:
```
{"mongo_topology_type":"Sharded","mongo_replicaset_name":null,"mongo_db":"somedb","read_preference":"Primary()","mongo_nodes":[["mongos_router",27020]],"mongo_primary_host":null,"mongo_secondary_hosts":[],"mongo_is_primary":true,"mongo_is_mongos":true,"collections":{"helloDoc":{"documents_count":1000}},"shards":{"shard1":"shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018","shard2":"shard2/shard2-1:27019,shard2-2:27019,shard2-3:27019"},"cache_enabled":true,"status":"OK"}
```

Подробные инструкции по проверке (распределение по шардам, статус реплик,
скорость кеша) - в README директории `sharding-repl-cache`.

## Схема архитектуры

Итоговая схема со всеми компонентами (шардирование, репликация, кеш, API Gateway,
Consul, CDN) - `diagrams/Task_6_CDN.drawio`.