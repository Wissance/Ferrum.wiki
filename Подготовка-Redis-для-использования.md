`Ferrum` - сервер авторизации, который работает с несколькими типами хранилищ, одним из которых является `Redis`. Для защиты данных используем учетную запись юзер + пароль.

Вывод списка пользователей `Redis`:
```
ACL LIST
```

Добавление пользователя `ferrum_db`:
```
ACL SETUSER ferrum_db ON >FeRRuM000 &* +@all
ACL SETUSER ferrum_db ON >FeRRuM000 allcommands allkeys
```

Коннект к `Redis`:
```
redis-cli
AUTH ferrum_db FeRRuM000
```