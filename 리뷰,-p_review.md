### **리뷰, p_review**

| 필드명       | 타입          | 설명           |
|-----------|-------------|--------------|
| id        | VARCHAR(40) | 리뷰 ID, [PK]  |
| order_id  | VARCHAR(40) | 주문 ID, [FK]  |
| user_id   | BIGINT      | 작성자 ID, [FK] |
| content   | TEXT        | 리뷰 내용        |
| createdBy | BIGINT      | 생성자 ID       |
| createdAt | DATETIME    | 생성 일시        |
| updatedBy | BIGINT      | 수정자 ID       |
| updatedAt | DATETIME    | 수정 일시        |