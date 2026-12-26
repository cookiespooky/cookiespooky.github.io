---
type: page
slug: timeline
title: "Лента изменений"
description: "Что нового в открытых проектах Антона Ложкина: по одной строке на каждое заметное изменение, от нового к старому."
draft: false

hero_kicker: "Лента"
hero_title: "Что нового"
hero_lead: "Изменения в открытых проектах — по одной строке на каждое заметное со стороны: новое, улучшенное, исправленное, не получившееся и отложенное."
visual: "/assets/visuals/timeline.svg"
og_image: "/assets/visuals/timeline.png"
---

*143 изменения в 13 проектах: с 6 февраля 2026 по 26 декабря 2026.*


## 26 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Life OS можно скачать с GitHub и установить у себя. В Threesome with models можно собрать несколько ИИ-помощников в одном чате и вмешаться в их спор в любой момент.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Главная страница</span><span class="tl-text">В чате можно развернуть ход работы Claude и Codex, открыть картинку из сообщения и скачать её. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-text">Исходный код Life OS открыт на GitHub, и теперь можно установить ядро для работы со своими файлами и отдельно подключить панель с чатом и экраном «Сегодня». <a class="tl-more" href="https://github.com/cookiespooky/lifeos">Открыть →</a></span></li>
<li><span class="tl-part">Главная страница</span><span class="tl-text">На iPhone при первом входе «Сегодня» получает доступ к данным без повторного открытия страницы. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Страница «Сегодня»</span><span class="tl-text">На странице «Сегодня» можно добавить кнопку обновления показателей. Запрос выполняется без обращения к чату. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/today/">Открыть →</a></span></li>
<li><span class="tl-part">Главная страница</span><span class="tl-text">На телефоне панель открывает «Сегодня» после входа. Если браузер не может записать кэш, данные всё равно загружаются по сети. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Главная страница</span><span class="tl-text">При открытии панели виден индикатор загрузки. В редакторе можно скопировать путь к файлу для чата. Страницу можно убрать из бокового меню и оставить ссылку на неё на главной. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Статистика соцсетей</span><span class="tl-text">Раздел «Соцсети» в панели теперь подключают отдельно для каждого хранилища. Показатели можно вывести на «Сегодня» и без этого раздела. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/social-stats/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/threesome-ai">Threesome with models</a></div>
<ul class="tl-list">
<li><span class="tl-text">Вышел чат с открытым кодом, в котором Claude, GPT и другие ИИ-помощники видят ответы друг друга. Можно попросить их проверить один ответ на всех или дать каждому высказаться отдельно.</span></li>
</ul>
</div>


## 25 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышло исправление Notepub для сборки сайтов на Windows. В тестовой сборке Life OS исправили установку плагина в папки с пробелами.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Сводка нового</span><span class="tl-text">В тестовой сборке для Windows зависший сборщик сводки больше не меняет сохранённые данные после остановки. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/news/">Открыть →</a></span></li>
<li><span class="tl-kind">исправлено</span><span class="tl-text">В тестовой сборке для Windows исправлена установка плагина Obsidian в хранилища с пробелами в пути.</span></li>
<li><span class="tl-part">Сайт из своих записей</span><span class="tl-text">Образец сайта из заметок собирается на Windows с Notepub 0.1.11. Скрипт сам находит Python, установленный вместе с ядром. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/site/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/notepub">Notepub</a></div>
<ul class="tl-list">
<li><span class="tl-kind">исправлено</span><span class="tl-text">В Notepub 0.1.11 исправлена ошибка «Отказано в доступе», которая прерывала сборку сайта на Windows при сохранении индекса.</span></li>
</ul>
</div>


## 23 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Проверил сборку сайта на Windows и первый запуск пульта Life OS. Уточнил, какие банковские операции доступны.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Главная страница</span><span class="tl-text">При первом запуске пульт добавляет примеры только в пустую папку. Если там уже есть записи, проверка подсказывает, как добавить страницу вручную. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Главная страница</span><span class="tl-text">Проверка пустого пульта сообщает порядок первого запуска, не создавая страницы сама. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Деньги: план и факт</span><span class="tl-text">Уточнены границы банков: ВТБ пока предоставляет только локальную диагностику без сетевого чтения. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/money/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/notepub">Notepub</a></div>
<ul class="tl-list">
<li><span class="tl-kind">исправлено</span><span class="tl-text">На Windows исправил запись индекса. Проверил на сборке сайта Life OS. Исправление пока доступно только в локальной сборке.</span></li>
</ul>
</div>


## 22 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышел Медиамейкер: ролики с голосом, мультики с персонажами и картинки по шаблонам, сначала как страница для правок, потом как видео в нужном формате. Автопостер теперь публикует и в Telegram-канал; в Life OS уточнён состав ядра и отдельной панели, первый запуск начинается с местного вопроса, а сводка не запускает занятый источник повторно.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Главная страница</span><span class="tl-text">В описании Life OS отдельно названы ядро, панель и подключения, которые требуют индивидуальной настройки. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Сводка нового</span><span class="tl-text">Первый запуск Life OS начинается с одного вопроса по своим файлам; подключение источников и установка выбираются после первого местного результата. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/news/">Открыть →</a></span></li>
<li><span class="tl-part">Задачи</span><span class="tl-text">Первый список задач можно получить короче, сохранив ссылку на исходную строку и доступ к полной записи. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/tasks/">Открыть →</a></span></li>
<li><span class="tl-part">Сводка нового</span><span class="tl-text">Повторный запрос сводки сообщает о занятом источнике и не начинает второй одновременный разбор. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/news/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/autoposter">Автопостер</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Автопостер публикует и в Telegram-канал: утверждённые посты уходят через вашего бота, а просмотры канала возвращаются к нейронке для следующей пачки.</span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/mediamaker">Медиамейкер</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">В Медиамейкере появились мультики с персонажами: персонаж придумывается один раз и переходит из фильма в фильм, сценарий утверждается по сценам, фильм сначала можно посмотреть и перемотать на странице, потом он записывается в видео со звуком.</span></li>
<li><span class="tl-text">Вышел Медиамейкер: анимированные ролики с голосом и картинки по шаблонам по описанию словами или по примеру. Сначала страница, которую можно посмотреть и поправить, потом видео в любом формате, от вертикального до широкого.</span></li>
</ul>
</div>


## 21 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышли Гусь для Mac, Windows и Android, который гуляет по экрану и отвечает голосом, а распознавание речи на компьютере ставит одной кнопкой, и Proxy Tunnel 1.4.1: зависшее соединение с сервером программа теперь находит и переподключает сама.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/cases/proxy-tunnel/">Proxy Tunnel</a></div>
<ul class="tl-list">
<li><span class="tl-kind">исправлено</span><span class="tl-text">Proxy Tunnel 1.4.1 для Mac и Windows: программа замечает, что соединение с сервером зависло, и переподключается сама, а занятый большим запросом туннель не обрывает. <a class="tl-more" href="https://antonlozhkin.ru/cases/proxy-tunnel/#chto-novogo">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/goose">Гусь</a></div>
<ul class="tl-list">
<li><span class="tl-text">Вышел Гусь для Mac, Windows и Android. Он гуляет по экрану, даёт таскать себя за шею и отвечает голосом, а на телефоне работает без интернета.</span></li>
<li><span class="tl-kind">исправлено</span><span class="tl-text">Гусь для Mac больше не портит собственную подпись во время работы: раньше macOS могла счесть программу повреждённой.</span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">На Mac и Windows Гусь сам ставит распознавание речи одной кнопкой в настройках: без терминала и без Python.</span></li>
</ul>
</div>


## 19 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышел Dictator: локальная диктовка по клавише для Мака и Windows, русская речь с пунктуацией распознаётся без облака.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/dictator">Dictator</a></div>
<ul class="tl-list">
<li><span class="tl-text">Можно диктовать в любое поле ввода на Маке и Windows: зажать клавишу, сказать, отпустить — текст с пунктуацией вставится сам, а распознавание идёт на компьютере, без облака.</span></li>
</ul>
</div>


## 17 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Автопостер научился отвечать на кодовое слово под постами и показывать ссылки карточкой.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/autoposter">Автопостер</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Автопостер отвечает на кодовое слово под вашими постами по утверждённому правилу и показывает ссылки в постах карточкой</span></li>
</ul>
</div>


## 10 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>В tg-tool вышел граф своего круга в Telegram, а документы Life OS стали отдельным открытым инструментом docgen: счёт, договор, акт или КП из шаблона и записей, с суммой прописью и без придуманных полей.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/tg-tool">tg-tool</a></div>
<ul class="tl-list">
<li><span class="tl-text">В tg-tool появился граф своего круга в Telegram: люди, группы и связи между ними — одна HTML-страница, которая открывается без сети и не уходит в интернет; по таблице людей можно фильтровать, у каждого — его фото и то, что он писал о себе.</span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/docgen">docgen</a></div>
<ul class="tl-list">
<li><span class="tl-text">Вышел docgen 0.1.0: счёт, договор, акт или КП собираются в PDF из шаблона Markdown — из готовых полей или из записи документа, её сторон и строк сделки; сумма и дата прописью, следующий номер, а каждое пустое поле называется, а не придумывается. Русский и английский словари в комплекте.</span></li>
</ul>
</div>


## 8 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышел tg-tool: открытый инструмент, который даёт ИИ-помощнику Telegram без доступа к аккаунту — через бота-приёмник с шифрованием и чтение без права отправки.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/tg-tool">tg-tool</a></div>
<ul class="tl-list">
<li><span class="tl-text">Вышел tg-tool 0.1.0: ИИ-помощник получает пересланное и сообщения рабочих чатов через бота-приёмник, который шифрует всё на сервере ключом владельца, и читает новое в личном аккаунте Telegram без отметок о прочтении и без права что-либо отправить.</span></li>
</ul>
</div>


## 7 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышел Автопостер: открытая очередь постов для Threads, где ИИ-помощник пишет черновики, человек утверждает, а статистика возвращается в следующую пачку.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/autoposter">Автопостер</a></div>
<ul class="tl-list">
<li><span class="tl-text">Вышел Автопостер 0.1.0: ИИ-помощник пишет черновики для Threads по залетевшим постам аккаунта, выходят только утверждённые, по расписанию, с видео и каруселями, а статистика возвращается к нему для следующей пачки.</span></li>
</ul>
</div>


## 6 декабря 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышел Proxy Tunnel 1.4: проверка соединения понимает серверы с выходом по IPv6, а история изменений теперь видна прямо в программе.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/cases/proxy-tunnel/">Proxy Tunnel</a></div>
<ul class="tl-list">
<li><span class="tl-kind">исправлено</span><span class="tl-text">Proxy Tunnel 1.4: проверка соединения не ошибается на серверах, которые выходят в интернет по IPv6, а в окне справки появилась история изменений. <a class="tl-more" href="https://antonlozhkin.ru/cases/proxy-tunnel/#chto-novogo">Открыть →</a></span></li>
</ul>
</div>


## 20 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>У ленты изменений появилась схема, а в инструкции об агенте — замер: ошибки шли от устаревших фактов в правилах, а не от нехватки контекста.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">В инструкции о том, как агент перестаёт читать весь проект, новый замер: агент ошибался не от нехватки контекста, а от устаревших фактов в правилах, и после их чистки ответил верно на все 20 вопросов. <a class="tl-more" href="https://antonlozhkin.ru/notes/kak-agent-ne-chitaet-ves-proekt/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Над лентой изменений появилась схема — она же превью ссылки на ленту. <a class="tl-more" href="https://antonlozhkin.ru/timeline/">Открыть →</a></span></li>
</ul>
</div>


## 19 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Life OS зовёт тестировщиков: до открытия кода систему можно попробовать на своём проекте, написав в Telegram.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-text">Желающие потестировать Life OS на своих проектах до открытия кода могут написать в Telegram прямо с сайта <a class="tl-more" href="https://lifeos.antonlozhkin.ru/#start">Открыть →</a></span></li>
</ul>
</div>


## 17 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Life OS стал безопаснее снаружи: пульт с телефона открывается только на своём устройстве, а сервер в пути ничего не видит. Сотрудникам — поручения на их доске и задачи по команде в рабочем чате, в сводке — сообщения из ВКонтакте.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Сообщения из Telegram</span><span class="tl-text">Бот слушает рабочую группу, даже если в неё его добавил сотрудник, а не владелец, и сам возвращает группы, которые потерял <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/telegram/">Открыть →</a></span></li>
<li><span class="tl-part">Сводка нового</span><span class="tl-text">В сводку нового попадают сообщения, которые клиенты пишут в сообщества компании во ВКонтакте <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/news/">Открыть →</a></span></li>
<li><span class="tl-part">Поручения сотрудникам</span><span class="tl-text">Поручение сотруднику уходит на его рабочую доску после согласия владельца, сводка показывает, что сделано, а сотрудник может спросить свои задачи командой в рабочем чате <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/staff-tasks/">Открыть →</a></span></li>
<li><span class="tl-part">Телефон</span><span class="tl-text">Пульт с телефона открывается только на устройстве, которому выдан свой сертификат, а сервер по дороге не видит ни записей, ни пароля; логин на странице входа телефон запоминает сам <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/phone/">Открыть →</a></span></li>
</ul>
</div>


## 16 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>У инструкции о том, как агент перестаёт читать весь проект, появилась схема замеров.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Статьи для сайта</span><span class="tl-text">К статье рисуется схема того, о чём она: над текстом и в превью ссылки в соцсетях — в цветах и шрифтах сайта, с числами из самой статьи. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/articles/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">У инструкции о том, как агент перестаёт читать весь проект, появилась схема замеров — над текстом и в превью ссылки. <a class="tl-more" href="https://antonlozhkin.ru/notes/kak-agent-ne-chitaet-ves-proekt/">Открыть →</a></span></li>
</ul>
</div>


## 15 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Тексты сайта стали короче на пятую часть: в каждом одна мысль, повторы заменены ссылками. Proxy Tunnel на Windows сам пускает Codex и Gemini в терминале через свой сервер.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Статьи переписаны коротко: в каждой одна мысль в начале, повторы между ними заменены ссылками, а замеры расхода ИИ-агента собраны в одну инструкцию <a class="tl-more" href="https://antonlozhkin.ru/notes/kak-agent-ne-chitaet-ves-proekt/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/cases/proxy-tunnel/">Proxy Tunnel</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">На Windows Codex и Gemini в терминале идут через свой сервер сами, без ручных команд, а при оборванной связи не уходят напрямую; уведомление о новой версии теперь видят только те, для чьей системы она вышла <a class="tl-more" href="https://github.com/cookiespooky/proxy-tunnel">Открыть →</a></span></li>
</ul>
</div>


## 14 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Инструкция о том, как агент читает только нужное, и шаблон Life OS — базовое хранилище. Proxy Tunnel 1.2.1 и 1.3: одна копия программы на Mac, Codex и Gemini в терминале и, по желанию, VS Code — через свой сервер.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-text">Шаблон Life OS — базовое хранилище: папки, правила для агента и мастер первого запуска, без кода и серверов <a class="tl-more" href="https://antonlozhkin.ru/obsidian-guide/lifeos-templates/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Инструкция: как устроить файлы проекта, чтобы Claude Code и Codex читали на задачу только нужное, с готовым текстом для агента <a class="tl-more" href="https://antonlozhkin.ru/notes/kak-agent-ne-chitaet-ves-proekt/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/cases/proxy-tunnel/">Proxy Tunnel</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">На Mac Codex и Gemini в терминале идут через свой сервер сами, без ручных команд; по желанию — расширение Codex или весь VS Code, а точка у значка показывает состояние туннеля <a class="tl-more" href="https://github.com/cookiespooky/proxy-tunnel">Открыть →</a></span></li>
<li><span class="tl-kind">исправлено</span><span class="tl-text">На Mac всегда работает одна копия Proxy Tunnel: старая копия, оставшаяся на диске, больше не запускается рядом после перезагрузки <a class="tl-more" href="https://github.com/cookiespooky/proxy-tunnel">Открыть →</a></span></li>
</ul>
</div>


## 13 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Замеры памяти: что в устройстве хранилища экономит агенту шаги. В Life OS — выбор темы пульта, несколько разговоров вкладками, видео в Threads и шаблон сайта.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Главная страница</span><span class="tl-text">В пульте можно выбрать светлую, тёмную или системную тему; в записи есть отмена и возврат правки и удаление в корзину <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Сайт из своих записей</span><span class="tl-text">Готов шаблон сайта, который можно дать другому человеку: главная, страницы и материалы по разделам, сборка одной командой; система заводит и наполняет его по просьбе «сделай сайт». <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/site/">Открыть →</a></span></li>
<li><span class="tl-part">Вопрос по всему своему</span><span class="tl-text">Можно вести несколько разговоров сразу — каждый своей вкладкой рядом с остальными, со своей кнопкой «Стоп» <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/ask/">Открыть →</a></span></li>
<li><span class="tl-part">Публикация по расписанию</span><span class="tl-text">Пост в Threads может быть видео: система ждёт, пока Threads обработает ролик, и только потом публикует <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/posting/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Замеры: что в устройстве хранилища экономит агенту шаги, на двух хранилищах одной таблицей <a class="tl-more" href="https://antonlozhkin.ru/notes/zamery-pamyati/">Открыть →</a></span></li>
</ul>
</div>


## 11 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вернулись страницы проектов, пропавшие после переезда сайта на свой сервер. Гайд по Obsidian обновлён, бесплатный шаблон хранилища можно скачать, а шаблон «С памятью» — купить; на сайте появились тексты о Life OS, а сайт Life OS называет её экосистемой управления процессами.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Сайт Life OS называет её экосистемой управления процессами — тем, чем она стала для компаний.</span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Бесплатный шаблон хранилища Obsidian для работы с ИИ-агентом можно скачать — архивом или с GitHub. <a class="tl-more" href="https://antonlozhkin.ru/obsidian-guide/lifeos-templates/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">В гайде по Obsidian — где работать с ИИ-агентом: в VS Code или Cursor, в приложении Claude или Codex и в Life OS. <a class="tl-more" href="https://antonlozhkin.ru/obsidian-guide/obsidian-ai-agent/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Гайд по Obsidian обновлён: метод Life OS, статья о работе с ИИ-агентом, страница шаблонов хранилища и оформление гайда «Вайбкодинг с нуля». <a class="tl-more" href="https://antonlozhkin.ru/obsidian-guide/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">На сайте — четыре текста о Life OS: как показывал её в Threads, как строил позиционирование вместе с ИИ и как созвон становится задачами. <a class="tl-more" href="https://antonlozhkin.ru/notes/">Открыть →</a></span></li>
<li><span class="tl-kind">исправлено</span><span class="tl-text">Страницы проектов под antonlozhkin.ru — гайд по Obsidian, документация и шаблоны Notepub — снова открываются. <a class="tl-more" href="https://antonlozhkin.ru/obsidian-guide/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Шаблон Life OS «С памятью» — вектор, цели, план дня, журнал решений и интеграции поверх бесплатного — можно купить. <a class="tl-more" href="https://antonlozhkin.ru/obsidian-guide/lifeos-templates/">Открыть →</a></span></li>
</ul>
</div>


## 9 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Haze переехал на новый сервер после потери данных у старого хостинга и получил правки от мастера: отложенный разогрев, кальян без микса, оплату задним числом и отзывы гостей по QR-коду.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://haze-tech.ru/">Haze</a></div>
<ul class="tl-list">
<li><span class="tl-kind">исправлено</span><span class="tl-text">Haze снова работает на новом сервере после атаки на хостинг; данные до сбоя восстановить не удалось, мастерам объясняет страница с инструкцией <a class="tl-more" href="https://haze-tech.ru/posle-sboya/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Мастер записывает заказ сразу и запускает разогрев кнопкой позже, ставит кальян без микса, правит оплату у уже забранного кальяна и собирает отзывы гостей по QR-коду — мастер их не скрывает</span></li>
</ul>
</div>


## 8 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Пульт Life OS перестал зависеть от связи: открывается сразу со старыми данными, а записи ждут на телефоне и уходят сами. Систему впервые поставили целиком на машину клиента — без серверов автора.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Главная страница</span><span class="tl-text">В карточке сервера видно, есть ли связь с пультом и от какого часа данные; сервер можно подключить и без отдельного сервиса статистики <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Телефон</span><span class="tl-text">Пульт открывается сразу, даже без связи: видны последние данные, а новые записи и правки сохраняются на телефоне и уходят сами, когда связь вернётся <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/phone/">Открыть →</a></span></li>
</ul>
</div>


## 7 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>У задачи появилась дата начала, и диаграмма Ганта показывает, когда идёт работа. Автопостер ведёт второй аккаунт Threads из того же хранилища.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Публикация по расписанию</span><span class="tl-text">Автопостер ведёт второй аккаунт Threads из того же хранилища: в записи поста указан аккаунт, и пост выходит в него, а статистика и залетевшие посты у аккаунта свои <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/posting/">Открыть →</a></span></li>
<li><span class="tl-part">Задачи</span><span class="tl-text">У задачи может быть дата начала, а не только срок: по ней диаграмма Ганта на «Сегодня» показывает, когда работа идёт <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/tasks/">Открыть →</a></span></li>
</ul>
</div>


## 5 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Карточки на «Сегодня» встают плотно, без пустот, и сами показывают, что обновляется и где ошибка. С телефона вкладки переставляются долгим нажатием, видно, сохранена ли правка и сколько загрузилось файла.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Телефон</span><span class="tl-text">Вкладки пульта переставляются долгим нажатием, у правки записи видно, сохранена ли она на компьютере, а у прикреплённого файла — сколько уже загрузилось <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/phone/">Открыть →</a></span></li>
<li><span class="tl-part">Страница «Сегодня»</span><span class="tl-text">Карточки на странице встают плотно, как на доске Pinterest: короткая карточка больше не оставляет пустого места под собой. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/today/">Открыть →</a></span></li>
<li><span class="tl-part">Страница «Сегодня»</span><span class="tl-text">Кнопка «обновить» в карточках показывает, что сейчас происходит, и пишет ошибку прямо в карточке, а нажатие повторяет запрос <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/today/">Открыть →</a></span></li>
</ul>
</div>


## 4 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Пульт Life OS открывается с телефона целиком, с чатом и входом по паролю и коду. Страница «Сегодня» стала первой вкладкой общего пульта: цифры и тревоги пересчитываются сами, а блоки добавляются просьбой в чате.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Страница «Сегодня»</span><span class="tl-text">«Сегодня» собирается из блоков: по просьбе в чате их добавляют и переставляют, а цифры сервера обновляются одной кнопкой <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/today/">Открыть →</a></span></li>
<li><span class="tl-part">Сделки по стадиям</span><span class="tl-text">Доска сделок, деньги, документы и регламент открываются в общем пульте рядом с чатом; стадию и записи меняет чат по просьбе <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/deals/">Открыть →</a></span></li>
<li><span class="tl-part">Телефон</span><span class="tl-text">Запись, которую правят на телефоне в пульте, сохраняется сама, без кнопки; настройки пульта — по вкладкам <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/phone/">Открыть →</a></span></li>
<li><span class="tl-part">Телефон</span><span class="tl-text">С телефона открывается весь пульт с чатом по своему адресу — вход паролем и кодом из приложения, а записи остаются на компьютере <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/phone/">Открыть →</a></span></li>
<li><span class="tl-part">Страница «Сегодня»</span><span class="tl-text">Страница «Сегодня» дела компании — первая вкладка общего пульта: цифры, тревоги и задачи пересчитываются сами, когда записи изменились <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/today/">Открыть →</a></span></li>
<li><span class="tl-part">Дело одним описанием</span><span class="tl-text">задумано: Описание дела одним файлом пока снято: ни одна часть системы его не читала; вернётся вместе с формами записей <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/kinds/">Открыть →</a></span></li>
<li><span class="tl-part">Группы записей</span><span class="tl-text">задумано: Раскладка по совпадению слов убрана: группы не получались осмысленными, правили их руками один раз из сотен; дальше — раскладка по смыслу с объяснением, почему записи рядом <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/groups/">Открыть →</a></span></li>
</ul>
</div>


## 3 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>В Proxy Tunnel 1.2 через свой сервер по умолчанию идут ещё Gemini и Codex.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/cases/proxy-tunnel/">Proxy Tunnel</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Сайты Gemini и ChatGPT идут через свой сервер сразу после установки, без ручной настройки списка сайтов <a class="tl-more" href="https://github.com/cookiespooky/proxy-tunnel">Открыть →</a></span></li>
</ul>
</div>


## 2 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>На antonlozhkin.ru сервисы во время техработ на сервере больше не пропадают молча, а говорят, что временно недоступны.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Когда на сервере идут техработы, чат с ассистентом и разбор речи прямо говорят об этом и ведут в Telegram, а не пропадают молча.</span></li>
</ul>
</div>


## 1 ноября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышла первая версия Proxy Tunnel для Mac и Windows — с подсказкой «?», сообщением о новых версиях и инструкцией, по которой ИИ-помощник проводит через установку; на сайте у неё своя страница.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-text">Появилась страница Proxy Tunnel — что программа делает, как начать и где скачать <a class="tl-more" href="https://antonlozhkin.ru/cases/proxy-tunnel/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/cases/proxy-tunnel/">Proxy Tunnel</a></div>
<ul class="tl-list">
<li><span class="tl-text">Вышла первая версия для Mac и Windows: Claude и выбранные сайты идут через свой сервер, остальное — напрямую, сервер настраивается из программы одной кнопкой <a class="tl-more" href="https://github.com/cookiespooky/proxy-tunnel">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Программа сама сообщает, когда вышла новая версия, а кнопка «?» в её окне объясняет, с чего начать</span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Установку можно пройти вместе с ИИ-помощником: он ведёт по шагам по инструкции из репозитория и знает, что делать при каждой ошибке <a class="tl-more" href="https://github.com/cookiespooky/proxy-tunnel#readme">Открыть →</a></span></li>
</ul>
</div>


## 31 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Life OS пишет статьи для любого сайта по общим правилам, первый сайт — блог Life OS.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Статьи для сайта</span><span class="tl-text">статьи пишутся для любого сайта по общим правилам и настройке сайта, а не только для каталога по городам; первый сайт — блог Life OS <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/articles/">Открыть →</a></span></li>
</ul>
</div>


## 30 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>В Life OS появились доска сделок по стадиям с регламентом, маржа по видам сделок и фильтры документов на дашборде.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Документ по шаблону</span><span class="tl-text">Документы на дашборде: фильтры по виду, контрагенту, месяцу и «без сделки» <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/documents/">Открыть →</a></span></li>
<li><span class="tl-part">Сделки по стадиям</span><span class="tl-text">Доска сделок по стадиям: карточки с отметками — регламент, просроченные задачи, вопросы, забыта; перенос перетаскиванием с подтверждением закрытия и «Вернуть» <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/deals/">Открыть →</a></span></li>
<li><span class="tl-part">Деньги: план и факт</span><span class="tl-text">Маржа по видам сделок по закрытым: какой вид работ выгоднее продавать — таблица в «Деньгах» и график на главной <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/money/">Открыть →</a></span></li>
<li><span class="tl-part">Сделки по стадиям</span><span class="tl-text">Регламент сделки: правила «что должно быть со стадии и за сколько дней» — документ, оплата в процентах или поле сделки; невыполненное и просроченное видно на главной и на странице сделки <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/deals/">Открыть →</a></span></li>
</ul>
</div>


## 28 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>В Life OS заведена новая часть — дело одним описанием: виды записей и экран «Сегодня» задаются файлом, а не программированием; пока в разработке.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Дело одним описанием</span><span class="tl-text">Виды записей торговой компании и шесть списков экрана «Сегодня» описаны одним файлом и дают те же записи, что прежний код; ответ ИИ на вопрос о сделке по такой схеме в первой пробе стоил на четверть дешевле <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/kinds/">Открыть →</a></span></li>
<li><span class="tl-part">Дело одним описанием</span><span class="tl-text">заведено: в разработке <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/kinds/">Открыть →</a></span></li>
</ul>
</div>


## 23 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Notepub научился проверять готовый сайт по SEO-чек-листу и сам собирать llms.txt; на его сайте и на antonlozhkin.ru пропали ссылки, которые вели через перенаправление.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/notepub">Notepub</a></div>
<ul class="tl-list">
<li><span class="tl-text">Готовый сайт можно проверить по SEO-чек-листу одной командой, без интернета: битые ссылки, ссылки через перенаправление, страницы-сироты, OG-картинки, карта сайта; новый вид страниц добавляется одной командой, а llms.txt собирается сам</span></li>
</ul>
</div>


## 22 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Notepub перешёл на версию 0.1.9 и открыт по лицензии MIT: три шаблона — документация, сайт услуг и блог, сборка проверяет SEO, ссылки снова открываются в той же вкладке. На сайте появилась подробная страница про Life OS для компаний.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Задачи</span><span class="tl-text">Задачи из общего списка видны на дашборде: по разделам и к сроку, просроченные первыми. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/tasks/">Открыть →</a></span></li>
<li><span class="tl-part">Страница человека</span><span class="tl-text">На странице человека — его открытые задачи. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/people/">Открыть →</a></span></li>
<li><span class="tl-part">Главная страница</span><span class="tl-text">Один дашборд для любого дела: люди, задачи, сделки и деньги появляются на нём по тому, что уже есть в системе, — у частного человека и у компании одинаково. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Страница «Сегодня»</span><span class="tl-text">Страница «Сегодня» стала одним экраном: четыре плитки с главными числами, карточки того, что требует внимания, по срочности, задачи со сроком значком, воронка сделок по стадиям и план-факт по месяцам с подсказкой при наведении <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/today/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Для компаний — подробная страница про Life OS: что видно на дашборде, откуда берутся данные, где они хранятся и как проходит внедрение <a class="tl-more" href="https://antonlozhkin.ru/blog/life-os-dlya-kompanii/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/notepub">Notepub</a></div>
<ul class="tl-list">
<li><span class="tl-text">Notepub открыт по лицензии MIT: его можно брать, менять и использовать в своих проектах.</span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Документация Notepub обновлена под версию 0.1.9: новый раздел про SEO, рабочие ссылки между страницами <a class="tl-more" href="https://antonlozhkin.ru/np/ru/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Сборка сама проверяет SEO страниц и подсказывает, где нет описания или повторяется заголовок; у записей появились RSS, даты из истории и разметка для поисковиков</span></li>
<li><span class="tl-kind">исправлено</span><span class="tl-text">Ссылки на сайтах Notepub снова открываются в той же вкладке, а не каждая в новой <a class="tl-more" href="https://antonlozhkin.ru/np-template-docs/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Три готовых шаблона сайта, который ведётся в Obsidian: документация, сайт услуг и личный блог — у каждого живое демо и кнопка, чтобы взять его себе <a class="tl-more" href="https://antonlozhkin.ru/np/ru/docs/template-repos/">Открыть →</a></span></li>
</ul>
</div>


## 17 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>В Life OS заведена новая часть — статьи и страницы сайта по городам и направлениям, пока в разработке.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Статьи для сайта</span><span class="tl-text">заведено: в разработке <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/articles/">Открыть →</a></span></li>
</ul>
</div>


## 16 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>На главной Life OS теперь показано, как работают все пять процессов — сообщение, сделка, документ, идея и вопрос — каждый своей схемой на примере производства мебели.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">На главной Life OS у каждого процесса — сообщения, сделки, документа, идеи и вопроса — своя живая схема: видно, как пришедшее становится записью и строкой на дашборде. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/#how">Открыть →</a></span></li>
</ul>
</div>


## 15 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Чат с ассистентом снова открывается на главной с телефона, а ссылка на сайт Life OS в мессенджерах приходит с картинкой.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-kind">улучшено</span><span class="tl-text">Ссылка на сайт Life OS в мессенджерах и соцсетях приходит с картинкой, у вкладки появился значок.</span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-kind">исправлено</span><span class="tl-text">Чат с ассистентом снова открывается на главной с телефона.</span></li>
</ul>
</div>


## 14 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Разговор с Life OS с первого вопроса знает, что происходит в деле: сделки, деньги и задачи на сегодня.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Вопрос по всему своему</span><span class="tl-text">Новый разговор с первого вопроса знает, что сейчас происходит в деле — сделки, деньги, задачи на сегодня — и начинается дешевле <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/ask/">Открыть →</a></span></li>
</ul>
</div>


## 13 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Главная сайта Life OS стала презентацией: схема от входящего до результата, пять преимуществ и два способа получить систему.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Документ по шаблону</span><span class="tl-text">Документ теперь собирается и с экрана компании: на странице сделки — кнопка шаблона, система спрашивает только то, чего в сделке нет, и печатает PDF. Шаблон может повторять сложное оформление своего образца — шапку с логотипом, таблицу товаров. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/documents/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">На главной сайта видно, что приходит в систему, что она с этим делает и что получается на выходе — схемой в три экрана, с описанием каждой точки.</span></li>
<li><span class="tl-part">Экран для сотрудников</span><span class="tl-text">На экране компании появился раздел настроек: подключения почты, доски сделок, банка и соцсетей — что подключено, чего не хватает, поля для ключей и кнопка проверки связи. Ключи хранятся на своём компьютере; страница показывает только, задан ключ или нет. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/staff-app/">Открыть →</a></span></li>
<li><span class="tl-part">Экран для сотрудников</span><span class="tl-text">У экрана компании появилось меню слева с открытыми сделками, одна домашняя страница с вкладками, страницы контактов и сотрудников. На странице сделки сразу видно, чего не хватает для закрытия, а на домашней — короткая лента: что пришло и что с этим сделано. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/staff-app/">Открыть →</a></span></li>
</ul>
</div>


## 12 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>В Life OS пришли операции по счёту в банке, сканы документов стали читаться, а у сотрудников появился экран компании, который обновляется сам.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Сделки по стадиям</span><span class="tl-text">Новое обращение можно завести сделкой сразу, даже когда ещё не известно, через какое юрлицо она пойдёт и кто её ведёт: пульт сам показывает, чего в сделке не названо <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/deals/">Открыть →</a></span></li>
<li><span class="tl-part">Деньги: план и факт</span><span class="tl-text">Операции по счёту в банке приходят в систему сами, только на чтение: приход находит свой счёт клиенту, расход — выставленный счёт подрядчика, личные покупки по карте идут отдельно от дел. Пока один банк — Сбер <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/money/">Открыть →</a></span></li>
<li><span class="tl-part">Сводка нового</span><span class="tl-text">Сканы документов в PDF теперь читаются: текст распознаётся на компьютере владельца, без сторонних сервисов; распознанное помечено, чтобы цифры сверяли с оригиналом <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/news/">Открыть →</a></span></li>
<li><span class="tl-part">Экран для сотрудников</span><span class="tl-text">Экран компании открывается в браузере на своём компьютере и обновляется сам: изменилась запись — открытая страница показывает новое без перезагрузки. Входящие разбирает система, понятное записывает сразу, а о непонятном спрашивает — ответить можно кнопкой прямо на странице. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/staff-app/">Открыть →</a></span></li>
</ul>
</div>


## 11 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Сайт перестал предлагать разработку на заказ и показывает своё: главная стала картой проектов, в лаборатории появилась идея Life OS, а у тьютора — первые результаты.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Календари</span><span class="tl-text">заведено: в разработке <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/calendar/">Открыть →</a></span></li>
<li><span class="tl-part">Публикация по расписанию</span><span class="tl-text">заведено: в разработке <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/posting/">Открыть →</a></span></li>
<li><span class="tl-part">Статистика соцсетей</span><span class="tl-text">заведено: в разработке <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/social-stats/">Открыть →</a></span></li>
<li><span class="tl-part">Почта</span><span class="tl-text">можно подключить второй ящик, например Gmail: письма каждого читаются отдельно <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/mail/">Открыть →</a></span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-text">В лаборатории появилась идея, на которой стоит Life OS: порядок в делах — это связи, а не папки <a class="tl-more" href="https://antonlozhkin.ru/lab/life-os/">Открыть →</a></span></li>
<li><span class="tl-kind">улучшено</span><span class="tl-text">Главная стала картой: в центре автор, вокруг четыре направления и то, что в них сделано; нажатие на узел ведёт к проекту, а работы для заказчиков собраны на отдельной странице</span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://t.me/linguotutorobot">Языковой тьютор</a></div>
<ul class="tl-list">
<li><span class="tl-text">На странице тьютора видно, как он устроен и что дал за двенадцать дней французского: рассказ вырос с одной фразы до шести <a class="tl-more" href="https://antonlozhkin.ru/cases/gpt-tutor/">Открыть →</a></span></li>
</ul>
</div>


## 8 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>У Life OS появился сайт, сделки стали собираться сами из отдельных записей, а спрос по фразе узнаётся одной командой. На antonlozhkin.ru появилась эта лента.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Главная страница</span><span class="tl-text">Главная страница открывается и в редакторе VS Code. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
<li><span class="tl-part">Сайт из своих записей</span><span class="tl-text">Готово оформление, на котором будет собран шаблон сайта. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/site/">Открыть →</a></span></li>
<li><span class="tl-part">Сделки по стадиям</span><span class="tl-text">Сделка собирается из отдельных записей: у каждого платежа, счёта и поставки своя запись со ссылкой на источник. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/deals/">Открыть →</a></span></li>
<li><span class="tl-part">Что ищут по вашей услуге</span><span class="tl-text">Спрос по фразе, по городам и по месяцам запрашивается одной командой. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/demand/">Открыть →</a></span></li>
<li><span class="tl-text">У Life OS появился сайт: что это, для кого и что внутри.</span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-text">Появилась лента изменений: по одной строке на каждое заметное изменение в открытых проектах. <a class="tl-more" href="https://antonlozhkin.ru/timeline/">Открыть →</a></span></li>
</ul>
</div>


## 5 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>В Life OS появились сделки по стадиям и первый экран для сотрудников; сводка стала раскладывать входящее по местам.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Экран для сотрудников</span><span class="tl-text">Первый вариант экрана: сделки компании открываются в браузере. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/staff-app/">Открыть →</a></span></li>
<li><span class="tl-part">Сделки по стадиям</span><span class="tl-text">Появились сделки по стадиям. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/deals/">Открыть →</a></span></li>
<li><span class="tl-part">Сводка нового</span><span class="tl-text">Сводка раскладывает входящее по местам, сравнивая с тем, что уже записано. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/news/">Открыть →</a></span></li>
</ul>
</div>


## 4 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Сообщения из Telegram приходят через отдельного бота, вместе с вложениями; личную переписку система больше не читает.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Сообщения из Telegram</span><span class="tl-text">Вложения из новых сообщений сохраняются сами. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/telegram/">Открыть →</a></span></li>
<li><span class="tl-part">Сообщения из Telegram</span><span class="tl-text">Сообщения приходят через отдельного бота: личную переписку система больше не читает. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/telegram/">Открыть →</a></span></li>
</ul>
</div>


## 2 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Телефоны, адреса и реквизиты отделены от всего, что читает система.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Страница человека</span><span class="tl-text">Телефоны, адреса и реквизиты вынесены в отдельную папку и в разговор с системой больше не попадают. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/people/">Открыть →</a></span></li>
</ul>
</div>


## 1 октября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>У каждой идеи появилась своя страница с доводами, а главная страница стала задаваться настройками.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Идея с доводами за и против</span><span class="tl-text">У каждой идеи появилась своя страница с доводами за и против. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/ideas/">Открыть →</a></span></li>
<li><span class="tl-part">Главная страница</span><span class="tl-text">Что показывать на главной странице, задаётся настройками, а не программой. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/home/">Открыть →</a></span></li>
</ul>
</div>


## 28 сентября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>На сайте открылась лаборатория: семь идей и комнаты, где их можно проверить руками.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-text">Открылась лаборатория: семь идей и интерактивные комнаты, где каждую можно проверить руками. <a class="tl-more" href="https://antonlozhkin.ru/lab/">Открыть →</a></span></li>
</ul>
</div>


## 15 сентября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Система начала сверять новое с направлением внимания, вести идеи как предположения со сроком и показывать, где сделанное расходится с записанным.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://lifeos.antonlozhkin.ru/">Life OS</a></div>
<ul class="tl-list">
<li><span class="tl-part">Направление внимания и гипотезы</span><span class="tl-text">Первая идея превращена в предположение со сроком и условием, при котором оно считается неверным. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/vector/">Открыть →</a></span></li>
<li><span class="tl-part">Направление внимания и гипотезы</span><span class="tl-text">Появилось направление внимания: система хранит его и сверяет с ним новое. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/vector/">Открыть →</a></span></li>
<li><span class="tl-part">Направление внимания и гипотезы</span><span class="tl-text">Система показывает, где сделанное расходится с записанным и заявленным. <a class="tl-more" href="https://lifeos.antonlozhkin.ru/chto-vnutri/vector/">Открыть →</a></span></li>
</ul>
</div>


## 10 сентября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>На сайте заработал ассистент, которому можно задать вопрос о работах и услугах; Notepub научился делить длинные списки на страницы.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-text">На сайте появился ассистент: о работах и услугах можно спросить прямо на странице.</span></li>
</ul>
</div>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/notepub">Notepub</a></div>
<ul class="tl-list">
<li><span class="tl-text">Длинные списки делятся на страницы, а одна и та же папка всегда даёт один и тот же сайт.</span></li>
</ul>
</div>


## 4 сентября 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Сайт переехал на antonlozhkin.ru: работы с живыми демо, страницы услуг и блог.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://antonlozhkin.ru/">antonlozhkin.ru</a></div>
<ul class="tl-list">
<li><span class="tl-text">Сайт переехал на antonlozhkin.ru: работы с живыми демо, страницы услуг и блог о сайтах и ботах.</span></li>
</ul>
</div>


## 6 февраля 2026

<p class="tl-short"><span class="tl-short__label">Коротко</span>Вышла первая версия Notepub — движка, который собирает сайт из папки с текстами.</p>

<div class="tl-card">
<div class="tl-card__head"><a href="https://github.com/cookiespooky/notepub">Notepub</a></div>
<ul class="tl-list">
<li><span class="tl-text">Вышла первая версия Notepub: сайт из папки с текстами собирается одной командой.</span></li>
</ul>
</div>


## Проекты

- [Life OS](https://lifeos.antonlozhkin.ru/) — Рабочая система для своих дел: всё, что приходит, собирается в одном месте, и об этом можно спросить.
- [antonlozhkin.ru](https://antonlozhkin.ru/) — Сайт Антона Ложкина: услуги, лаборатория идей, инструменты и блог.
- [«Выбор»](https://choice.antonlozhkin.ru/) — Симуляция года: двенадцать шагов, на каждом три варианта, и в конце видно всё, что не случилось.
- [Haze](https://haze-tech.ru/) — Приложение для кальянного мастера: столы, таймеры, угли и деньги смены на одном экране.
- [Языковой тьютор](https://t.me/linguotutorobot) — Тьютор для занятий языком в Telegram и ВКонтакте.
- [Notepub](https://github.com/cookiespooky/notepub) — Движок, который собирает сайт из папки с текстами.
- [Proxy Tunnel](https://antonlozhkin.ru/cases/proxy-tunnel/) — Программа для Mac и Windows: Claude и выбранные сайты идут через свой сервер, остальное — напрямую.
- [Автопостер](https://github.com/cookiespooky/autoposter) — Очередь постов для Threads и Telegram-канала: публикует только утверждённое, собирает статистику и готовит нейронке сводку для следующих черновиков.
- [tg-tool](https://github.com/cookiespooky/tg-tool) — Два узких входа в Telegram для ИИ-помощника: бот-приёмник с шифрованием на сервере и чтение личного аккаунта без права отправки.
- [docgen](https://github.com/cookiespooky/docgen) — Документы из шаблонов Markdown: счёт, договор, акт, КП — из готовых полей или из записей, которые ведёт ИИ-помощник.
- [Dictator](https://github.com/cookiespooky/dictator) — Диктовка по зажатой клавише на Маке и Windows: русская речь распознаётся прямо на компьютере, без облака.
- [One Bit Music](https://antonlozhkin.ru/lab/1bitmusic/) — Музыкальный инструмент на одном бите.
- [Гусь](https://github.com/cookiespooky/goose) — Белый гусь для Mac, Windows и Android: гуляет по экрану, гогочет и отвечает голосом.
- [Медиамейкер](https://github.com/cookiespooky/mediamaker) — Анимированные ролики с голосом и картинки по шаблонам: по описанию словами или по примеру.
- [Threesome with models](https://github.com/cookiespooky/threesome-ai) — Общий чат с несколькими ИИ-помощниками на своём компьютере.
- [Эксперимент с отрицательным результатом](https://github.com/cookiespooky/consciousness-revelation) — Заранее зарегистрированный эксперимент: гипотеза не подтвердилась, и это записано как есть.
