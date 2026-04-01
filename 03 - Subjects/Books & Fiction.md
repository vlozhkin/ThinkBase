# Книги и фантастика

Фэнтези, научная фантастика, литература и авторы.

Эта предметная область охватывает заметки о книгах и художественной литературе: от обзоров прочитанного и заметок об авторах до размышлений о жанрах фэнтези и научной фантастики.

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
