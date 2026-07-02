````markdown
# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích vì sao Prompt cũ thất bại

**Prompt cũ:**

> "Tìm lỗi và sửa code giúp tôi."

### Lý do thất bại

Prompt trên không cung cấp **ngữ cảnh nghiệp vụ (Business Context)** nên AI chỉ nhìn vào cú pháp và cấu trúc của đoạn mã.

Trong trường hợp này:

- Điều kiện `order.getTotalAmount() > 500000` hoàn toàn **đúng về mặt cú pháp**.
- AI không biết quy định của doanh nghiệp là **đơn hàng từ 500.000 VNĐ trở lên (>= 500000) mới được miễn phí vận chuyển**.
- Vì không có Business Rule để đối chiếu, AI dễ cho rằng đoạn code không có lỗi logic và chỉ tập trung vào việc tối ưu cú pháp, ví dụ:
  - Rút gọn `if-else`.
  - Đổi sang toán tử ba ngôi (`?:`).
  - Tối ưu cách viết mà vẫn giữ nguyên lỗi `>`.

=> Đây là **lỗi nghiệp vụ (Business Logic Bug)** chứ không phải lỗi cú pháp, vì vậy AI chỉ có thể phát hiện khi được cung cấp đầy đủ ngữ cảnh.

---

# 2. Prompt nâng cao

```text
Đóng vai Senior Java Developer kiêm Code Reviewer.

Mục tiêu:
Đọc hiểu, đối chiếu Business Rule với mã nguồn hiện tại, xác định lỗi logic nghiệp vụ và Refactor mã theo tiêu chuẩn Clean Code.

Ngữ cảnh:
Đây là module tính phí vận chuyển của hệ thống TechShop.

Business Rule:
- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ sẽ bị tính phí vận chuyển.

Ràng buộc:
- So sánh mã nguồn với Business Rule để tìm lỗi logic.
- Chỉ rõ nguyên nhân gây lỗi.
- Nếu phát hiện toán tử điều kiện sai thì sửa đúng theo Business Rule.
- Refactor hàm theo Clean Code.
- Loại bỏ các khối if-else không cần thiết.
- Không thay đổi nghiệp vụ ngoài yêu cầu.
- Giải thích ngắn gọn lý do refactor.

Định dạng đầu ra:
1. Lỗi tìm được.
2. Giải thích nguyên nhân.
3. Mã nguồn Java sau khi Refactor.
4. Tóm tắt các điểm đã cải thiện.

Mã nguồn:

public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

---

# 3. Kết quả Refactor của AI

### Lỗi được phát hiện

- Business Rule quy định:
  - **Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) được miễn phí vận chuyển.**
- Mã nguồn hiện tại sử dụng:
  ```java
  order.getTotalAmount() > 500000
  ```
- Điều này khiến đơn hàng đúng **500.000 VNĐ** không được miễn phí vận chuyển.

### Nguyên nhân

Đây là lỗi **Business Logic**, do sử dụng toán tử `>` thay vì `>=`.

### Mã nguồn sau khi Refactor

```java
public boolean isFreeShip(Order order) {
    return order.getTotalAmount() >= 500000;
}
```

### Các điểm đã cải thiện

- Sửa đúng Business Rule bằng cách thay `>` thành `>=`.
- Loại bỏ hoàn toàn khối `if-else` dư thừa.
- Mã nguồn ngắn gọn, dễ đọc và đúng theo nguyên tắc Clean Code.
- Giữ nguyên chức năng nghiệp vụ nhưng khắc phục lỗi logic ảnh hưởng đến khách hàng.

---

# 4. Kết luận

Prompt mới đáp ứng đầy đủ **5 thành phần của Prompt chuẩn**:

- **Role (Vai trò):** Senior Java Developer kiêm Code Reviewer.
- **Task (Mục tiêu):** Tìm lỗi logic và Refactor mã nguồn.
- **Context (Ngữ cảnh):** Module tính phí vận chuyển của TechShop.
- **Constraints (Ràng buộc):** Đối chiếu Business Rule, sửa đúng toán tử, áp dụng Clean Code.
- **Output Format (Định dạng):** Báo cáo lỗi, giải thích và mã nguồn Java sau khi Refactor.

Nhờ bổ sung **Business Rule**, AI có thể phát hiện đúng lỗi logic (`>` thay vì `>=`) và đưa ra phiên bản mã nguồn vừa chính xác về nghiệp vụ vừa sạch hơn theo chuẩn Clean Code.
````
