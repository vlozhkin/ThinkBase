# Список желаний

Вещи, которые хочется купить или получить — от гаджетов до книг. Отслеживайте статус и цену.

**Поток статусов:** `want → ordered → got`

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.price:
    displayName: Цена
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
      - price
      - subjects
      - status
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Want
    filters:
      and:
        - status == "want"
    order:
      - file.name
      - price
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Ordered
    filters:
      and:
        - status == "ordered"
    order:
      - file.name
      - price
      - created
  - type: table
    name: Got
    filters:
      and:
        - status == "got"
    order:
      - file.name
      - price
      - subjects
```
