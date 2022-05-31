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


## LET'S ENCRYPT SSL CERTIFICATE
```
sudo apt install python3-acme python3-certbot python3-mock python3-openssl python3-pkg-resources python3-pyparsing python3-zope.interface
sudo apt install python3-certbot-nginx
sudo certbot --nginx -d domain.name -d www.domain.name

Renew :
sudo certbot renew --dry-run
```



### Изменить владельца директорий
```
sudo chown -Rv www-data:www-data /var/www/
```