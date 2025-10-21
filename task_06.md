# 6) Факториал n!

```mermaid
flowchart TD
    A([Начало])
    B[/Ввод n/]
    C[p = 1, i = 1]
    D{i <= n?}
    E[p = p * i]
    F[i = i + 1]
    H[/Вывод p/]
    Z([Конец])

    A --> B --> C --> D
    D -- Да --> E --> F --> D
    D -- Нет --> H --> Z
```
