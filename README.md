# goit-markup-hw-04

Домашнє завдання 4 курсу «HTML and CSS Fundamentals»: блокова модель і Flexbox:
геометрія, відступи і розташування блоків сторінки Web Studio за макетом Figma
«Web Studio (Version 5.1)», сторінка Homework #2-3.

- Жива сторінка: https://adomashova.github.io/goit-markup-hw-04/

## Що зроблено

- SVG-спрайт `images/icons.svg`: іконки features і соцмереж, підключені через
  `<svg><use>` з явними `width` і `height`
- Hero: фонове зображення з затемненням через багатошаровий фон з градієнтом, не
  ширше 1440px
- Активне посилання навігації підкреслене псевдоелементом `::after`
- Картки команди з постійною тінню, іконки соцмереж з ховером
- Картки портфоліо: тінь і синій оверлей, що виїжджає знизу при ховері
- Футер: два блоки (лого + текст, соцмережі), відступ між ними через
  `margin-right`
- Переходи 250ms `cubic-bezier(0.4, 0, 0.2, 1)` з явно вказаними властивостями

## Структура

```
goit-markup-hw-04/
├── css/
│   ├── common.css
│   ├── features.css
│   ├── footer.css
│   ├── header.css
│   ├── hero.css
│   ├── main.css
│   ├── portfolio.css
│   └── team.css
├── images/
│   ├── hero-bg.jpg
│   ├── icons.svg
│   ├── portfolio-1.jpg … portfolio-6.jpg
│   └── team-1.jpg … team-4.jpg
├── .gitignore
├── .prettierrc
├── index.html
└── README.md
```
