Лабораторная работа: управление пакетами, системными сервисами и настройка сети в Debian
Дата: 26 ноября 2026 г.
Цель работы
Освоить управление пакетами через APT, настройку автозапуска и расписания системных сервисов, задание статического IP-адреса и диагностику сетевых проблем в Debian.
Среда выполнения
Работа выполнена на виртуальной машине с Debian 12 (Bookworm) под учётной записью с правами `sudo`.
Для проверки системы использовались:
```bash
cat /etc/os-release
uname -a
ip a
```
> **Скриншот:** вывод `cat /etc/os-release` и `ip a`
---
Задание 1. Управление пакетами
1.1. Настройка `/etc/apt/sources.list`
Перед изменением создана резервная копия файла:
```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo vim /etc/apt/sources.list
```
В файл внесены официальные репозитории Debian:
```text
deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main contrib non-free non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
```
Дополнительно добавлено зеркало Яндекса:
```text
deb http://mirror.yandex.ru/debian bookworm main contrib non-free non-free-firmware
```
Компоненты репозитория
Компонент	Назначение
`main`	Свободное ПО, входящее в Debian
`contrib`	Свободное ПО, зависящее от несвободного
`non-free`	Несвободное ПО
`non-free-firmware`	Несвободные прошивки устройств
Индексы пакетов обновлены:
```bash
sudo apt update
```
Ошибок при обновлении не возникло.
> **Скриншот:** файл `/etc/apt/sources.list`  
> **Скриншот:** результат `sudo apt update`
1.2. Установка пакетов
Установлены пакеты `vim`, `curl`, `net-tools` и `apache2`:
```bash
sudo apt install -y vim curl net-tools apache2
```
Проверка установки:
```bash
vim --version | head -n 1
curl --version | head -n 1
ifconfig --version
apache2 -v
```
> **Скриншот:** процесс установки пакетов и вывод версий
1.3. Скрипт установки пакетов
Создан файл `install_packages.sh`:
```bash
#!/bin/bash
set -e

PACKAGES="vim curl net-tools apache2"

if [ "$(id -u)" -ne 0 ]; then
    echo "Запустите скрипт от root: sudo ./install_packages.sh"
    exit 1
fi

apt update

for pkg in $PACKAGES; do
    if dpkg -s "$pkg" >/dev/null 2>&1; then
        echo "[OK] $pkg уже установлен"
    else
        echo "[..] Устанавливаю $pkg"
        apt install -y "$pkg"
    fi
done
```
Назначение основных команд:
`set -e` — прекращает выполнение при первой ошибке;
`id -u` — проверяет права пользователя;
`dpkg -s` — проверяет наличие пакета;
`apt install -y` — устанавливает пакет без дополнительного подтверждения.
Скрипт сделан исполняемым и запущен:
```bash
chmod +x ~/install_packages.sh
sudo ~/install_packages.sh
```
Поскольку все пакеты уже были установлены, для каждого пакета был выведен статус `[OK]`.
> **Скриншот:** текст `install_packages.sh`  
> **Скриншот:** запуск скрипта и его вывод
---
Задание 2. Работа с системными сервисами
2.1. Автозапуск Apache и SSH
SSH-сервер установлен:
```bash
sudo apt install -y openssh-server
```
Для Apache и SSH включён автозапуск с одновременным запуском сервисов:
```bash
sudo systemctl enable --now apache2
sudo systemctl enable --now ssh
systemctl is-enabled apache2 ssh
```
Для обоих сервисов получен результат:
```text
enabled
```
> **Скриншот:** `systemctl enable --now` и `systemctl is-enabled`
2.2. Управление сервисами через `systemctl`
Состояние сервисов проверено:
```bash
systemctl status apache2
systemctl status ssh
```
Оба сервиса находятся в состоянии `active (running)`, а автозапуск включён.
> **Скриншот:** `systemctl status apache2` и `systemctl status ssh`
Проверка отключения и повторного включения автозапуска Apache:
```bash
sudo systemctl disable apache2
systemctl is-enabled apache2

sudo systemctl enable apache2
systemctl is-enabled apache2
```
После `disable` получено `disabled`, после `enable` — `enabled`.
> **Скриншот:** отключение и повторное включение автозапуска Apache
Основные команды `systemctl`
Команда	Назначение
`systemctl start`	Запустить сервис
`systemctl stop`	Остановить сервис
`systemctl restart`	Перезапустить сервис
`systemctl reload`	Перечитать конфигурацию без остановки
`systemctl enable`	Включить автозапуск
`systemctl disable`	Отключить автозапуск
`systemctl status`	Показать состояние сервиса
`systemctl is-enabled`	Проверить автозапуск
Работа веб-сервера проверена:
```bash
curl -I http://localhost
```
Получен ответ:
```text
HTTP/1.1 200 OK
```
> **Скриншот:** вывод `curl -I http://localhost`
2.3. Ежедневный перезапуск Apache через cron
В расписание пользователя `root` добавлена запись:
```bash
sudo crontab -e
```
Запись:
```text
0 3 * * * /usr/bin/systemctl restart apache2
```
Она означает перезапуск Apache каждый день в 03:00.
Проверка расписания:
```bash
sudo crontab -l
```
Для проверки работоспособности расписание временно изменялось на:
```text
* * * * * /usr/bin/systemctl restart apache2
```
Это позволяет выполнять задачу каждую минуту.
Проверка журнала:
```bash
sudo journalctl -u cron --since "5 minutes ago"
```
После проверки расписание возвращено к:
```text
0 3 * * * /usr/bin/systemctl restart apache2
```
> **Скриншот:** `sudo crontab -l`  
> **Скриншот:** журнал cron с выполненным заданием
---
Задание 3. Конфигурация сети
3.1. Исходные сетевые параметры
До настройки определены имя интерфейса, подсеть и шлюз:
```bash
ip a
ip route
```
Используемый интерфейс:
```text
enp0s3
```
Исходная подсеть:
```text
192.168.1.0/24
```
Шлюз:
```text
192.168.1.1
```
Для статического адреса выбран:
```text
192.168.1.50
```
Свободность адреса проверена:
```bash
ping -c 2 192.168.1.50
```
> **Скриншот:** `ip a` и `ip route` до настройки
3.2. Файл `/etc/network/interfaces`
Содержимое файла просмотрено:
```bash
cat /etc/network/interfaces
```
До изменений интерфейс `enp0s3` получал IP-адрес по DHCP.
Основные директивы
Директива	Назначение
`auto интерфейс`	Поднимать интерфейс при загрузке
`allow-hotplug интерфейс`	Поднимать интерфейс при появлении устройства
`iface имя inet dhcp`	Получать адрес через DHCP
`iface имя inet static`	Использовать статический адрес
`address`	IP-адрес
`netmask`	Маска подсети
`gateway`	Шлюз по умолчанию
`dns-nameservers`	DNS-серверы
> **Скриншот:** исходное содержимое `/etc/network/interfaces`
3.3. Настройка статического IP
Создана резервная копия:
```bash
sudo cp /etc/network/interfaces /etc/network/interfaces.bak
```
Конфигурация `enp0s3` заменена на статическую:
```text
auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 192.168.1.50
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 1.1.1.1
```
DNS-серверы `8.8.8.8` и `1.1.1.1` также прописаны в `/etc/resolv.conf`.
Настройки применены:
```bash
sudo systemctl restart networking
```
> **Скриншот:** изменённый `/etc/network/interfaces`  
> **Скриншот:** `sudo systemctl status networking`
3.4. Проверка сетевой конфигурации
Использованы команды:
```bash
ip a
ip route
ifconfig enp0s3
```
Интерфейс `enp0s3` получил адрес:
```text
192.168.1.50
```
Маска:
```text
255.255.255.0
```
Маршрут по умолчанию проходит через:
```text
192.168.1.1
```
> **Скриншот:** `ip a`, `ip route` и `ifconfig enp0s3`
Проверка соединения
```bash
ping -c 4 127.0.0.1
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
ping -c 4 debian.org
```
Команда	Проверка	Результат
`ping -c 4 127.0.0.1`	Сетевой стек ОС	0% потерь
`ping -c 4 192.168.1.1`	Связь со шлюзом	0% потерь
`ping -c 4 8.8.8.8`	Выход в интернет по IP	0% потерь
`ping -c 4 debian.org`	DNS и доступ по имени	0% потерь
> **Скриншот:** результаты `ping` до шлюза, `8.8.8.8` и `debian.org`
---
Задание 4. Диагностика сетевых проблем
4.1. `traceroute`
Установлена утилита:
```bash
sudo apt install -y traceroute
```
Построен маршрут до `8.8.8.8`:
```bash
traceroute -n 8.8.8.8
```
`traceroute` показывает маршрутизаторы, через которые проходит пакет, и время ответа каждого узла.
Строка `* * *` означает, что узел не ответил, что может быть связано с фильтрацией пакетов.
Основные ключи
Ключ	Назначение
`-n`	Не переводить адреса в имена
`-m N`	Ограничить количество прыжков
`-I`	Использовать ICMP вместо UDP
> **Скриншот:** вывод `traceroute -n 8.8.8.8`
4.2. `netstat`
`netstat` из пакета `net-tools` используется для просмотра открытых портов, соединений и таблицы маршрутизации.
```bash
sudo netstat -tulpn
netstat -rn
```
В результате было видно, что:
Apache слушает порт `80`;
SSH-сервер слушает порт `22`.
Основные ключи
Ключ	Назначение
`-t`, `-u`	TCP- и UDP-сокеты
`-l`	Только слушающие порты
`-p`	Показать процесс и PID
`-n`	Числовые адреса и порты
`-r`	Таблица маршрутизации
> **Скриншот:** `sudo netstat -tulpn`  
> **Скриншот:** `netstat -rn`
4.3. `ss`
`ss` — современная замена `netstat`. Утилита быстрее получает информацию о сетевых соединениях непосредственно от ядра.
Выполнены команды:
```bash
sudo ss -tulpn
ss -s
ss -tn state established
ss -tulpn | grep :80
```
Команда	Назначение
`ss -tulpn`	Слушающие TCP/UDP-порты и процессы
`ss -s`	Сводка по количеству сокетов
`ss -tn state established`	Установленные TCP-соединения
`ss -tulpn | grep :80`	Процесс, занимающий порт 80
Замена устаревших команд
Устаревшая команда	Современная замена
`netstat -tulpn`	`ss -tulpn`
`netstat -s`	`ss -s`
`netstat -rn`	`ip route`
`ifconfig`	`ip a`
> **Скриншот:** `sudo ss -tulpn`  
> **Скриншот:** `ss -s` и `ss -tn state established`
4.4. Пример диагностики
Для проверки работы диагностики Apache был остановлен:
```bash
sudo systemctl stop apache2
```
Проверка порта:
```bash
ss -tulpn | grep :80
```
Проверка веб-сервера:
```bash
curl -I http://localhost
```
После остановки Apache порт `80` перестал прослушиваться, а `curl` вернул ошибку `Connection refused`.
После запуска:
```bash
sudo systemctl start apache2
```
порт `80` снова появился в выводе `ss`, а `curl` вернул:
```text
HTTP/1.1 200 OK
```
> **Скриншот:** порт 80 не слушается и ошибка `curl`  
> **Скриншот:** порт 80 снова слушается и ответ `200 OK`
Порядок диагностики проблем с сетью
`ip a` — проверить состояние интерфейса и наличие IP-адреса.
`ip route` — проверить маршрут по умолчанию.
Выполнить `ping` шлюза, затем `8.8.8.8`, затем доменного имени.
`traceroute -n 8.8.8.8` — определить участок возможного обрыва.
`sudo ss -tulpn` — проверить, слушает ли сервис нужный порт.
Типичные симптомы
Симптом	Возможная причина
Нет IP-адреса на интерфейсе	Ошибка в `/etc/network/interfaces`
Шлюз доступен, `8.8.8.8` — нет	Неверный шлюз или проблема у провайдера
`8.8.8.8` доступен, доменное имя — нет	Неверно настроен DNS
`Connection refused`	Сервис остановлен или слушает другой порт
`Connection timed out`	Порт закрыт межсетевым экраном или узел недоступен
---
Вывод
В ходе лабораторной работы были настроены репозитории APT, установлены пакеты `vim`, `curl`, `net-tools` и `apache2`, а их установка автоматизирована с помощью bash-скрипта.
С помощью `systemctl` был включён автозапуск Apache и SSH, а через `cron` настроен ежедневный перезапуск Apache в 03:00.
Для виртуальной машины настроен статический IP-адрес `192.168.1.50`. Конфигурация проверена командами `ip`, `ifconfig` и `ping`.
Также были изучены `traceroute`, `netstat` и `ss`, которые позволяют диагностировать сетевые проблемы, определять маршрут пакетов, открытые порты и установленные соединения.
