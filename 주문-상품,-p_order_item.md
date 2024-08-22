### **주문 상품, p_order_item**

| 필드명           | 타입            | 설명             |
|---------------|---------------|----------------|
| id            | BIGINT        | 주문 상품 ID, [PK] |
| order_id      | VARCHAR(40)   | 주문 ID, [FK]    |
| product_id    | VARCHAR(40)   | 상품 ID, [FK]    |
| product_name  | VARCHAR(100)  | 상품명            |
| product_price | DECIMAL(10,0) | 상품 가격          |
| quantity      | INT           | 주문 수량          |
| createdBy     | BIGINT        | 생성자 ID         |
| createdAt     | DATETIME      | 생성 일시          |
| updatedBy     | BIGINT        | 수정자 ID         |
| updatedAt     | DATETIME      | 수정 일시          |