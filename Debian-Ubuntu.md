## Добавление пользователя
Обновим репозитории и пакеты ОС
```
apt update -y && apt upgrade -y
```
добавим нового пользователя
```
adduser debian
```
отнесем его к группе sudo
```
usermod -a -G sudo debian
```