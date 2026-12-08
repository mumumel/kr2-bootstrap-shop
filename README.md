# Контрольная работа №2

Тема: «CSS-фреймворки: разработка интерфейса на Bootstrap или альтернативном CSS-фреймворке».

## Описание

Проект представляет собой учебную версию сайта интернет-магазина или каталога товаров, разработанную с использованием Bootstrap.

## Практическая работа 9

Выполнена главная страница на Bootstrap-сетке.

Реализовано:

- подключение Bootstrap через CDN;
- подключение `css/custom.css`;
- шапка страницы;
- Bootstrap-навигация;
- hero-блок на сетке;
- блок преимуществ;
- сетка популярных товаров;
- подвал страницы.

## Используемые технологии

- HTML;
- Bootstrap;
- CSS;
- Git;
- GitHub.

## Структура проекта

```text
kr2-bootstrap-shop/
├── index.html
├── css/
│   └── custom.css
├── README.md
└── .gitignore
```

## Практическая работа 10

Тема: «Страница на Bootstrap: компоненты».

Выполнено:

- добавлена единая Bootstrap-навигация;
- создана страница каталога `catalog.html`;
- создана страница товара `product.html`;
- создана страница заявки `order.html`;
- использованы компоненты `navbar`, `card`, `btn`, `badge`, `alert`, `modal`, `form-control`, `input-group`, `form-check`, `accordion`;
- добавлен файл `css/custom.css` для минимальных доработок;
- проект подготовлен к сдаче контрольной работы №2.
Обновите структуру проекта:
## Структура проекта

- `index.html` — главная страница;
- `catalog.html` — каталог товаров;
- `product.html` — страница товара;
- `order.html` — форма заявки;
- `css/custom.css` — дополнительные стили проекта;
- `images/` — изображения проекта;
- `README.md` — описание проекта.

## Практическая работа 11

## Подключение Bootstrap

Bootstrap подключён **локально**, без CDN. Файлы фреймворка размещены в папке `vendor/bootstrap/`:

- `vendor/bootstrap/css/bootstrap.min.css` — CSS Bootstrap 5.3.8
- `vendor/bootstrap/js/bootstrap.bundle.min.js` — JS Bundle (Popper + Bootstrap JS)

Подключение в HTML:

```html
<link rel="stylesheet" href="vendor/bootstrap/css/bootstrap.min.css">
<link rel="stylesheet" href="css/custom.css">
...
<script src="vendor/bootstrap/js/bootstrap.bundle.min.js"></script>
```

## Результат работы над custom.css

Файл `css/custom.css` подключается после `vendor/bootstrap/css/bootstrap.min.css`
и аккуратно дополняет Bootstrap, не ломая его компоненты.
Стили сгруппированы по назначению.

### Переменные проекта

- `--shop-primary` — основной акцентный цвет;
- `--shop-primary-dark` — тёмный вариант акцента (цена, активный accordion);
- `--shop-radius` — единое скругление карточек и модальных окон;
- `--shop-shadow-sm`, `--shop-shadow-md` — тени карточек и модального окна;
- `--shop-transition` — единый тайминг переходов.

### Базовые стили

- `body` — мягкий фон `#f8f9fb` и плавная прокрутка к якорям;
- `main` — минимальная высота `60vh`, чтобы футер не «прилипал»
  на коротких страницах.

### Навигация

- `.navbar` — лёгкая тень под навбаром;
- `.navbar-brand` — усиленный вес и межбуквенный интервал;
- `.navbar .nav-link.active` — подчёркивание активного пункта через `::after`.

### Карточки товаров

- `.card` — скругление, рамка, плавный переход `transform`/`box-shadow`;
- `.card-title` — компактный `line-height`, чтобы длинные названия
  не ломали выравнивание badge;
- `.card .badge` — запрет переноса текста в метке;
- `.card .fw-bold.fs-5` — акцентный цвет цены и `tabular-nums`
  для ровных цифр.

### Кнопки

- `.btn` — скругление, вес шрифта, переходы;
- `.btn:active` — лёгкое «вдавливание» при нажатии;
- `.btn:focus-visible` — заметный `outline` для клавиатурной навигации.

### Placeholder-изображение

- `.placeholder-image` — диагональная штриховка вместо серого блока
  на `product.html`.

### Формы

- `.form-control`, `.form-select` — скругление полей;
- `.form-control:focus`, `.form-select:focus` — акцентная рамка
  и полупрозрачный focus-ring;
- `.form-label` — усиленный вес и чуть меньший размер;
- `.form-check-label` — размер текста у чекбокса согласия.

### Модальное окно

- `.modal-content` — скругление, тень, отсутствие рамки;
- `.modal-header`, `.modal-footer` — тонкие разделители.

### Alert и Accordion

- `.alert` — скругление и акцентная левая граница;
- `.accordion-button:not(.collapsed)` — фон и цвет активной панели;
- `.accordion-button:focus` — focus-ring для клавиатуры.

### Таблица характеристик

- `.table th[scope="row"]` — фиксированная ширина 40% и фон заголовков строк.

### Breadcrumb

- `.breadcrumb` — уменьшенный размер шрифта;
- `.breadcrumb a` — убрано подчёркивание, возвращается при наведении.

### Footer

- `footer a` — плавное изменение прозрачности;
- `footer a:hover` — подчёркивание и лёгкое приглушение.