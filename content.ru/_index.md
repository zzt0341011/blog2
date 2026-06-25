---
title: Руководство по клиенту Sing-box GUI
type: docs
---

## Introduction to Sing-box

[Sing-box](https://github.com/SagerNet/sing-box) — это программное обеспечение с открытым исходным кодом, которое может изменить ваш интернет IP-адрес, используя сервер. Например, если [ChatGPT](https://chatgpt.com/) не поддерживается в вашей стране, вы можете использовать это программное обеспечение для доступа к нему. Sing-box похож на такие приложения, как v2rayN, Clash for Windows, Clash.Meta, [Hiddify](https://hiddify.me/ru), [v2box](https://v2box.pro/ru), [Shadowrocket](https://shadowrocket.ink/ru), [Karing](https://karing.biz/ru), [flclash](https://flclash.xyz),[mahsang](https://mahsang.pro),Surge и Stash, [npvtunnel](https://npvtunnel.dev/ru/),но предлагает несколько уникальных функций. Например, он доступен для бесплатной загрузки в Apple App Store, без необходимости оплачивать загрузку. Sing-box поддерживает различные протоколы, включая Shadowrockets, Vmess, [Vless](https://vless.app/ru), Reality, Trojan и Hysteria2.

![sing-box介绍](https://sing-box.info/img/sing-box介绍.jpg)

## На каких платформах поддерживается Sing-box?

Sing-box поддерживает несколько платформ, включая:

1. **Windows**
2. **macOS**
3. **Linux**
4. **iOS** (через поддерживаемые клиенты, такие как Shadowrocket, Surge и другие)
5. **Android** (через поддерживаемые клиенты, такие как Clash for Android и другие)

Эти платформы могут использовать Sing-box для выполнения функций прокси, хотя поддерживаемые клиенты могут различаться в зависимости от системы, но основные функции доступны на всех этих операционных системах.


## Ссылка для загрузки Sing-box

| Номер | Платформа | Название
 | Скачать | Ядро |
|---|---|---|---|---|
| 1 | Android | [nekobox](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B9%D1%82%D0%B5-Android-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82-Sing-Box-Nekobox/) | [Нажмите для загрузки](https://sing-box.info/soft/NB4A-1.3.1-armeabi-v7a.apk) | sing-box |
| 2 | windows | [nekoray-3.26](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%9A%D0%B0%D0%BA-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-Sing-Box-%D0%B2-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B8-%D0%B4%D0%BB%D1%8F-Windows--n/) | [Нажмите для загрузки](https://pan1.mene.lol/s/8kETK) | sing-box |
| 3 | ios | [sing-box VT](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%BA%D0%B0%D0%BA-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-Sing-Box-VT-%D0%BD%D0%B0-iPhone/) | [Нажмите для загрузки](https://apps.apple.com/us/app/sing-box-vt/id6673731168)  | sing-box |
| 4 | windows | [GUI.for.SingBox](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E-GUI.for.SingBox/) | [Нажмите для загрузки](https://sing-box.info/soft/GUI.for.SingBox-windows-amd64.zip) | sing-box |
[](https://sing-box.info/zh/docs/%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B/%E5%A6%82%E4%BD%95%E5%9C%A8iphone%E4%B8%8A%E4%BD%BF%E7%94%A8sing-box/)

## Рекомендованные VPN-провайдеры

* Следующие провайдеры взимают оплату в зависимости от объёма трафика, на их сайтах есть инструкции по установке и использованию программного обеспечения.
* После покупки трафика **нет ограничения по времени** — использование продолжается, пока не израсходуется весь объём данных.

| Название | Цена | Трафик | Узлы |
| :--- | :--- | :--- | :--- |
| [Моцзе](https://1.jnk.ink/L4q20S) | 1 ¥ | 1 ГБ | 30 |
| [Ванцзи Экспресс](https://1.jnk.ink/ad2RVl) | 7 ¥ | 20 ГБ | 54 |
| [Нюби](https://1.jnk.ink/LYet7x) | 14 ¥ | 200 ГБ | 31 |
| [Фэйту](https://1.jnk.ink/bbXkiN) | 30 ¥ | 100 ГБ | 80 |
| [Нунфу Спринг](https://1.jnk.ink/i1fXTMYk) | 45 ¥ | 200 ГБ | 40 |
| [Баобэй Клауд](https://1.jnk.ink/xxPwfy) | 55 ¥ | 600 ГБ | 64 |
| [Фридом Кэт](https://1.jnk.ink/haO8Dr) | 89 ¥ | 200 ГБ | 71 |
| [fscloud](https://1.jnk.ink/nKXcqQ) | 99 ¥ | 1000 ГБ | 82 |


* [leeulen60@gmail.com](mailto:leeulen60@gmail.com)


- [Бесплатный обмен узлами Sing-box, длительное обновление](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%91%D0%B5%D1%81%D0%BF%D0%BB%D0%B0%D1%82%D0%BD%D1%8B%D0%B9-%D1%83%D0%B7%D0%B5%D0%BB-Sing-Box-%D0%B4%D0%BE%D0%BB%D0%B3%D0%BE%D1%81%D1%80%D0%BE%D1%87%D0%BD%D1%8B%D0%B5-%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F/)

- [Метод использования Sing-box для Android](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B9%D1%82%D0%B5-Android-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82-Sing-Box-Nekobox/)

- [Метод использования Sing-box для Windows - gui.for.singbox](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E-GUI.for.SingBox/)

- [Метод использования Sing-box для Windows - nekoray](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%9A%D0%B0%D0%BA-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-Sing-Box-%D0%B2-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B8-%D0%B4%D0%BB%D1%8F-Windows--n/)

- [Метод использования Sing-box на компьютере Apple](https://sing-box.info/ru/docs/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8E/%D0%BA%D0%B0%D0%BA-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-Sing-Box-VT-%D0%BD%D0%B0-iPhone/)












