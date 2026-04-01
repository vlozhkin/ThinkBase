# AI-Powered ThinkBase

Персональная база знаний в Obsidian, управляемая с помощью AI-ассистента Клавы (Claude через Telegram-бота).

---

## Структура

```
AI-Powered ThinkBase/
├── 00 - Inbox/      ← Входящие: сюда падают новые файлы и ссылки
├── 01 - Notes/      ← Все заметки, плоская структура без подпапок
├── 02 - Categories/ ← 13 категорий (навигационные хабы)
├── 03 - Subjects/   ← 10 предметных областей (сквозные линзы)
├── 04 - System/     ← Шаблоны и вложения
├── HOME.md          ← Точка входа
├── CLAUDE.md        ← Главная инструкция для AI-ассистента
└── README.md        ← Этот файл
```

### 13 категорий

Bookmarks · Permanent Notes · Literature Notes · X Posts · LinkedIn Posts · Projects · Reviews · AI Prompts · SOPs · Reference Guides · Recipes · Watchlist · Wishlist

### 10 предметных областей

AI · Programming · Business · Productivity · Smart Home · Cooking · Travel · Entertainment · Books & Fiction · Home Building

---

## Как работает навигация

Система использует динамические ссылки вместо папок.

Каждая заметка в `01 - Notes/` содержит YAML-свойство `categories:` с wikilink на категорию:

```yaml
---
categories:
  - "[[Bookmarks]]"
subjects:
  - "[[AI]]"
  - "[[Programming]]"
created: 2026-03-21
url: "https://example.com"
---
```

Контейнерная заметка категории в `02 - Categories/` использует запрос Obsidian Bases (`file.hasLink(this.file)`), который автоматически находит все заметки, ссылающиеся на неё.

**Распределение заметки = добавление правильной wikilink в `categories:`.** Никакой ручной сортировки, никаких подпапок.

---

## Настройка Obsidian

Три параметра, которые нужно настроить один раз:

1. **Расположение новых заметок** — Settings → Files & Links → Default location for new notes → `01 - Notes`

2. **Расположение вложений** — Settings → Files & Links → Default location for new attachments → `04 - System/Attachments`

3. **Плагин Bases** — Settings → Core plugins → включить **Bases** (нужен для автоматических запросов в категориях)

---

## Работа с Клавой (AI-ассистент)

Клава — это Claude на удалённом сервере, доступный через Telegram-бота. Клава читает файлы `CLAUDE.md` в каждой папке хранилища и понимает его структуру.

Примеры того, что можно попросить:

- Сохранить ссылку из Telegram как закладку
- Обработать Inbox и разложить файлы по категориям
- Записать рецепт с ингредиентами и шагами
- Добавить фильм или сериал в Watchlist
- Написать черновик поста для X или LinkedIn
- Найти заметки по теме или ингредиенту
- Создать еженедельный обзор
