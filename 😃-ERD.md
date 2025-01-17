
![image](https://github.com/user-attachments/assets/e4dfa478-1c4c-4d5f-8963-3e1e1b2d31fe)


# 관계 설명 (Entity Relationships)

<details>
<summary>1. User ↔ Wishlist</summary>
  
- **관계 설명**:
  - 한 사용자는 1개의 Wishlist를 가질 수 있음.
  - Wishlist는 User에 종속됨 (1:1 관계).
</details>

<details>
<summary>2. Wishlist ↔ WishlistItem</summary>
  
- **관계 설명**:
  - 하나의 Wishlist는 여러 개의 WishlistItem을 포함할 수 있음.
  - WishlistItem은 Wishlist에 속함 (1:N 관계).
</details>

<details>
<summary>3. WishlistItem ↔ Product</summary>
  
- **관계 설명**:
  - WishlistItem은 특정 Product를 참조함.
  - 하나의 Product는 여러 WishlistItem에 포함될 수 있음 (N:1 관계).
</details>

<details>
<summary>4. User ↔ Order</summary>
  
- **관계 설명**:
  - 한 사용자는 여러 개의 주문(Order)을 생성할 수 있음.
  - Order는 User에 종속됨 (1:N 관계).
</details>

<details>
<summary>5. Order ↔ OrderItem</summary>
  
- **관계 설명**:
  - 하나의 주문(Order)은 여러 개의 주문 항목(OrderItem)을 포함할 수 있음.
  - OrderItem은 Order에 속함 (1:N 관계).
</details>

<details>
<summary>6. OrderItem ↔ Product</summary>
  
- **관계 설명**:
  - OrderItem은 특정 Product를 참조함.
  - 하나의 Product는 여러 OrderItem에 포함될 수 있음 (N:1 관계).
</details>

<details>
<summary>7. Order ↔ Payment</summary>
  
- **관계 설명**:
  - 하나의 주문(Order)은 하나의 결제(Payment)와 연관됨.
  - Payment는 Order와 1:1 관계를 가짐.
</details>