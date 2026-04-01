---
categories:
  - "[[Projects]]"
subjects:
  -
status: someday
created: {{date:YYYY-MM-DD}}
---
# {{title}}

## Цель
*Как выглядит успех этого проекта?*

---
## Файлы проекта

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
views:
  - type: table
    name: All
    order:
      - file.name
      - categories
      - status
```

---
## Вехи
- [ ]
- [ ]
- [ ]

---
## Заметки

