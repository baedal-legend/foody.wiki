### **주문 상품, p_order_item**

| 필드명           | 타입            | 설명             |
|---------------|---------------|----------------|
| id            | VARCHAR(40)   | 주문 상품 ID, [PK] |
| order_id      | VARCHAR(40)   | 주문 ID, [FK]    |
| product_id    | VARCHAR(40)   | 상품 ID, [FK]    |
| product_name  | VARCHAR(100)  | 상품명            |
| product_price | decimal(10,0) | 상품 가격          |
| quantity      | int           | 주문 수량          |
| createdBy     | Long          | 생성자 ID         |
| createdAt     | LocalDateTime | 생성 일시          |
| updatedBy     | Long          | 수정자 ID         |
| updatedAt     | LocalDateTime | 수정 일시          |