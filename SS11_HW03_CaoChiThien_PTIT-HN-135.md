## 1. Giải thích vì sao Prompt cũ thất bại

**Prompt cũ:**

> *"Tìm lỗi và sửa code giúp tôi."*

**Lý do thất bại:**

* **Không cung cấp Business Rule**

  * AI chỉ nhìn thấy cú pháp của chương trình mà không biết yêu cầu nghiệp vụ là:

    * **Đơn hàng từ 500.000 VNĐ trở lên (>=) được miễn phí vận chuyển.**
  * Vì vậy AI không có cơ sở để kết luận toán tử `>` là sai.

* **Thiếu Context**

  * Không nói đây là chức năng kiểm tra điều kiện Freeship trong hệ thống TechShop.
  * AI chỉ đánh giá chất lượng mã nguồn, không đối chiếu với quy tắc nghiệp vụ.

* **Thiếu mục tiêu cụ thể**

  * Prompt chỉ yêu cầu "tìm lỗi", nên AI thường ưu tiên các lỗi dễ nhận biết như:

    * code chưa tối ưu,
    * if-else dài dòng,
    * có thể thay bằng toán tử ba ngôi (ternary operator).

* **Không yêu cầu đối chiếu nghiệp vụ**

  * AI không được yêu cầu so sánh code với Business Rule nên dễ bỏ qua lỗi logic ẩn.

**Kết luận:**

Prompt cũ thất bại vì **AI không thể tự suy luận chính xác quy tắc nghiệp vụ nếu người dùng không cung cấp Context**. Trong trường hợp này, lỗi không nằm ở cú pháp mà nằm ở **logic nghiệp vụ (Business Logic)**.

---

## 2. Prompt nâng cao

````text
Đóng vai Senior Java Developer và Software Code Reviewer có nhiều kinh nghiệm về Clean Code và Business Logic Validation.

Nhiệm vụ:
Phân tích đoạn mã Java dưới đây, đối chiếu với Business Rule được cung cấp để tìm lỗi logic, giải thích nguyên nhân và Refactor mã nguồn theo chuẩn Clean Code.

Ngữ cảnh:
Đây là chức năng kiểm tra điều kiện miễn phí vận chuyển (Freeship) của hệ thống TechShop.

Business Rule:
- Đơn hàng có giá trị từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ phải trả phí vận chuyển.

Ràng buộc:
- Đối chiếu chính xác Business Rule với mã nguồn.
- Chỉ rõ nếu có lỗi toán tử logic.
- Giải thích nguyên nhân gây lỗi nghiệp vụ.
- Refactor hàm để loại bỏ if-else không cần thiết.
- Giữ nguyên chức năng của chương trình.
- Viết theo Java 17 và Clean Code.
- Chỉ trả về:
  1. Danh sách lỗi tìm được.
  2. Mã nguồn sau khi Refactor.
- Không thêm thư viện ngoài.

Đoạn mã cần phân tích:

```java
public boolean isFreeShip(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```
````

---

## 3. Kết quả Refactor của AI

### Các lỗi được phát hiện

* **Lỗi logic nghiệp vụ**

  * Business Rule quy định:

    * **Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) được miễn phí vận chuyển.**
  * Mã nguồn hiện tại sử dụng:

```java
order.getTotalAmount() > 500000
```

* Điều này làm cho các đơn hàng đúng **500.000 VNĐ** không được miễn phí vận chuyển, gây sai lệch so với yêu cầu nghiệp vụ.

* **Code chưa tối ưu**

  * Khối `if-else` chỉ để trả về giá trị `true/false`, có thể trả về trực tiếp biểu thức điều kiện.

---

### Mã nguồn sau khi Refactor

```java
public boolean isFreeShip(Order order) {
    return order.getTotalAmount() >= 500000;
}
```

### Kết quả đạt được

* Sửa đúng lỗi logic theo **Business Rule** (`>` → `>=`).
* Loại bỏ khối `if-else` dư thừa.
* Mã nguồn ngắn gọn, dễ đọc và tuân thủ **Clean Code**.
* Giữ nguyên chức năng của chương trình nhưng đảm bảo các đơn hàng **500.000 VNĐ** cũng được áp dụng chính sách miễn phí vận chuyển theo đúng yêu cầu nghiệp vụ.
