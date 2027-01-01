# SatomiChat: мультичат для стрима на Twitch, YouTube, TikTok и VK Видео

[English](README.md) · **Русский**

SatomiChat это бесплатный мультичат для Windows и macOS. Он показывает чаты Twitch, YouTube, TikTok LIVE, VK Видео Live, Kick, RUTUBE, GoodGame и ещё 12 площадок в одном окне и выводит их в OBS одним источником «Браузер».

**[Сайт](https://satomi.chat/ru?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=top&utm_term=ru)** · **[Скачать в Steam](https://store.steampowered.com/app/4245350/SatomiChat/?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=top&utm_term=ru)** · **[Помощь](https://satomi.chat/ru/help?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=top&utm_term=ru)**

<img src="images/multichat-window-ru.webp" width="420" alt="Окно SatomiChat: чат Twitch, YouTube, TikTok, Kick и VK Видео в одной ленте">

## Что умеет

- **Все чаты в одной ленте.** У каждого сообщения значок площадки, значки зрителя и смайлы, включая 7TV. Фолловы, подписки, рейды, подарки TikTok и суперчаты приходят цветными карточками в ту же ленту.
- **Чат в OBS.** Одна ссылка показывает все площадки. Виджет работает через облако, даже когда приложение закрыто.
- **Чат поверх игры.** В Windows окно становится прозрачным слоем поверх игры, клики проходят сквозь него. Удобно с одним монитором.
- **Озвучка чата.** Есть фильтр мата и отдельный голос для каждого зрителя. Кого озвучивать, выбирается для каждой площадки.
- **Ответы и модерация.** Одно поле пишет в Twitch, Kick и VK Видео Live сразу или в один канал. Удаление, таймаут и бан на Twitch и Kick.
- **Название и категория стрима.** Меняются сразу на Twitch, Kick и VK Видео Live или на одной площадке. Kick разрешает это только во время стрима.
- **Донаты рядом с сообщениями** из 17 сервисов.
- **Оповещения о стриме.** Когда вы начинаете стрим, пост уходит в Telegram, Discord, ВКонтакте, X или Bluesky.

## Площадки

Чтобы читать чат, входить в аккаунт не нужно: добавьте канал по нику, ссылке или ключу. Исключение X: там можно подключить только свой канал, через вход в аккаунт. Подробно: [Добавление каналов](https://satomi.chat/ru/help/start/add-channels?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=platforms&utm_term=ru).

| Площадка | Чтение | Ответы | Модерация | Счётчик зрителей |
|---|---|---|---|---|
| Twitch | да | да | да | да |
| YouTube | да | нет | нет | да |
| TikTok LIVE | да | нет | нет | да |
| VK Видео Live | да | да | нет | да |
| Kick | да | да | да | да |
| RUTUBE | да | нет | нет | нет |
| GoodGame | да | нет | нет | да |
| Rumble | да | нет | нет | да |
| X | да | нет | нет | да |
| W.TV | да | нет | нет | да |
| CHZZK | да | нет | нет | да |
| SOOP | да | нет | нет | да |
| Picarto | да | нет | нет | да |
| Nimo TV | да | нет | нет | да |
| Vimeo | да | нет | нет | нет |
| VPZone | да | нет | нет | да |
| Tach | да | нет | нет | да |
| Prime.gs | да | нет | нет | да |
| Stream.Space | да | нет | нет | да |

RUTUBE и Vimeo показывают число зрителей только владельцу канала.

## Как вывести чат в OBS

1. Установите SatomiChat из [Steam](https://store.steampowered.com/app/4245350/SatomiChat/?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=ru) и добавьте каналы в **Трансляции и чаты**.
2. Откройте в настройках **Виджет чата**. В блоке **Ссылка для OBS** нажмите **Копировать**.
3. В OBS добавьте в сцену источник **Браузер** и вставьте ссылку в поле **URL**.
4. Задайте размер. Для ленты подойдёт примерно 400 × 600, для одной строки вся ширина × 80.

<img src="images/obs-chat-overlay-ru.webp" width="720" alt="Чат с нескольких площадок поверх игры в OBS Studio через источник «Браузер»">

Та же ссылка работает в Streamlabs Desktop и любой программе с источником «Браузер». Тем оформления 24, площадки для показа можно выбрать. Подробно: [Чат в OBS](https://satomi.chat/ru/help/obs/chat-widget?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=ru).

Другие виджеты для OBS: [счётчик зрителей](https://satomi.chat/ru/help/obs/online-widget?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=ru), [озвучка отдельным источником звука](https://satomi.chat/ru/help/obs/tts-widget?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=ru), [сбор средств](https://satomi.chat/ru/help/obs/fundraise-widget?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=ru) и [док-панель чата](https://satomi.chat/ru/help/obs/chat-dock?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=obs&utm_term=ru), чтобы читать и модерировать прямо в OBS.

## Чат поверх игры на одном мониторе

Включите в настройках **Игровой режим**, запустите игру в окне без рамки и нажмите `Ctrl+G`. На экране останутся только сообщения, а клики уйдут в игру. С «Захватом игры» в OBS зрители этот слой не видят. Подробно: [Игровой режим](https://satomi.chat/ru/help/game/game-mode?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=game&utm_term=ru).

<img src="images/chat-over-game-ru.webp" width="560" alt="Прозрачный чат Twitch, Kick и VK Видео поверх Dota 2">

## Озвучка чата

SatomiChat читает вслух чат со всех площадок, 50 сообщений в день бесплатно. Выберите, кого озвучивать, при желании отдельно для каждой площадки, включите фильтр мата, пропускайте ссылки и ботов, заменяйте слова и дайте постоянному зрителю свой голос. Подробно: [Озвучка](https://satomi.chat/ru/help/tts/enable?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=tts&utm_term=ru), [Кого и что озвучивать](https://satomi.chat/ru/help/tts/filters?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=tts&utm_term=ru).

<img src="images/tts-ru.webp" width="420" alt="Выбор голоса озвучки для зрителя из меню сообщения">

## Сервисы донатов

DonationAlerts, DonatePay, Donatty, DonateX, Donate.Stream, MemeAlerts, StreamElements, Streamlabs, Ko-fi, Patreon, Fourthwall, Throne, Buy Me a Coffee, TipeeeStream, Tipply, Donatello и Donatik. Как подключить: [Сервисы донатов](https://satomi.chat/ru/help/donations/connect?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=donations&utm_term=ru).

## Бесплатно и с Satomi Pro

| | Бесплатно | Satomi Pro |
|---|---|---|
| Площадки | все 19 | все 19 |
| Каналов на каждой площадке | 1 | до 10 |
| Озвучка в день | 50 сообщений | до 5 000 |
| Темы чата для OBS | стандартная | все 24 |
| Оповещения о стриме | первое | о каждом стриме |
| Игровой режим, модерация, донаты | да | да |

Satomi Pro оплачивается через Steam, на месяц или на год. Цена зависит от страны.

## Что нужно для работы

Windows 10 или 11 (64-бит) либо macOS 12 и новее, на Mac с процессором Apple или Intel. Для установки и запуска нужен Steam. Игровой режим пока только в Windows.

## Частые вопросы

**Можно ли через SatomiChat стримить на несколько площадок?**
Нет, программа работает с чатом. Видео отправляйте через OBS с плагином или сервисом мультистрима, а чат со всех площадок соберёт SatomiChat.

**Работает ли он вместе с Restream или Streamlabs?**
Да. SatomiChat подключается к вашим каналам на самих площадках, поэтому неважно, чем вы стримите.

**Нужен ли ключ трансляции для чата TikTok?**
Нет. Введите свой ник в TikTok и начните стрим, чат и подарки появятся в ленте.

**Это открытый код?**
Нет. В этом репозитории описание и снимки. Само приложение в [Steam](https://store.steampowered.com/app/4245350/SatomiChat/?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=faq&utm_term=ru).

**Куда писать, если что-то не работает?**
Загляните в [справку](https://satomi.chat/ru/help?utm_source=github.com&utm_medium=repository&utm_campaign=readme&utm_content=faq&utm_term=ru) или спросите в [обсуждениях Steam](https://steamcommunity.com/app/4245350/discussions/).
