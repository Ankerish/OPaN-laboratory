# Лабораторная работа №5
## Настройка сетевых сервисов в Debian

**Выполнил:** Кулик Артём Александрович  
**Группа:** ИС-25

---

## Цель работы

Настроить взаимодействие двух виртуальных машин Debian по сети, проверить соединение между ними, настроить SSH, межсетевой экран, веб-сервер Apache, NFS и Samba, а также выполнить мониторинг сетевого трафика и загрузки системы.

---

# 1. Исходная конфигурация

В лабораторной работе используются две виртуальные машины Debian.

| Параметр | VM1 | VM2 |
|---|---|---|
| Назначение | Сервер | Клиент |
| IP-адрес | `192.168.0.142` | `192.168.0.106` |
| Веб-сервер | Apache | Клиент |
| NFS | Сервер | Клиент |
| Samba | Сервер | Клиент |
| tcpdump | Да | При необходимости |
| top | Да | При необходимости |

Обе виртуальные машины находятся в одной сети `192.168.0.0/24`.

На первой виртуальной машине веб-сервер **Apache уже установлен**.

---

# 2. Проверка сетевого соединения

## 2.1. Проверка IP-адреса VM1

На первой виртуальной машине выполняем:

```bash
ip a
```

В выводе должен присутствовать адрес:

```text
192.168.0.142
```

**Скриншот 1 — IP-адрес VM1**

![скриншот команды `ip a` на VM1](screenshots/01.png)

---

## 2.2. Проверка IP-адреса VM2

На второй виртуальной машине:

```bash
ip a
```

Должен быть указан адрес:

```text
192.168.0.106
```

**Скриншот 2 — IP-адрес VM2**

![скриншот команды `ip a` на VM2](screenshots/02.png)

---

## 2.3. Проверка соединения между виртуальными машинами

С VM1 проверяем доступность VM2:

```bash
ping -c 4 192.168.0.106
```

Если соединение работает, будут получены ответы:

```text
64 bytes from 192.168.0.106
```

**Скриншот 3 — Ping с VM1 на VM2**

![скриншот](screenshots/03.png)

С VM2 проверяем доступность VM1:

```bash
ping -c 4 192.168.0.142
```

**Скриншот 4 — Ping с VM2 на VM1**

![скриншот](screenshots/04.png)

Таким образом, проверено двустороннее сетевое соединение.

---

## 3.2. Установка SSH на VM2

На VM2:

```bash
sudo apt update
sudo apt install -y openssh-server
```

Затем:

```bash
sudo systemctl enable --now ssh
```

Проверяем:

```bash
sudo systemctl status ssh
```

**Скриншот 6 — Состояние SSH на VM2**

![скриншот](screenshots/05.png)

---

## 3.3. Подключение по SSH

С VM2 подключаемся к VM1:

```bash
ssh artem@192.168.0.142
```

Если пользователь называется иначе, необходимо указать имя существующего пользователя.

**Скриншот 7 — SSH-подключение к VM1**

![скриншот](screenshots/06.png)

После подключения можно проверить имя компьютера:

```bash
hostname
```

---

# 4. Настройка межсетевого экрана

Для защиты сервера используется UFW.

На VM1 устанавливаем UFW:

```bash
sudo apt install -y ufw
```

Устанавливаем политики:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Разрешаем SSH:

```bash
sudo ufw allow 22/tcp
```

Разрешаем HTTP для Apache:

```bash
sudo ufw allow 80/tcp
```

Включаем firewall:

```bash
sudo ufw enable
```

Проверяем состояние:

```bash
sudo ufw status verbose
```

**Скриншот 8 — Состояние UFW**

![скриншот](screenshots/07.png)

Таким образом, входящие соединения по умолчанию запрещены, а необходимые сервисы SSH и HTTP разрешены.

---

# 5. Настройка веб-сервера Apache

На VM1 Apache уже установлен.

Проверяем его состояние:

```bash
sudo systemctl status apache2
```

**Скриншот 9 — Состояние Apache**

![скриншот](screenshots/08.png)

Также можно проверить автоматический запуск:

```bash
sudo systemctl is-enabled apache2
```

Если Apache запускается автоматически, будет:

```text
enabled
```

---

## 5.1. Проверка Apache на VM1

На VM1 выполняем:

```bash
curl http://localhost
```

В результате должна отображаться HTML-страница Apache.

**Скриншот 10 — Проверка Apache через localhost**

![скриншот](screenshots/09.png)

---

## 5.2. Создание собственной HTML-страницы

Открываем файл:

```bash
sudo nano /var/www/html/index.html
```

Вставляем:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Лабораторная работа №5</title>
</head>
<body>
    <h1>Apache Web Server</h1>
    <p>Сервер работает на VM1.</p>
    <p>IP-адрес сервера: 192.168.0.142</p>
</body>
</html>
```

Сохраняем файл.

После этого снова проверяем:

```bash
curl http://localhost
```

**Скриншот 11 — Собственная HTML-страница**

![скриншот](screenshots/10.png)

---

# 6. Проверка Apache с VM2

Теперь проверяем доступ к Apache с клиентской виртуальной машины.

На VM2 выполняем:

```bash
curl http://192.168.0.142
```

В результате должна загрузиться HTML-страница, размещённая на VM1.

**Скриншот 12 — Получение страницы Apache с VM2**

![скриншот](screenshots/11.png)

Это подтверждает, что VM2 может обращаться к веб-серверу VM1 по сети.

---

# 7. Настройка имени сервера через /etc/hosts

Чтобы не использовать IP-адрес, на VM2 изменяем файл:

```bash
sudo nano /etc/hosts
```

Добавляем строку:

```text
192.168.0.142   web.lab.local
```

Проверяем:

```bash
ping -c 2 web.lab.local
```

**Скриншот 13 — Проверка имени web.lab.local**

![скриншот](screenshots/12.png)

После этого проверяем Apache:

```bash
curl http://web.lab.local
```

**Скриншот 14 — Обращение к Apache по имени**

![скриншот](screenshots/13.png)

Таким образом, имя `web.lab.local` сопоставляется с IP-адресом `192.168.0.142`.

---

# 8. Настройка NFS

NFS позволяет предоставить каталог сервера другой виртуальной машине через сеть.

## 8.1. Установка NFS на VM1

На VM1:

```bash
sudo apt update
sudo apt install -y nfs-kernel-server
```

Создаём каталог:

```bash
sudo mkdir -p /srv/nfs/share
```

Настраиваем права:

```bash
sudo chown nobody:nogroup /srv/nfs/share
sudo chmod 777 /srv/nfs/share
```

---

## 8.2. Настройка экспорта

Открываем:

```bash
sudo nano /etc/exports
```

Добавляем:

```text
/srv/nfs/share 192.168.0.106(rw,sync,no_subtree_check)
```

Здесь:

- `192.168.0.106` — IP клиента VM2;
- `rw` — разрешение чтения и записи;
- `sync` — синхронная запись;
- `no_subtree_check` — отключение проверки подкаталогов.

Применяем настройки:

```bash
sudo exportfs -ra
```

Перезапускаем NFS:

```bash
sudo systemctl restart nfs-kernel-server
```

Проверяем:

```bash
sudo systemctl status nfs-kernel-server
```

**Скриншот 15 — Работа NFS-сервера**

![скриншот](screenshots/14.png)

---

## 8.3. Разрешение NFS в UFW

На VM1:

```bash
sudo ufw allow from 192.168.0.106 to any port 2049
```

```bash
sudo ufw allow from 192.168.0.106 to any port 111
```

Затем:

```bash
sudo ufw reload
```

---

## 8.4. Подключение NFS на VM2

Устанавливаем клиент:

```bash
sudo apt install -y nfs-common
```

Создаём точку монтирования:

```bash
sudo mkdir -p /mnt/nfs/share
```

Подключаем каталог:

```bash
sudo mount 192.168.0.142:/srv/nfs/share /mnt/nfs/share
```

Проверяем:

```bash
df -h | grep nfs
```

**Скриншот 16 — Подключение NFS на VM2**

![скриншот](screenshots/15.png)

---

## 8.5. Проверка передачи файла

На VM2:

```bash
echo "test from client" > /mnt/nfs/share/client_file.txt
```

Проверяем:

```bash
ls -l /mnt/nfs/share
```

**Скриншот 17 — Файл на NFS-клиенте**

![скриншот](screenshots/16.png)

На VM1:

```bash
ls -l /srv/nfs/share
```

Затем:

```bash
cat /srv/nfs/share/client_file.txt
```

**Скриншот 18 — Файл на NFS-сервере**

![скриншот](screenshots/17.png)

Таким образом, файл, созданный на VM2, появился на VM1 через NFS.

---

# 9. Настройка Samba

Samba используется для предоставления общего сетевого каталога.

## 9.1. Установка Samba

На VM1:

```bash
sudo apt install -y samba
```

Создаём каталог:

```bash
sudo mkdir -p /home/admin/shared
```

Настраиваем владельца:

```bash
sudo chown admin:admin /home/admin/shared
```

Настраиваем права:

```bash
sudo chmod 770 /home/admin/shared
```

---

## 9.2. Создание пользователей Samba

Создаём пользователей Linux, если их ещё нет:

```bash
sudo adduser admin
```

```bash
sudo adduser user1
```

Добавляем их в Samba:

```bash
sudo smbpasswd -a admin
```

```bash
sudo smbpasswd -a user1
```

---

## 9.3. Настройка smb.conf

Открываем конфигурационный файл:

```bash
sudo nano /etc/samba/smb.conf
```

В конец файла добавляем:

```ini
[shared]
    path = /home/admin/shared
    valid users = admin, user1
    read only = no
    browseable = yes
    hosts allow = 192.168.0.106 127.0.0.1
    hosts deny = ALL
```

Проверяем конфигурацию:

```bash
testparm
```

**Скриншот 19 — Проверка конфигурации Samba**

![скриншот](screenshots/18.png)

Перезапускаем Samba:

```bash
sudo systemctl restart smbd
```

Проверяем:

```bash
sudo systemctl status smbd
```

**Скриншот 20 — Состояние Samba**

![скриншот](screenshots/19.png)
![скриншот](screenshots/20.png)

---

## 9.4. Настройка UFW для Samba

На VM1:

```bash
sudo ufw allow from 192.168.0.106 to any port 445 proto tcp
```

```bash
sudo ufw allow from 192.168.0.106 to any port 139 proto tcp
```

---

# 10. Проверка Samba с VM2

На VM2 устанавливаем клиент:

```bash
sudo apt install -y smbclient
```

Подключаемся к общей папке:

```bash
smbclient //192.168.0.142/shared -U admin
```

После ввода пароля появится приглашение Samba:

```text
smb: \>
```

Проверяем содержимое:

```text
ls
```

Загружаем файл:

```text
put /etc/hostname test.txt
```

Снова:

```text
ls
```

Выходим:

```text
exit
```

**Скриншот 21 — Подключение к Samba**

![скриншот](screenshots/21.png)

На VM1 проверяем:

```bash
sudo ls -l /home/admin/shared
```

**Скриншот 22 — Файл в общей папке Samba**

![скриншот](screenshots/22.png)

---

# 11. Мониторинг сетевого трафика с помощью tcpdump

Для анализа сетевого трафика используется `tcpdump`.

Устанавливаем программу на VM1:

```bash
sudo apt install -y tcpdump
```

Запускаем перехват:

```bash
sudo tcpdump -i enp0s3
```

Название сетевого интерфейса необходимо проверить командой:

```bash
ip a
```

**Скриншот 23 — Работа tcpdump**

![скриншот](screenshots/23.png)

---

## 11.1. Перехват HTTP-трафика

Для просмотра HTTP-трафика:

```bash
sudo tcpdump -i enp0s3 -n port 80
```

После запуска на VM2 выполняем:

```bash
curl http://192.168.0.142
```

В tcpdump должны появиться сетевые пакеты.

**Скриншот 24 — Перехват HTTP-трафика**

![скриншот](screenshots/24.png)

В процессе можно увидеть установление TCP-соединения и передачу HTTP-запроса.

---

## 11.2. Сохранение трафика в файл

Запускаем:

```bash
sudo tcpdump -i enp0s3 -w traffic.pcap
```

После некоторого времени нажимаем:

```text
Ctrl+C
```

Проверяем созданный файл:

```bash
ls -lh traffic.pcap
```

**Скриншот 25 — Файл traffic.pcap**

![скриншот](screenshots/25.png)

Просматриваем сохранённый трафик:

```bash
sudo tcpdump -r traffic.pcap -n | head -20
```

**Скриншот 26 — Просмотр traffic.pcap**

![скриншот](screenshots/26.png)

---

# 12. Мониторинг системы с помощью top

Для мониторинга загрузки процессора, памяти и процессов используется `top`.

На VM1:

```bash
top
```

**Скриншот 27 — Работа команды top**

![скриншот](screenshots/27.png)

В верхней части `top` отображаются:

- количество процессов;
- загрузка CPU;
- использование оперативной памяти;
- использование Swap;
- Load Average.

Особенно важно обратить внимание на:

```text
load average
```

Это средняя нагрузка на систему за 1, 5 и 15 минут.

Также можно определить количество процессов:

```text
zombie
```

Если значение равно `0`, процессов-зомби нет.

---

# 13. Мониторинг процессов Apache

Для поиска процессов Apache:

```bash
pgrep -d',' apache2
```

Можно посмотреть их через `top`:

```bash
top -p $(pgrep -d',' apache2)
```

**Скриншот 28 — Процессы Apache в top**

![скриншот](screenshots/28.png)

В таблице можно посмотреть:

- PID процесса;
- пользователя;
- загрузку CPU;
- использование памяти;
- состояние процесса.

---

# 14. Создание нагрузки на веб-сервер

Для создания нагрузки можно использовать ApacheBench.

Устанавливаем:

```bash
sudo apt install -y apache2-utils
```

Запускаем тест:

```bash
ab -n 1000 -c 10 http://localhost/
```

где:

- `-n 1000` — выполнить 1000 запросов;
- `-c 10` — одновременно выполнять 10 запросов.

**Скриншот 29 — Тест ApacheBench**

![скриншот](screenshots/29.png)

Во время выполнения теста снова запускаем:

```bash
top
```

или:

```bash
top -p $(pgrep -d',' apache2)
```

**Скриншот 30 — Нагрузка Apache во время теста**

![скриншот](screenshots/30.png)

Можно сравнить загрузку CPU и Load Average до и во время нагрузки.

---

# 17. Вывод

В ходе лабораторной работы была настроена сеть между двумя виртуальными машинами Debian.

Было проверено сетевое соединение между VM1 с IP-адресом `192.168.0.142` и VM2 с IP-адресом `192.168.0.106`.

На серверной виртуальной машине был использован установленный веб-сервер Apache. Была создана HTML-страница и проверен доступ к ней как локально, так и с клиентской виртуальной машины.

Также были настроены SSH и UFW. Для обмена файлами между виртуальными машинами был настроен NFS, а для создания сетевой общей папки — Samba.

С помощью `tcpdump` был выполнен перехват сетевого трафика и сохранение его в файл `traffic.pcap`.

Команда `top` использовалась для анализа загрузки процессора, оперативной памяти, процессов и Load Average. С помощью ApacheBench была создана дополнительная нагрузка на веб-сервер и изучено изменение нагрузки системы.

В результате были получены практические навыки настройки сетевых сервисов Debian и их проверки с клиентской виртуальной машины.
