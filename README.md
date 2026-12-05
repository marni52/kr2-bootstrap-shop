# Bootstrap Shop

Учебный интернет-магазин цифровой техники.

Выполнил: Кораблев Александр, группа ЭФБО-15-25.

## Ссылка на опубликованный проект

GitHub Pages: https://marni52.github.io/kr2-bootstrap-shop/

## Контрольная работа №2

Тема: «CSS-фреймворки: разработка интерфейса на Bootstrap или альтернативном CSS-фреймворке».

Это отдельная от КР №1 версия сайта магазина, сделанная на Bootstrap.

## Используемый фреймворк

Bootstrap 5.3.8.

## Подключение Bootstrap

В проекте Bootstrap подключён локально. Файлы фреймворка размещены в папке `vendor/bootstrap/`.

Используются:
- `vendor/bootstrap/css/bootstrap.min.css`;
- `vendor/bootstrap/js/bootstrap.bundle.min.js`.

Файл `css/custom.css` подключается после Bootstrap.

## Страницы

- `index.html` — главная: hero-блок, преимущества, популярные товары;
- `catalog.html` — каталог товаров на карточках, модальное окно быстрой заявки;
- `product.html` — страница товара: описание, цена, вкладки, частые вопросы;
- `order.html` — форма заявки;
- `contacts.html` — контакты.

## Реализованные компоненты

- `navbar` (с выпадающим меню `dropdown`);
- `card`;
- `btn`;
- `badge`;
- `alert`;
- `modal`;
- `form-control`, `form-select`, `input-group`, `form-check`;
- `breadcrumb`;
- `accordion`;
- `tabs`;
- `pagination`.

## Практическая работа 9

Главная страница на Bootstrap-сетке: `container`, `row`, `col-12`, `col-md-*`, `col-lg-*`, отступы `g-*`.

## Практическая работа 10

Страницы каталога, товара и заявки на компонентах Bootstrap, единая навигация.

## Самостоятельные доработки

- Bootstrap подключён локально без CDN;
- добавлена страница `contacts.html`;
- в каталоге шесть товаров и пагинация;
- на странице товара добавлены вкладки (`tabs`);
- у полей модального окна добавлены атрибуты `name`.

## Структура проекта

```text
kr2-bootstrap-shop/
├── index.html
├── catalog.html
├── product.html
├── order.html
├── contacts.html
├── css/
│   └── custom.css
├── images/
├── vendor/
│   └── bootstrap/
│       ├── css/
│       │   └── bootstrap.min.css
│       └── js/
│           └── bootstrap.bundle.min.js
├── README.md
└── .gitignore
```

## Как посмотреть проект

Скачать репозиторий и открыть файл `index.html` в браузере.
