# Закладки

Сохранённые ссылки из Telegram, X, YouTube, GitHub и других источников. Основной входной поток информации.

**Значения type:** `article` / `video` / `post` / `repo` / `tool` / `course`
**Поток статусов:** `saved → toread → read → processed`

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.url:
    displayName: URL
  note.type:
    displayName: Тип
  note.subjects:
    displayName: Subjects
  note.status:
    displayName: Status
  note.created:
    displayName: Created
views:
  - type: table
    name: All
    order:
      - file.name
      - url
      - type
      - subjects
      - status
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: To Read
    filters:
      and:
        - status == "toread"
    order:
      - file.name
      - url
      - type
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Read
    filters:
      and:
        - status == "read"
    order:
      - file.name
      - url
      - type
      - subjects
  - type: table
    name: Processed
    filters:
      and:
        - status == "processed"
    order:
      - file.name
      - type
      - subjects
```
