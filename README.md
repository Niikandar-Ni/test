```mermaid
erDiagram
    USERS {
        int user_id PK
        varchar name
        varchar email
        varchar password_hash
        enum user_type "buyer, seller, admin"
    }

    SHOPS {
        int shop_id PK
        int owner_user_id FK "REFERENCES USERS"
        varchar shop_name
        enum status "pending, approved"
    }

    PRODUCTS {
        int product_id PK
        int shop_id FK "REFERENCES SHOPS"
        varchar product_name
        text description
        decimal price
        int stock_quantity
    }

    ORDERS {
        int order_id PK
        int buyer_user_id FK "REFERENCES USERS"
        int shipping_address_id FK "REFERENCES USER_ADDRESSES"
        datetime order_date
        decimal total_amount
        enum status "pending, shipped, delivered, cancelled"
    }

    ORDER_ITEMS {
        int order_item_id PK
        int order_id FK "REFERENCES ORDERS"
        int product_id FK "REFERENCES PRODUCTS"
        int quantity
        decimal unit_price
    }

    CARTS {
        int cart_id PK
        int user_id FK "REFERENCES USERS"
    }

    CART_ITEMS {
        int cart_item_id PK
        int cart_id FK "REFERENCES CARTS"
        int product_id FK "REFERENCES PRODUCTS"
        int quantity
    }

    PRODUCT_IMAGES {
        int image_id PK
        int product_id FK "REFERENCES PRODUCTS"
        varchar image_url
    }

    ORDER_CHATS {
        int chat_id PK
        int order_id FK "REFERENCES ORDERS"
        int sender_user_id FK "REFERENCES USERS"
        datetime sent_at
        text message
    }

    SHOP_REVIEWS {
        int review_id PK
        int shop_id FK "REFERENCES SHOPS"
        int reviewer_user_id FK "REFERENCES USERS"
        int rating "1-5"
        text comment
        datetime review_date
    }

    USER_ADDRESSES {
        int address_id PK
        int user_id FK "REFERENCES USERS"
        varchar address_line1
        varchar city
        varchar postal_code
        varchar country
        boolean is_default
    }

    USERS ||--o{ SHOPS : has
    SHOPS ||--o{ PRODUCTS : contains
    USERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : is_part_of
    USERS ||--o{ CARTS : has_one
    CARTS ||--o{ CART_ITEMS : contains
    PRODUCTS ||--o{ CART_ITEMS : is_in
    PRODUCTS ||--o{ PRODUCT_IMAGES : has
    ORDERS ||--o{ ORDER_CHATS : has
    USERS ||--o{ ORDER_CHATS : sends
    SHOPS ||--o{ SHOP_REVIEWS : is_reviewed_by
    USERS ||--o{ SHOP_REVIEWS : writes
    USERS ||--o{ USER_ADDRESSES : manages
    USER_ADDRESSES ||--o{ ORDERS : is_used_for
```
