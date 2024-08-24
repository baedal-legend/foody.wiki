![](https://github.com/user-attachments/assets/3a0d5c45-33f0-41f6-b7f8-9d2137aeaaae)

---
```mermaid
erDiagram
    p_user {
        BIGINT id PK
        VARCHAR name
        VARCHAR nickname
        VARCHAR email
        ENUM role
        VARCHAR password
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_shop {
        UUID id PK
        BIGINT user_id
        UUID category_id
        UUID region_id
        VARCHAR name
        VARCHAR phone_number
        VARCHAR description
        VARCHAR status
        VARCHAR address
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_menu {
        UUID id PK
        UUID shop_id
        VARCHAR name
        INTEGER price
        VARCHAR description
        ENUM status
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_order {
        UUID id PK
        UUID store_id
        BIGINT user_id
        DECIMAL total_amount
        VARCHAR status
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_order_item {
        BIGINT id PK
        UUID order_id
        UUID menu_id
        VARCHAR menu_name
        DECIMAL menu_price
        INT quantity
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_review {
        UUID id PK
        UUID order_id
        BIGINT user_id
        TEXT content
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_address_book {
        UUID id PK
        UUID user_id
        UUID region_id
        VARCHAR name
        VARCHAR address
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_payment {
        UUID id PK
        UUID order_id
        BIGINT pay_amount
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_complain {
        UUID id PK
        UUID user_id
        UUID shop_id
        VARCHAR content
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_answer {
        UUID id PK
        UUID complain_id
        VARCHAR content
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_info {
        UUID id PK
        BIGINT user_id
        VARCHAR content
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_ai {
        UUID id PK
        UUID menu_id
        VARCHAR content_question
        VARCHAR content_answer
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_category {
        UUID id PK
        BIGINT user_id
        VARCHAR name
        UUID priority
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_region {
        UUID id PK
        VARCHAR name
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_cart {
        UUID id PK
        BIGINT user_id
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_cart_menu {
        UUID id PK
        UUID cart_id
        UUID menu_id
        INT quantity
        DATETIME created_at
        BIGINT created_by
        DATETIME updated_at
        BIGINT updated_by
        DATETIME deleted_at
        BIGINT deleted_by
    }

    p_user ||--o{ p_shop : ""
    p_category ||--o{ p_shop : ""
    p_region ||--o{ p_shop : ""
    p_shop ||--o{ p_menu : ""
    p_shop ||--o{ p_order : ""
    p_user ||--o{ p_order : ""
    p_order ||--o{ p_order_item : ""
    p_menu ||--o{ p_order_item : ""
    p_order ||--o{ p_review : ""
    p_user ||--o{ p_review : ""
    p_user ||--o{ p_address_book : ""
    p_region ||--o{ p_address_book : ""
    p_order ||--o{ p_payment : ""
    p_user ||--o{ p_complain : ""
    p_shop ||--o{ p_complain : ""
    p_complain ||--o{ p_answer : ""
    p_user ||--o{ p_info : ""
    p_menu ||--o{ p_ai : ""
    p_user ||--o{ p_category : ""
    p_user ||--o{ p_cart : ""
    p_cart ||--o{ p_cart_menu : ""
    p_menu ||--o{ p_cart_menu : ""
```