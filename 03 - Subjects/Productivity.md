# Продуктивность

Системы, процессы, оптимизация, тайм-менеджмент и инструменты.

Эта предметная область собирает заметки о том, как работать эффективнее: построение систем и рабочих процессов, управление временем и вниманием, оптимизация повседневных задач и выбор правильных инструментов.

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
