# 7) Сумма факториалов 1! + 2! + ... + n! (одним циклом)

```mermaid
flowchart TD
    A([Начало])
    B[/Ввод n/]
    C[s = 0, fact = 1, i = 1]
    D{i <= n?}
    E[fact = fact * i]
    F[s = s + fact]
    G[i = i + 1]
    H[/Вывод s/]
    Z([Конец])

    A --> B --> C --> D
    D -- Да --> E --> F --> G --> D
    D -- Нет --> H --> Z
```
