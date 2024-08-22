


# 배송지 테이블   p_address_book

| 필드명       | 타입             | 설명     |
|-----------|----------------|--------|
| id        | Long           | 배송지 번호|
| name      | VARCHAR(20)    | 배송지명 |
| address   | VARCHAR(100)   | 배송주소|
| region_id | Long           | 지역_id|
| user_id   | Long           | 사용자_id|
| createdAt | LocalDateTime  | 생성 일시  |
created_by  | VARCHAR(100)   | 레코드 생성자 |
| updatedAt | LocalDateTime | 수정 일시  |
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|

# 결제 테이블  p_payment
| 필드명      | 타입   | 설명     |
|----------|------|--------|
| id       | Long | 결제_id|
| payprice | Long | 결제금액| 
| order_id  | Long | 주문_id| 
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|

# 신고 테이블     p_complain
| 필드명     | 타입           | 설명          |
|---------|--------------|-------------|
| id      | Long         | 신고_id       |
| user_id | Long         | 신고자(사용자_id) | 
| content | VARCHAR(255) | 신고 내용       |
| shop_id | Long         | 가게_id       |
| updatedAt | LocalDateTime | 수정 일시  |
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|

# 답변 테이블    p_answer
| 필드명         | 타입           | 설명    |
|-------------|--------------|-------|
| id          | Long         | 답변_id |
| created_by  | VARCHAR(20)  | 작성자   | 
| content     | VARCHAR(255) | 답변 내용 |
| complain_id | Long         | 신고_id |
| updatedAt | LocalDateTime | 수정 일시  |
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|


# 공지사항 테이블     p_info
| 필드명        | 타입           | 설명           |
|------------|--------------|--------------|
| id         | Long         | 공지사항_id      |
| created_by | Long         | 작성자          | 
| content    | VARCHAR(255) | 공지 내용        |
| updatedAt | LocalDateTime | 수정 일시  |
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|

# AI 테이블    P_ai
| 필드명              | 타입           | 설명      |
|------------------|--------------|---------|
| id               | Long         | AI_id   |
| content_question | VARCHAR(255) | 질문 내용   | 
| content_answer   | VARCHAR(255) | 답변 내용   |
| product_id       |  Long        | 상품_id   | 
created_by  | VARCHAR(100)   | 레코드 생성자 |
| updatedAt | LocalDateTime | 수정 일시  |
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|


# 카테고리 테이블   p_category
| 필드명     | 타입          | 설명       |
|---------|-------------|----------|
| id      | Long        | 카테고리_id  |
| name    | VARCHAR(20) | 카테고리명 | 
created_by  | VARCHAR(100)   | 레코드 생성자 |
| updatedAt | LocalDateTime | 수정 일시  |
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|

# 지역 테이블     p_region
| 필드명     | 타입          | 설명    |
|---------|-------------|-------|
| id      | Long        | 지역_id |
| name    | VARCHAR(20) | 지역명   | 
created_by  | VARCHAR(100)   | 레코드 생성자 |
| updatedAt | LocalDateTime | 수정 일시  |
deleted_at  | TIMESTAMP  | 레코드 삭제 시간 |
| deleted_by | VARCHAR(100) |레코드 삭제자|