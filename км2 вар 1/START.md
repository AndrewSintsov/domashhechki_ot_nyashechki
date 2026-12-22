# Запуск в Ubuntu Server (VirtualBox)
Работайте в отдельной учебной VM. Преподаватель заранее устанавливает пакеты (нужен интернет или локальный репозиторий):

```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php curl openssl unzip
sudo a2enmod rewrite ssl headers expires deflate
```

Распакуйте архив в домашний каталог VM. Выполняйте команды из каталога, содержащего site/ и server/. Для эталона это reference/.

```bash
sudo install -d /var/www/coffee /etc/apache2/certs
sudo cp -a site/. /var/www/coffee/
sudo chown -R "$USER":www-data /var/www/coffee
sudo chmod -R u+rwX,go+rX /var/www/coffee
sudo install -m 644 server/certs/coffee.crt /etc/apache2/certs/coffee.crt
sudo install -m 600 server/certs/coffee.key /etc/apache2/certs/coffee.key
sudo install -m 644 server/coffee.conf /etc/apache2/sites-available/coffee.conf
sudo a2ensite coffee.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

Добавьте `127.0.0.1 coffee.test` в `/etc/hosts` внутри VM (sudoedit /etc/hosts). Проверьте `curl -I http://coffee.test/`. Для браузера на хосте настройте второй адаптер VirtualBox Host-only, узнайте IP гостя (`ip -br a`) и добавьте в hosts хоста строку `<IP гостя> coffee.test`. При активном UFW разрешите TCP 80/443 только из учебной host-only сети. Не открывайте сайт в интернет. Можно выполнять все проверки curl внутри VM без браузера.

Рабочие файлы: `/var/www/coffee/` (включая скрытый .htaccess), `/etc/apache2/sites-available/coffee.conf` (редактировать через sudoedit). После изменения конфигурации: `sudo apache2ctl configtest && sudo systemctl reload apache2`. После настройки TLS: `curl --cacert server/certs/coffee.crt -I https://coffee.test/`. Самоподписанный сертификат учебный; не отключайте проверку TLS глобально. Не вводите реальные персональные данные.

Перед сдачей скопируйте изменённый сайт обратно в site/ (`cp -a /var/www/coffee/. site/`) и конфигурацию в server/ (`cp /etc/apache2/sites-available/coffee.conf server/coffee.conf`). Не включайте системные ключи или другие секреты. Остановка учебного сайта: `sudo a2dissite coffee.conf && sudo systemctl reload apache2`.
