# Бизнес

Стартапы, управление компанией, продукт, операционка и маркетинг.

Эта предметная область охватывает заметки о построении и развитии бизнеса: от запуска стартапа и продуктовой стратегии до операционных процессов, найма, маркетинга и монетизации.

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
