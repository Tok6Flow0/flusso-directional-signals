# Directional Signals: decision flow

```mermaid
flowchart TD
    A[Rank perpetuals by absolute funding] --> B[Read each venue's rate<br/>and its own 95th percentile]
    B --> C{Two or more venues<br/>at their extreme, same sign?}
    C -- No --> Z[No signal]
    C -- Yes --> D{Extreme is 24h old or less<br/>on a venue you can trade?}
    D -- No --> Z
    D -- Yes --> E{Fewer than 6 sign flips in 24h?}
    E -- No --> Z
    E -- Yes --> F{Already holding<br/>this underlying?}
    F -- Yes --> Z
    F -- No --> G{Funding negative?}
    G -- Yes --> H[Buy]
    G -- No --> I[Sell]
    H --> J[Attach stop-loss and take-profit]
    I --> J
    J --> K{Funding flipped, or fewer than<br/>two venues still extreme?}
    K -- No --> K2[Hold] --> K
    K -- Yes --> L[Close]
```
