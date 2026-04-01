# Рецепты

Коллекция рецептов — от быстрых перекусов до сложных блюд. Ищите по ингредиентам, кухне или настроению.

**Поток статусов:** `tried → favorite`

---

```base
filters:
  and:
    - file.hasLink(this.file)
properties:
  file.name:
    displayName: Title
  note.ingredients:
    displayName: Ингредиенты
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
      - ingredients
      - subjects
      - status
      - created
    sort:
      - property: created
        direction: DESC
  - type: table
    name: Tried
    filters:
      and:
        - status == "tried"
    order:
      - file.name
      - ingredients
      - created
  - type: table
    name: Favorites
    filters:
      and:
        - status == "favorite"
    order:
      - file.name
      - ingredients
      - subjects
```
