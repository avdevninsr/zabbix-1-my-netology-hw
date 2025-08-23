# Домашнее задание к занятию «Система мониторинга Zabbix»
### Цели занятия
1. Научиться устанавливать Zabbix Server c веб-интерфейсом
2. Научиться устанавливать Zabbix Agent на хосты
3. Научиться устанавливать Zabbix Agent на компьютер и подключать его к серверу Zabbix

## Задание 1
**Решение** </br>
1. Скриншот авторизации в админке </br>

<img src="img/1/result1.JPG" alt="Рисунок 1.1" width="auto" height="auto"></br>

2. Ниже представлены команды использованные для установки и запуска Zabbix Servera

Скачивание репозитория Zabbix из интернета

```
wget https://repo.zabbix.com/zabbix/7.2/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.2+debian12_all.deb
```
Установка скачанного пакета

```
dpkg -i zabbix-release_latest_7.2+debian12_all.deb
```
Обновление списка пакетов apt из репозиториев

```
apt update
```
Установка пакетов для работы Zabbix Serverа

```
apt install -y zabbix-server-pgsql zabbix-frontend-php php8.2-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```
Создание в СУБД пользователя zabbix

```
sudo -u postgres createuser --pwprompt zabbix
```
Создание базы данных zabbix

```
sudo -u postgres createdb -O zabbix zabbix
```
Импорт схемы

```
zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
```
Настройка пароля DBPassword в файле /etc/zabbix/zabbix_server.conf

```
nano /etc/zabbix/zabbix_server.conf
```
Запуск Zabbix servera, Zabbix agenta и веб-серверa

```
systemctl reload php8.2-fpm && systemctl reload apache2
systemctl restart php8.2-fpm && systemctl restart apache2
systemctl restart zabbix-server && systemctl restart zabbix-agent && systemctl restart apache2
```
Разрешение на автозапуск Zabbix servera

```
systemctl enable zabbix-server
```

## Задание 2
**Решение** </br>
1. Cкриншот раздела Configuration > Hosts, где видно, что агенты подключены к серверу </br>

<img src="img/2/step1.JPG" alt="Рисунок 2.1" width="auto" height="auto"></br>

2. Cкриншот лога zabbix agent, установленного на ВМ с Zabbix Server </br>

<img src="img/2/step2.1.JPG" alt="Рисунок 2.2.1" width="auto" height="auto"></br>

Cкриншот лога zabbix agent, установленного на вторую ВМ </br>

<img src="img/2/step2.2.JPG" alt="Рисунок 2.2.2" width="auto" height="auto"></br>

3. Скриншот раздела Monitoring > Latest data для хоста с Zabbix Server </br>

<img src="img/2/step3.1.png" alt="Рисунок 3.1" width="auto" height="auto"></br>

Скриншот раздела Monitoring > Latest data для хоста Ubuntu_2 </br>

<img src="img/2/step3.2.JPG" alt="Рисунок 3.2" width="auto" height="auto"></br>

4. Команды, использованные для установки и запуска zabbix agentов и подключения их к Zabbix Serverу

Агент на ВМ с Zabbix Server уже был уставновлен в Задании 1

Включение автозапуска zabbix agent

```
systemctl enable zabbix-agent
```
Проверка статуса zabbix-agent

```
systemctl status zabbix-agent
```
Внесение IP aдреса Zabbix Servera

```
nano /etc/zabbix/zabbix_agentd.conf
```
Получение последних строк лог-файла, свидетельствующих об установке связи между zabbix-agentом и Zabbix Serverом

```
tail -f /var/log/zabbix/zabbix_agentd.log
```

Установка, запуск и подключение zabbix-agentа на второй ВМ к Zabbix Serverу

Скачивание репозитория Zabbix

```
wget https://repo.zabbix.com/zabbix/7.2/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.2+ubuntu22.04_all.deb
```
Установка скачанного пакета

```
dpkg -i zabbix-release_latest_7.2+ubuntu22.04_all.deb
```
Обновление списка пакетов apt из репозиториев

```
apt-get update
```
Установка zabbix agent

```
apt-get install zabbix-agent
```
Перезапуск zabbix-agent

```
systemctl restart zabbix-agent
```
Включение автозапуска zabbix-agent

```
systemctl enable zabbix-agent
```
Проверка статуса zabbix-agent

```
systemctl status zabbix-agent
```
Внесение IP aдреса Zabbix Servera

```
nano /etc/zabbix/zabbix_agentd.conf
```
Получение последних строк лог-файла, свидетельствующих об установке связи между zabbix-agentом и Zabbix Serverом

```
tail -f /var/log/zabbix/zabbix_agentd.log
```