# Okten · Full Stack

Стартові файли для самостійних робіт. Наявність папки не означає, що завдання виконано.

**Швидкий старт** · [JavaScript HW1](JavaScript/homeworks/HW1/index.js) · [HTML 1.4](HTML%7CCSS/homeworks/HW%201.4/index.html) · [React HW1](React/homeworks/HW1/src/App.tsx)

## Розділи

| № | Розділ | ДЗ у LMS | Контрольні |
| --- | --- | ---: | ---: |
| 3 | [HTML та CSS](HTML%7CCSS/README.md) | 9 | 1 |
| 6 | [JavaScript](JavaScript/README.md) | 11 | 1 |
| 7 | [TypeScript](TypeScript/README.md) | 1 | 0 |
| 8 | [React](React/README.md) | 8 | 1 |
| 9 | [Next.js](NextJS/README.md) | 3 | 1 |
| 10 | [MySQL](MySQL/README.md) | 0 | 0 |
| 11 | [MongoDB](MongoDB/README.md) | 0 | 0 |
| 13 | [Node.js · OLD](NodeJS-Old/README.md) | 11 | 1 |
| 15 | [Node.js + NestJS · New](NodeJS-New/README.md) | 0 | 0 |

У таблиці вказано кількість робіт з окремими сторінками здачі в LMS. Ще 15 домашніх завдань з матеріалів курсу зібрано в [MySQL](MySQL/practice/), [MongoDB](MongoDB/practice/) та [Node.js New](NodeJS-New/practice/).

## Як працювати

- У кожному розділі є покажчик із посиланнями на уроки та стартові файли. Умови в LMS відкриваються після входу.
- У `homeworks` зберігайте лише файли для ментора. Для перевірки надавайте посилання на конкретну роботу. Чернетки та додаткові вправи зберігайте окремо.
- У `exams` лежать заготовки. Контрольну HTML/CSS підготуйте окремим проєктом, дві частини JavaScript — у двох окремих репозиторіях. Перевірте вимоги до решти контрольних у кабінеті.
- Не додавайте особисті дані, паролі, ключі API чи файли з кабінету в публічний репозиторій.

## Запуск

Для HTML та звичайного JavaScript відкрийте `index.html`. Для вправ із запитами або localStorage краще запустити локальний сервер. Для TypeScript, React та Next.js потрібен Node.js 22.12+ або новіший і залежності з кореневого `package.json`. Після клонування виконайте `npm install` один раз у корені.

Кожна команда нижче — незалежний приклад. Для іншої роботи змініть шлях.

```sh
npm run dev -- JavaScript/homeworks/HW10
npm run dev -- TypeScript/homeworks/HW3
npm run dev -- React/homeworks/HW1
npm run next -- NextJS/homeworks/HW1
node NodeJS-Old/homeworks/HW1/index.js
npm run check
```

Заготовки не містять готових рішень. Порожня сторінка до додавання коду очікувана. Для завдань на Node.js з файлами переходьте в папку конкретної роботи перед запуском. Залежності для окремих завдань додавайте в міру проходження курсу.
