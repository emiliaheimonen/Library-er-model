# Library-er-model

Tietokannan ER-malli kirjastojärjestelmälle annettujen toiminnallisten vaatimusten pohjalta.

```mermaid
erDiagram
    GENRE ||--o{ BOOK : "categorizes"
    USER ||--o| EMPLOYEE : "is a"
    USER ||--o| CUSTOMER : "is a"
    CUSTOMER ||--o{ LOAN : "makes"
    BOOK ||--o{ LOAN : "is borrowed in"

    GENRE {
        int genre_id PK
        string name
    }
    BOOK {
        int book_id PK
        string author
        string title
        int publication_year
        int page_count
        int genre_id FK
    }
    USER {
        int user_id PK
        string name
        string username
        string password
        int birth_year
    }
    EMPLOYEE {
        int user_id PK,FK
    }
    CUSTOMER {
        int user_id PK,FK
    }
    LOAN {
        int loan_id PK
        date loan_date
        int customer_id FK
        int book_id FK
    }
```
