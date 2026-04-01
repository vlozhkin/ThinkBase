# Путешествия

Маршруты, road trip, места, дорога и автопутешествия.

Эта предметная область охватывает заметки о путешествиях: планирование маршрутов, обзоры мест, заметки из поездок, автопутешествия и всё, что связано с дорогой и открытием новых мест.

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.categories:
    displayName: Category
  note.status:
    displayName: Status
  note.created:
    displayName: Created
views:
  - type: table
    name: All
    order:
      - file.name
      - categories
      - status
      - created
    sort:
      - property: created
        direction: DESC
```
