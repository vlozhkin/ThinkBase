# Искусственный интеллект

Всё, что связано с ИИ — большие языковые модели, автоматизация, машинное обучение, нейросети и AI-инструменты.

Эта предметная область охватывает заметки о применении и понимании искусственного интеллекта: от промпт-инжиниринга и работы с LLM до автоматизации рабочих процессов и архитектуры нейронных сетей.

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
