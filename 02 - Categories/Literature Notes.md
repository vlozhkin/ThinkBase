# Литературные заметки

Синтез всего, что вы читаете, смотрите и слушаете.

Литературная заметка фиксирует ключевые идеи из источника — книги, статьи, видео, подкаста или курса. Это не пересказ всего материала, а ваши выделенные моменты и собственная интерпретация лучших идей.

**Значения type:** `book` / `article` / `video` / `podcast` / `course`
**Поток статусов:** `saved → inprogress → complete`

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.type:
    displayName: Type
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
      - type
      - subjects
      - status
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: In Progress
    filters:
      and:
        - status == "inprogress"
    order:
      - file.name
      - type
  - type: table
    name: Complete
    filters:
      and:
        - status == "complete"
    order:
      - file.name
      - type
      - subjects
```
