# Что посмотреть

Фильмы, сериалы, документалки и шоу — с жанрами, актёрами и вашими оценками. Никогда не забудете, что хотели посмотреть.

**Поток статусов:** `towatch → watched`

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.genre:
    displayName: Жанр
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
      - genre
      - type
      - status
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: To Watch
    filters:
      and:
        - status == "towatch"
    order:
      - file.name
      - genre
      - type
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Watched
    filters:
      and:
        - status == "watched"
    order:
      - file.name
      - genre
      - type
```
