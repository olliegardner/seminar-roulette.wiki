### Apache

```
WSGISocketPrefix /var/run/wsgi

  Alias /static /var/www/seminar-roulette/seminar-roulette/static

  <Directory /var/www/seminar-roulette/seminar-roulette/static>
    Require all granted
  </Directory>

  WSGIDaemonProcess seminar-roulette python-path=/var/www/seminar-roulette/seminar-roulette python-home=/var/www/seminar-roulette/seminar-roulette/venv
  WSGIScriptAlias / /var/www/seminar-roulette/seminar-roulette/seminar-roulette/wsgi.py  process-group=seminar-roulette application-group=%{GLOBAL}

  <Directory /var/www/seminar-roulette>
    AllowOverride all
    Require all granted
    Options FollowSymlinks
  </Directory>
```