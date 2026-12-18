## Пакеты плагинов для проигрывателя DeaDBeeF
---------------------------------------------
DeaDBeeF Plugin Packages

## О репозитории:
-----------------

В данном репозитории мной были собраны 64-х битные установочные бинарные пакеты некоторых плагинов для аудиопроигрывателя DeaDBeeF.

**Внимание! Установочные бинарные пакеты плагинов собраны для стабильного DeaDBeeF-static установленного из deb-пакета с [официального сайта](https://deadbeef.sourceforge.io/download.html). Если вы собрали DeaDBeeF-devel из [исходников](https://github.com/DeaDBeeF-Player/deadbeef), то путь к папке с плагинами будет другим. В таком случае, [скачайте](https://deadbeef.sourceforge.io/plugins.html) и скопируйте файлы плагинов в соответстветствующую папку.**

## Содержимое:
--------------

* `Mericlebeef sleep timer` - 64-х битные deb и rpm-пакеты плагина Mericlebeef sleep timer для проигрывателя DeaDBeeF для дистрибутивов на базе Debian и RedHat Linux. Скриншоты и контрольные суммы.
---
* `deadbeef-dr-meter-linux-x86_64` - 64-х битные deb и rpm-пакеты плагина Dynamic Range Meter для проигрывателя DeaDBeeF для дистрибутивов на базе Debian и RedHat Linux. Скриншоты и контрольные суммы.
---
* `ChangeLog` - история изменений
* `README.md` - данный файл описания

## Установка/Удаление плагинов:
-------------------------------

## Linux
--------

## Dynamic Range Meter Plugin
-----------------------------

Плагин Dynamic Range Meter для DeaDBeeF Player - выводит журнал динамического диапазона.

<p align="center"><img width=100% alt="screenshot" src="./deadbeef-dr-meter-linux-x86_64/99646ef/deadbeef-dr-meter-99646ef.jpg"></p>

<details><summary>Установка/Удаление плагина</summary>

## Установка/Удаление Dynamic Range Meter Plugin с помощью пакетного менеджера:
---------------------------------------------------------------------------------

### 1.Клонируйте GitHub репозиторий DeaDBeeF Plugin Packages:
```
$ cd /tmp/
$ git clone https://github.com/Konstantin-Kuney/DeaDBeeF-Plugin-Packages.git
```

### 2.Перейдите в папку с плагином:
```
$ cd DeaDBeeF-Plugin-Packages/deadbeef-dr-meter-linux-x86_64/99646ef/
```

### 3.Установите пакет deadbeef-dr-meter с помощью пакетного менеджера:

Debian/Ubuntu:
```
$ sudo dpkg -i deadbeef-dr-meter_99646ef-1_amd64.deb
```

RedHat/Fedora:
```
$ sudo dnf install deadbeef-dr-meter-99646ef-2.x86_64.rpm
```

### 4.Удаление deadbeef-dr-meter с помощью пакетного менеджера:

Debian/Ubuntu:
```
$ sudo apt-get purge deadbeef-dr-meter
```

RedHat/Fedora:
```
$ sudo dnf remove deadbeef-dr-meter
```

</details>

## Mericlebeef Sleep Timer Plugin
---------------------------------

**Mericlebeef** - Таймер сна для музыкального проигрывателя DeaDBeeF.

* v1.0 - Остановка воспроизведения по заданному времени
* v1.1 - Приостановка воспроизведения по заданному времени (пауза).
  Идеально для прослушивания аудиокниг!

<p align="center"><img width=100% alt="screenshot" src="./Mericlebeef sleep timer/v1.0/mericlebeef_rus_playbackmenu.webp"></p>

<details><summary>Установка/Удаление плагина</summary>

## Установка/Удаление Mericlebeef Sleep Timer Plugin с помощью пакетного менеджера:
---------------------------------------------------------------------------------

### 1.Клонируйте GitHub репозиторий DeaDBeeF Plugin Packages:
```
$ cd /tmp/
$ git clone https://github.com/Konstantin-Kuney/DeaDBeeF-Plugin-Packages.git
```

### 2.Перейдите в папку с плагином:
```
$ cd DeaDBeeF-Plugin-Packages/Mericlebeef\ sleep\ timer/v1.1/
```

### 3.Установите пакет mericlebeef-rus-playbackmenu с помощью пакетного менеджера:

Debian/Ubuntu:
```
sudo dpkg -i mericlebeef-rus-playbackmenu-1.1_1.1.20261217-1_amd64.deb
```

RedHat/Fedora:
```
sudo dnf install mericlebeef-rus-playbackmenu-1.1-1.1.20261217-2.x86_64.rpm
```

### 4.Удаление deadbeef-dr-meter с помощью пакетного менеджера:

Debian/Ubuntu:
```
$ sudo apt-get purge mericlebeef-rus-playbackmenu-1.1
```

RedHat/Fedora:
```
$ sudo dnf remove mericlebeef-rus-playbackmenu-1.1
```

</details>

## Дополнительная информация:
-----------------------------

[Официальный сайт проигрывателя DeadBeef](https://deadbeef.sourceforge.io/)

[GitHub репозиторий DeadBeef](https://github.com/DeaDBeeF-Player/deadbeef)

[Старые версии DeadBeef](https://sourceforge.net/projects/deadbeef/files/)

[Плагины для проигрывателя DeadBeef](https://deadbeef.sourceforge.io/plugins.html)

[GitHub репозиторий плагина Mericlebeef sleep timer](https://github.com/Konstantin-Kuney/DeaDBeeF-Sleep-Timer)

[GitHub репозиторий плагина deadbeef-dr-meter](https://github.com/dakeryas/deadbeef-dr-meter)



