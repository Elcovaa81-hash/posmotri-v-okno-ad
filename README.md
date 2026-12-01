# Посмотри в окно

Репозиторий проекта: [https://github.com/Elcovaa81-hash/posmotri-v-okno-ad](https://github.com/Elcovaa81-hash/posmotri-v-okno-ad)

Учебный проект Яндекс Практикума: вёрстка (CSS) для готового приложения «Посмотри в окно». Приложение загружает видео из внешнего источника, показывает список карточек и позволяет искать ролики по городу и времени суток.

## Что сделано

- Лейаут страницы на flexbox, без абсолютного позиционирования (кроме `.visually-hidden`).
- Форма поиска: кастомные текстовое поле и чекбоксы (состояние через `:checked` и псевдоэлемент `::after`), подчёркивание по наведению на весь лейбл.
- Кнопки «Найти» и «Показать ещё» с состояниями `:hover`, `:active`, `:focus-visible`.
- Карточки видео: текущая, активная, при наведении и в фокусе; обрезка длинных заголовков (`text-overflow`) и описаний (`line-clamp`).
- Позиционирование прелоадеров поверх видео и списка карточек.
- Шрифты Oswald и Fira Sans Condensed (woff2, woff).

## Структура

```
index.html          разметка и шаблоны <template>
scripts/script.js   логика приложения (готовый файл)
styles/style.css    основные стили (моя работа)
styles/preloader.css, styles/error.css   готовые стили компонентов
fonts/              шрифты и fonts.css
```

## Запуск

```bash
git clone https://github.com/Elcovaa81-hash/posmotri-v-okno-ad.git
cd posmotri-v-okno-ad
```

Откройте `index.html` в браузере (Chrome, Firefox или Яндекс Браузер). Нужен доступ в интернет — видео подгружаются с внешнего сервера.

## Технологии

HTML5, CSS3 (flexbox, `:has()`, `line-clamp`, `object-fit`), JavaScript (готовый скрипт).
