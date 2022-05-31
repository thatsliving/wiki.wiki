## Добавление пользователя
Обновим репозитории и пакеты ОС
```
apt update -y && apt upgrade -y
```
Добавим нового пользователя
```
adduser debian
```
Добавим его к группе sudo
```
usermod -a -G sudo debian
```

## Настройки SSH
