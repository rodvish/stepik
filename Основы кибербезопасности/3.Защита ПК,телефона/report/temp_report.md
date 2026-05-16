---
## Front matter
title: "Отчёт по внешнему курсу"
subtitle: "Защита ПК, телефона"
author: "Вишняков Родион Сергеевич"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Изучить: Шифрование диска, пароли, фишинг, вирусы, безопасность мессенджеров

# Выполнение лабораторной работы

Можно зашифровать даже ту часть диска, откуда загружается операционная система. Тогда при включении компьютера спросят пароль.

![1](image/1.png){ #fig:001 width=70% height=70% }

Один и тот же ключ используется и для шифрования, и для расшифровки. Это быстро и подходит для больших объёмов данных.

![2](image/2.png){ #fig:002 width=70% height=70% }

BitLocker встроен в Windows, VeraCrypt — бесплатная программа. Disk Utility — это утилита для дисков в Mac, но она не шифрует (только форматирует), а Wireshark — это анализатор трафика, не для шифрования.

![3](image/3.png){ #fig:003 width=70% height=70% }

Этот пароль содержит буквы разного регистра, цифры и спецсимволы, при этом достаточно длинный. Остальные — только буквы или простые комбинации.

![4](image/4.png){ #fig:004 width=70% height=70% }

Менеджеры (например, KeepassXC) хранят пароли в зашифрованном виде. Записывать на стикере, в заметках на телефоне или на рабочем столе — опасно.

![5](image/5.png){ #fig:005 width=70% height=70% }

Капча отличает человека от компьютерной программы, чтобы бот не мог подбирать пароли тысячами в секунду.

![6](image/6.png){ #fig:006 width=70% height=70% }

Сервер хранит не сам пароль, а его хэш (преобразованное значение). Если базу украдут, злоумышленник не увидит ваши настоящие пароли.

![7](image/7.png){ #fig:006 width=70% height=70% }

Соль — это случайные данные, которые добавляются к паролю перед хэшированием. Даже у одинаковых паролей будут разные хэши, поэтому злоумышленнику придётся перебирать каждый пароль отдельно, что очень медленно.

![8](image/8.png){ #fig:007 width=70% height=70% }

Все перечисленные меры помогают: длинные пароли сложнее подобрать, разные пароли не дают взломать всё сразу, смена паролей ограничивает время атаки, капча мешает автоматическому перебору.

![9](image/9.png){ #fig:007 width=70% height=70% }

Настоящие адреса Сбербанка — sberbank.ru, а Яндекса — yandex.ru. Подозрительные домены вроде wix.ru или ucoz.ru — это чужие сайты, которые маскируются под банк или почту.

![10](image/10.png){ #fig:007 width=70% height=70% }

Злоумышленники могут подделать адрес отправителя (spoofing). Письмо выглядит так, будто его прислал ваш друг, но на самом деле это мошенник.

![11](image/11.png){ #fig:008 width=70% height=70% }

Спуфинг — это когда в письме написан чужой адрес (например, вашего друга), а отправил его хакер.

![12](image/12.png){ #fig:009 width=70% height=70% }
 
Троян притворяется полезной программой (например, установщиком Flash Player), но на деле вредит. Не обязательно шифрует данные, не только под Windows, и разработан не греками.

![13](image/13.png){ #fig:009 width=70% height=70% }

Для каждого нового сообщения (или сеанса) генерируется отдельный ключ. Это обеспечивает «прямую секретность» — даже если один ключ украдут, старые сообщения останутся зашифрованными.

![14](image/14.png){ #fig:009 width=70% height=70% }

Сервер видит только зашифрованные данные и не может прочитать сообщение. Расшифровать его могут только отправитель и получатель.

![15](image/15.png){ #fig:009 width=70% height=70% } 

# Вывод

Мы изучили: Шифрование диска, пароли, фишинг, вирусы, безопасность мессенджеров
