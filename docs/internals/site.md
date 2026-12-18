# Сайт

> Як улаштований сайт: де що лежить, що в нього спільне і як він потрапляє на сервер.

## Теки й адреси

Урок — це тека `<тема>/<назва>/index.html`; адреса уроку дорівнює шляху до теки. Назви тек —
українська латиницею. Тема — тека першого рівня й розділ у меню:

| Тема в меню | Тека | Уроки |
|---|---|---|
| Ступені, корені й логарифми | `stupeni-i-loharyfmy/` | Що таке ступінь (`shcho-take-stupin`), Властивості ступеня (`vlastyvosti-stupenia`), Нульовий і відʼємний показник (`nulovyi-i-vidiemnyi-pokaznyk`), Стандартний вигляд числа (`standartnyi-vyhliad-chysla`), Корінь n-го ступеня (`korin-n-stupenia`), Дробовий показник (`drobovyi-pokaznyk`), шпаргалка (`shpargalka`), Логарифми з нуля (`loharyfmy-z-nulia`) |
| Корисні сайти | — | зовнішні картки без своєї теми (Quick maths); на мапі не лінія |
| Дроби | `droby/` | Звичайні й десяткові дроби (`zvychaini-i-desiatkovi`), Основна властивість дробу (`osnovna-vlastyvist-drobu`), Множення, ділення й ступінь дробу (`mnozhennia-i-dilennia-drobiv`), Спільний знаменник (`spilnyi-znamennyk`) |
| Рівняння | `rivniannia/` | Тотожні перетворення (`totozhni-peretvorennia`), Терези: роби з обома частинами однакове (`terezy-obydvi-chastyny`), Лінійне рівняння з однією змінною (`liniine-rivniannia`), Системи лінійних рівнянь (`systemy-rivnian`), Свої позначення й підстановка (`nova-zminna`), Що саме не має змінитися (`peretvorennia-rivnian`) |
| Функції й графіки | `funktsii/` | Як працює графік функції (`yak-pratsiuie-hrafik`), Графічне розвʼязання рівнянь (`hrafichne-rozviazannia`), Функція з умовами (`funktsiia-z-umovamy`), Графіки функцій, шпаргалка (`hrafiky`) |
| Геометрія | `heometriia/` | Кути (`kuty`), Ознаки рівності трикутників (`oznaky-rivnosti`), Шпаргалка з трапеції (`trapetsiia`); зовнішня картка Розвʼязування трикутників |

Головне меню — `index.html` у корені ([menu.md](menu.md)).

Адресу, якої немає, сервер має переадресовувати на головну (`handle_errors` у Caddy, див. «Caddy» нижче).

## Спільне в `assets/`

- `site.css` — палітра світлої й темної теми, шрифти, фон-зошит, панель зверху, позначки
  ([colours.md](colours.md)). Кожна сторінка підключає його й бере кольори тільки з його токенів.
- `theme.js` — тема під ключем `theme` у `localStorage`; ставить `data-theme` до першого малювання і
  кидає подію `themechange`, на яку перемальовується SVG, зібраний у JS.
- `lesson.css` — компоненти уроку ([lesson-page.md](lesson-page.md)), підключається після
  `site.css`.
- `lesson.js` — спільна поведінка уроку: покроковий розклад, кнопки-варіанти, степери, картки-пари
  з перемикачем, форматування чисел ([lesson-page.md](lesson-page.md)). Сторінка підключає його
  перед власним скриптом і користується глобальним `L`.

Панель зверху має ширину колонки сторінки: `--page-width` (типово 640 px); сторінка з іншою
колонкою задає її в `:root` свого `<style>`, і кнопки стоять над краями тексту.

На початку `<body>` кожна сторінка ставить `<nav class="site-bar">` з посиланням `.site-home`
(«← Усі теми», крім самого меню) і кнопкою `#site-theme`.

## Локальний перегляд

`python -m http.server 8765` у корені, далі `http://localhost:8765/`. Через `file://` не працює:
шляхи до `assets/` абсолютні.

## Деплой

Сервер — віоніті, Caddy віддає `/srv/math` як https://math.45-145-224-180.sslip.io/.
`./deploy.sh` пакує закомічений `HEAD` (`index.html`, `favicon.svg` і всі теки, крім `docs/`) і замінює ним усе
в `/srv/math`, тож перейменовані й видалені сторінки не лишаються. Незакомічене туди не йде.
Потрібен SSH-ключ (`$VIONITY_KEY`, за замовчуванням `W:/data/keys/vionity-fern`) і право запису в
`/srv/math`.

Код — https://github.com/FernDragonborn/math-pages (публічний).

### Caddy

Конфіг — `/etc/caddy/Caddyfile`, належить root, змінюється через `sudo`; на сервері Caddy 2.6, тож
`handle_errors` пишеться з матчером `expression`, а не скороченим `handle_errors 404` (з 2.8). Блок сайту:

```
math.45-145-224-180.sslip.io {
	encode zstd gzip
	root * /srv/math
	file_server
	handle_errors {
		@missing expression {err.status_code} == 404
		redir @missing / 302
	}
}
```

`stupeni.45-145-224-180.sslip.io` — коротка адреса, яка переадресовує на статтю
«Нульовий і відʼємний показник».
