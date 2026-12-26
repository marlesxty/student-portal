# Кампус · Планировщик

**Марченко Александр Алексеевич** · ИСТ-252т · Команда № 4

В личном кабинете можно посмотреть оценки и средний балл за семестр. Планировщик позволяет добавлять задачи, искать их по названию и менять статус. Поиск работает без учёта регистра.

[Ответы к ЛР 1–9](answers.md) · [Защита](defense.md) · [Схема компонентов](components.svg) · [Проверки](checks.txt) · [Скриншоты](evidence/)

![Поиск по названию задачи](evidence/personal.png)

## Лабораторные работы

| ЛР | Материалы | Результат |
| --- | --- | --- |
| 1 | [Окружение и первая страница](lab1-environment/) | [Страница](evidence/01-environment.png) |
| 2 | [HTML и CSS](lab2-html-css/) | [Профиль на телефоне](evidence/02-profile-375.png) |
| 3 | [Функции JavaScript](lab3-javascript/) | [Вывод консоли](lab3-javascript/console.txt) |
| 4 | [DOM и события](lab4-dom-events/) | [Проверка формы](evidence/04-error.png) |
| 5 | [React и Vite](react-app/) | [Вход](evidence/05-login.png) |
| 6 | [Локальное состояние](react-app/src/pages/Practice.jsx) | [Трекер](evidence/06-local.png) |
| 7 | [Хранилище Zustand](react-app/src/store/portal.js) | [Задачи](evidence/07-tasks.png) |
| 8 | [Маршрутизация](react-app/src/App.jsx) | [Страница 404](evidence/08-404.png) |
| 9 | [Сервер и API](mock-server/) | [Ответы API](api.json) |

## Как запустить

Для ЛР 1 откройте `index.html`, для ЛР 2–4 откройте `login.html` в папке работы. Для ЛР 5–9 понадобятся Node.js 24 и npm.

```bash
git clone https://github.com/marlesxty/student-portal.git
cd student-portal
npm ci --prefix mock-server
npm start --prefix mock-server
```

Оставьте сервер запущенным. Во втором терминале из папки `student-portal` выполните

```bash
npm ci --prefix react-app
npm run dev --prefix react-app
```

Откройте [портал](http://localhost:5173) и войдите с логином `demo` и паролем `demo123`. В разделе «Задачи» введите «ПОИСК», затем переключите фильтр с «В работе» на «Готово».

## Маршруты

| Путь | Назначение |
|---|---|
| /login | Вход |
| / | Личный кабинет |
| /practice | ЛР 6 · локальное состояние useState |
| /grades | Выбор семестра |
| /tasks | Создание, прогресс и фильтрация |
| /tasks/:id | Смена статуса и удаление |
| * | Ошибка 404 со ссылкой на главную |

Без сессии закрытые страницы перенаправляют на /login. Сервер учебный, отдельной проверки прав на задачи в нём нет.

## Лабораторные

- ЛР 5. [Схема](components.svg), Vite и декомпозиция.
- ЛР 6. После входа откройте [отдельный трекер](http://localhost:5173/practice) с локальным состоянием, TaskList, TaskCard и фильтром. [Код](react-app/src/pages/Practice.jsx). [Счётчик](react-app/src/components/DoneCounter.jsx) получает tasks, disabled и onDone. Кнопка завершает первую открытую задачу.
- ЛР 7. [Zustand](react-app/src/store/portal.js) хранит сессию и задачи. Методы add, remove и setStatus работают с идентификатором задачи или данными формы.
- ЛР 8. [App.jsx](react-app/src/App.jsx) содержит Theme, Router-маршруты и последний маршрут для неизвестного адреса. Откройте /unknown.
- ЛР 9. [Клиент API](react-app/src/services/api.js) отправляет запросы на http://localhost:3001. POST /login проверяет вход, GET и POST /tasks читают список и добавляют задачу. GET, PATCH и DELETE /tasks/:id получают, обновляют и удаляют задачу. [Запись ответов](api.json).

В src/pages находятся экраны, в components — переиспользуемые блоки, в services — транспорт, в store — общее состояние. Имена компонентов начинаются с заглавной буквы, имена действий — со строчной, имена хуков — с use.

## Повторная проверка

Остановите оба сервера. В корне проекта выполните `npm ci`, затем `npm run verify`. Playwright сделает снимки в evidence на временной копии базы. Для снимков самой консоли DevTools откройте lab1-environment/index.html и lab3-javascript/login.html с включённой вкладкой Console. Оставьте видимыми страницу и инструменты разработчика.

## Командные материалы

В основе ЛР 1–4 лежит [командный проект](https://github.com/sawride/student-portal). [Макет в Figma](https://www.figma.com/proto/i9cWXA71coZw1BaItV9fCe/Campus?node-id=1-2&scaling=contain) · [Запуск Vite в командной версии](05-vite-team.png)
