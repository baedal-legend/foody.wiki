### **주문, p_order**

| 필드명          | 타입            | 설명          |
|--------------|---------------|-------------|
| id           | VARCHAR(40)   | 주문 ID, [PK] |
| store_id     | VARCHAR(40)   | 상점 ID, [PK] |
| user_id      | BIGINT        | 회원 ID, [FK] |
| total_amount | DECIMAL(10,0) | 회원 ID, [FK] |
| status       | VARCHAR(20)   | 주문 상태       |
| createdBy    | BIGINT        | 생성자 ID      |
| createdAt    | DATETIME      | 생성 일시       |
| updatedBy    | BIGINT        | 수정자 ID      |
| updatedAt    | DATETIME      | 수정 일시       |
