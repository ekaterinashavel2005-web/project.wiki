# Функциональные требования CardGen

CardGen — консольная программа, которая превращает Markdown-конспект (вопрос/ответ) в набор карточек и помогает их повторять.

## Ключевые функции

| № | Функция | Страница | Релиз |
|---|---|---|---|
| F1 | Загрузка конспекта из файла | [Function-Load-Notes](https://github.com/ekaterinashavel2005-web/project/wiki/Function-Load-Notes) | MVP |
| F2 | Разбор Markdown на пары «вопрос/ответ» | [Function-Parse-Notes](https://github.com/ekaterinashavel2005-web/project/wiki/Function-Parse-Notes) | MVP |
| F3 | Генерация набора карточек | [Function-Generate-Cards](https://github.com/ekaterinashavel2005-web/project/wiki/Function-Generate-Cards) | MVP |
| F4 | Режим повторения в случайном порядке | [Function-Review-Mode](https://github.com/ekaterinashavel2005-web/project/wiki/Function-Review-Mode) | MVP |
| F5 | Отметка «знаю / не знаю» и итог сессии | [Function-Self-Assessment](https://github.com/ekaterinashavel2005-web/project/wiki/Function-Self-Assessment) | MVP / Release-1 |
| F6 | Экспорт карточек в JSON | [Function-Export-Cards](https://github.com/ekaterinashavel2005-web/project/wiki/Function-Export-Cards) | Release-1 |

## Роли
- **Студент** — основной пользователь, запускает программу и повторяет карточки.
- **Автор проекта (администратор)** — ведёт бэклог, принимает Pull Request.

## Сценарии использования
Всего описано 10 сценариев (UC-1 … UC-10), они распределены по страницам функций:
F1 — UC-1, UC-2; F2 — UC-3, UC-4; F3 — UC-5; F4 — UC-6, UC-7; F5 — UC-8, UC-9; F6 — UC-10.

Связанные документы: [Non-functional-requirements](https://github.com/ekaterinashavel2005-web/project/wiki/Non-functional-requirements), [Architecture](https://github.com/ekaterinashavel2005-web/project/wiki/Architecture), [WBS](https://github.com/ekaterinashavel2005-web/project/wiki/WBS).
