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






### Изменить владельца директорий
```
sudo chown -Rv www-data:www-data /var/www/
```