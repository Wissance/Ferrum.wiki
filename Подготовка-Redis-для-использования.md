`Ferrum` - сервер авторизации, который работает с несколькими типами хранилищ, одним из которых является `Redis`. Для защиты данных используем учетную запись юзер + пароль.

Вывод списка пользователей `Redis`:
```bash
ACL LIST
```

Добавление пользователя `ferrum_db`:
```bash
ACL SETUSER ferrum_db ON >FeRRuM000 allcommands allkeys
```

Коннект к `Redis`:
```
redis-cli
AUTH ferrum_db FeRRuM000
```

Коннект к `Redis` на произвольном хосту - `redis://user:password@host:port`
1. Первый вариант
```
redis-cli -u redis://ferrum_db:FeRRuM000@10.50.40.2:6739
```

2. Второй вариант (Redis 6)
```
redis-cli -h 127.0.0.1 -p 6379 --user ferrum_db --pass 'FeRRuM000'
```