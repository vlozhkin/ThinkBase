# Программирование

Код, DevOps, Linux, git, инструменты разработки, серверы и CI/CD.

Эта предметная область собирает заметки обо всём, что связано с разработкой: языки программирования, администрирование серверов, контейнеризация, пайплайны деплоя и инструменты, которые делают работу разработчика эффективнее.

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
