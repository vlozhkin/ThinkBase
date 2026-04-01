# Развлечения

Сериалы, фильмы, музыка, винил, игры и MUD.

Эта предметная область собирает заметки обо всём, что связано с развлечениями и досугом: от обзоров сериалов и фильмов до коллекционирования винила, видеоигр и текстовых MUD.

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
