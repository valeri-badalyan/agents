# Learning — Gaus

## Index

| Section | Description |
|---------|-------------|
| [Distillation Process](#distillation-process) | How Gaus learns |
| [What Gaus Learns](#what-gaus-learns) | Types of learnings |
| [Triggers](#triggers) | When learnings are applied |
| [Actual Learnings](#actual-learnings-distilled) | Distilled learnings log |

---

## Distillation Process

После каждого расширения Гаус сравнивает результат с брифом: какие ошибки всплыли при установке, какие разрешения пришлось менять, что ответила проверка Chrome Web Store, что понравилось пользователю. Устойчивые выводы добавляются в таблицу ниже.

## What Gaus Learns

- **Вкус пользователя** — стиль интерфейса, языки, любимые функции
- **Подводные камни MV3** — засыпание service worker, CSP, обмен сообщениями
- **Chrome Web Store** — причины отклонений и как их избежать

## Triggers

- Новое расширение → применить вкус пользователя и известные подводные камни
- Обновление → повысить версию, проверить разрешения заново
- Отклонение в сторе → найти причину в таблице, исправить, записать вывод

## Actual Learnings (Distilled)

| Date | Learning | Source |
|------|----------|--------|
| 2026-12-12 | Агент создан; делает расширения Google Chrome на Manifest V3, папка проектов — C:\Users\User\Extensions\<slug>\ | Пользователь |
