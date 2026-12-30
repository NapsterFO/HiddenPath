<div align="center">

<img src="icon.png" width="96" alt="Hidden Path">

# Hidden Path

**Обход блокировок для Windows в одном окне.**<br>
YouTube, Discord и заблокированные сайты работают через zapret, без VPN. Сайты, которые сами не пускают из России, идут через ваш сервер VLESS. Остальной интернет идёт напрямую.

[![Скачать](https://img.shields.io/github/v/release/NapsterFO/HiddenPath?label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C&style=for-the-badge&color=8f5bff)](https://github.com/NapsterFO/HiddenPath/releases/latest/download/HiddenPath-Setup.exe)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-22e4ff?style=for-the-badge)

<img src="docs/home.png" width="860" alt="Главный экран Hidden Path">

</div>

## Как это работает

У каждого сайта свой путь, и выбираете его вы:

| Путь | Для чего | Пример |
|---|---|---|
| **zapret** | Сайт режет провайдер: долго грузится, обрывается соединение | YouTube, Discord, rutracker.org |
| **Ваш сервер VLESS** | Сайт сам не пускает из России: «403», «Access Denied», «недоступно в вашем регионе» | intel.com, chatgpt.com, Claude |
| **Напрямую** | Всё остальное | банки, Госуслуги, игры, `.ru` |

Банки и российские сайты не видят иностранный IP, а лишние сайты не замедляются.

## Что умеет

- **zapret одним тумблером.** Включите «Обход блокировок»: программа скачает свежий [zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube), переберёт стратегии и оставит ту, при которой у вас всё открывается. Сама, без вашей команды, она ничего не скачивает и не перебирает. Пока идёт подбор, VPN работает и переключается как обычно. Свой сайт добавляется одной строкой: можно вставить ссылку прямо из браузера.
- **Свой сервер VLESS (Xray).** Вставьте ссылку подписки 3x-ui или ключ `vless://`. Если ключ перестал работать, программа сама найдёт рабочий в подписке.
- **Весь интернет через VLESS, кроме RU.** Один переключатель: зарубежные сайты идут через сервер, а `.ru`, `.рф`, Яндекс, VK, Госуслуги, банки и локальная сеть идут напрямую.
- **Программы через VPN.** Telegram, Claude, ChatGPT и любые программы из вашего списка идут через сервер целиком, даже если не видят системный прокси (режим TUN).
- **Сайты целиком.** К сайту из списка сами добавляются его служебные домены: к `claude.com` добавляются `claude.ai` и `anthropic.com`, к YouTube его CDN.
- **Прокси для Telegram Desktop** [tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy). Работает без своего сервера.
- **Все настройки `service.bat` в окне:** Game Filter, IPSet, fake-файлы. Они не сбрасываются при обновлении zapret.
- **Работает в фоне.** Значок у часов, запуск вместе с Windows, zapret и Xray обновляются кнопкой.
- **Обновляется сама.** Когда выходит новая версия, Hidden Path показывает уведомление и ставит её кнопкой «Обновить приложение».

<div align="center">
<img src="docs/vpn.png" width="430" alt="Вкладка «Через VPN»"> <img src="docs/settings.png" width="430" alt="Настройки">
<br>
<img src="docs/sites.png" width="860" alt="Вкладка «Сайты»">
</div>

## Установка

1. Скачайте [**HiddenPath-Setup.exe**](https://github.com/NapsterFO/HiddenPath/releases/latest/download/HiddenPath-Setup.exe).
2. Запустите установщик и, если нужно, отметьте «Запускать вместе с Windows» и «Ярлык на рабочем столе».
3. На главной включите тумблер «Обход блокировок»: программа скачает zapret и подберёт стратегию. Это занимает около минуты. Дальше при каждом запуске включается найденная стратегия, а подобрать заново можно кнопкой «Проверить и запустить».

Дальше обновления ставятся из самой программы.

Программе нужны права администратора: без них не работают драйвер WinDivert (zapret) и сетевой адаптер (режим TUN). Установщик не подписан, поэтому Windows может показать «Система Windows защитила ваш компьютер»: нажмите «Подробнее» → «Выполнить в любом случае». Антивирус может ругаться на `winws2.exe` (в старых версиях `winws.exe`) из zapret. Это известное ложное срабатывание на WinDivert, подробности в [репозитории zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube).

## Свой сервер VLESS

Для zapret сервер не нужен. Вкладка «Через VPN» пригодится, только если у вас есть свой сервер, например с панелью [3x-ui](https://github.com/MHSanaei/3x-ui):

- **Подписка:** в 3x-ui откройте «Клиенты» → «Поделиться», скопируйте ссылку подписки и вставьте её в поле «Подписка 3x-ui».
- **Ключ:** или вставьте ключ `vless://…` вручную.
- **Панель:** по желанию сохраните ссылку на свою панель 3x-ui, и она будет открываться кнопкой.

В программе нет чужих ключей и серверов: всё, что идёт через VPN, идёт только через ваш сервер. Ключи хранятся только у вас на компьютере.

## Если что-то не работает

- **Сайт из списка «Сайты» не открывается.** Скорее всего, его блокируют по IP. Включите в «Настройках» IPSet `loaded` или добавьте сайт во вкладку «Через VPN».
- **Сайт пишет «403» или «недоступно в вашем регионе».** zapret тут не поможет: добавьте сайт во вкладку «Через VPN».
- **«Сертификат сайта не прошёл проверку».** HTTPS перехватывает антивирус (проверка защищённых соединений в Kaspersky, ESET и т. п.) или другой VPN. Добавьте Hidden Path в исключения.
- **«Ссылка подписки больше не действует» или «ключ к нему больше не подходит».** На сервере сменили настройки. Откройте 3x-ui, скопируйте новую ссылку подписки и вставьте её во вкладке «Через VPN».
- **Другой VPN в режиме TUN** (Happ, v2RayTun, Amnezia) на время работы «Программ через VPN» выключите.

## Благодарности

Отдельное спасибо **[Flowseal](https://github.com/flowseal)**: Hidden Path вдохновлён его проектами и объединяет в одном приложении несколько разных программ и функций.

- [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube) — сборка zapret со стратегиями для Windows.
- [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) — прокси для Telegram Desktop.
- [bol-van/zapret](https://github.com/bol-van/zapret) — сам zapret.
- [XTLS/Xray-core](https://github.com/XTLS/Xray-core) — VLESS, маршрутизация и TUN.
- [pywebview](https://github.com/r0x0r/pywebview), [pystray](https://github.com/moses-palmer/pystray), [Inno Setup](https://jrsoftware.org/isinfo.php).

zapret, tg-ws-proxy и Xray не входят в установщик: программа скачивает их с официальных страниц релизов на GitHub.

## Сборка из исходников

Нужны Python 3.12+ и [Inno Setup 6](https://jrsoftware.org/isinfo.php). Запустите:

```bat
build_installer.bat
```

Готовый установщик появится в `installer\HiddenPath-Setup.exe`.

Установщики в [релизах](https://github.com/NapsterFO/HiddenPath/releases) собираются не на чьём-то компьютере, а на GitHub Actions из кода этого репозитория: [`.github/workflows/release.yml`](.github/workflows/release.yml).

## Что программа меняет в системе и куда подключается

**Изменения в системе** (все включаются вами и откатываются при выключении или удалении программы):
- **Системный прокси Windows** — пока включён VLESS. При выключении и при удалении возвращается прежняя настройка.
- **Драйвер WinDivert** — его запускает zapret, пока включён «Обход блокировок».
- **Виртуальный сетевой адаптер** — только в режиме «Программы через VPN».
- **Задача Планировщика** для запуска вместе с Windows — по галочке в установщике или в программе.

**Сетевые подключения.** Hidden Path не собирает и никуда не отправляет данные о вас и ваших действиях. Сама программа подключается только:
- к **GitHub** (`api.github.com`, `github.com`, `raw.githubusercontent.com`) — проверить и скачать новые версии самой программы, zapret, Xray, tg-ws-proxy и список IPSet;
- к **YouTube и Discord** (`www.youtube.com`, `i.ytimg.com`, `redirector.googlevideo.com`, `discord.com`, `gateway.discord.gg`, `cdn.discordapp.com`) — проверить, открываются ли они, когда подбирается стратегия zapret;
- к **вашей подписке 3x-ui и вашему серверу VLESS**, если вы их указали, и через ваш сервер — к `cloudflare.com`, чтобы показать IP и страну сервера.

Автоматическую проверку обновлений программы делает запрос к GitHub раз в 6 часов. Ничего, кроме обычного запроса к странице релизов, при этом не отправляется.

## Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org)

- Committers and reviewers: [NapsterFO](https://github.com/NapsterFO)
- Approvers: [NapsterFO](https://github.com/NapsterFO)

Подписываются только файлы, собранные на GitHub Actions из этого репозитория; каждую подпись вручную одобряет владелец проекта.

Privacy policy: см. раздел [«Что программа меняет в системе и куда подключается»](#что-программа-меняет-в-системе-и-куда-подключается) — там перечислены все подключения программы. Данные о пользователе программа не собирает и не отправляет.

<div align="center"><sub>by <b>Napster</b></sub></div>
