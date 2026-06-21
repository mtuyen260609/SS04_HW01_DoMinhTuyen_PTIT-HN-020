# BÀI 1: Phân tích & Lựa chọn

## Đáp án

**Lựa chọn: Phương án B.**

---

## Giải thích

Phương án B là prompt tối ưu nhất vì đáp ứng đầy đủ các thành phần của một prompt chất lượng, giúp AI hiểu rõ vai trò, mục tiêu, ngữ cảnh, các ràng buộc cần tuân thủ và định dạng đầu ra. Nhờ đó, AI có thể tái cấu trúc mã nguồn theo đúng yêu cầu là sử dụng **Guard Clauses (return sớm)**, đồng thời vẫn giữ nguyên nghiệp vụ của chương trình.

---

## Phân tích dựa trên 5 thành phần của Prompt

### 1. Vai trò (Role)

Prompt quy định rõ:

> "Hãy đóng vai trò là một Java Senior Developer."

Việc xác định vai trò giúp AI tiếp cận bài toán theo góc nhìn của một lập trình viên Java giàu kinh nghiệm, ưu tiên các nguyên tắc Clean Code, khả năng bảo trì và tính dễ đọc của mã nguồn.

---

### 2. Mục tiêu (Task)

Prompt xác định rõ nhiệm vụ:

> "Tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

Đây là yêu cầu cụ thể, giúp AI biết chính xác kỹ thuật cần áp dụng thay vì chỉ thực hiện các thay đổi mang tính hình thức.

---

### 3. Ngữ cảnh (Context)

Prompt nêu rõ đang xử lý lớp `DiscountService` có nhiều câu lệnh `if-else` lồng nhau cần được tái cấu trúc.

Ngữ cảnh này giúp AI hiểu đây là bài toán **refactor mã nguồn**, không phải viết lại chương trình hoặc thay đổi thuật toán.

---

### 4. Ràng buộc (Constraints)

Prompt đưa ra các ràng buộc quan trọng:

* Giữ nguyên logic nghiệp vụ tính chiết khấu.
* Không thay đổi kiểu dữ liệu đầu vào và đầu ra.
* Sử dụng Java 11.

Các ràng buộc này giúp hạn chế việc AI tự ý thay đổi chức năng hoặc sử dụng cú pháp không phù hợp với yêu cầu.

---

### 5. Định dạng đầu ra (Output Format)

Prompt yêu cầu:

* Trả về mã nguồn Java hoàn chỉnh.
* Kèm theo phần giải thích ngắn bằng tiếng Việt.

Nhờ đó, kết quả vừa có thể sử dụng ngay, vừa giúp người đọc hiểu được các thay đổi đã thực hiện.

---

# Phân tích lý do loại trừ các phương án còn lại

## Phương án A

**Prompt:**

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

* Không xác định vai trò của AI.
* Không nêu rõ mục tiêu cần sử dụng Guard Clauses.
* Không có ngữ cảnh cụ thể.
* Không có ràng buộc giữ nguyên nghiệp vụ.
* Không yêu cầu định dạng đầu ra.

### Nguy cơ

Do yêu cầu quá chung chung, AI có thể:

* Chỉ đổi tên biến hoặc định dạng lại mã.
* Chuyển sang `switch-case`.
* Áp dụng các Design Pattern khác.
* Thay đổi logic chương trình.

Kết quả có thể không đúng với yêu cầu của đề bài.

---

## Phương án C

**Prompt:**

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

* Không yêu cầu sử dụng Guard Clauses.
* Không xác định vai trò của AI.
* Không có ràng buộc giữ nguyên nghiệp vụ.
* Không quy định định dạng đầu ra.
* Ép sử dụng Stream API mặc dù bài toán không liên quan đến xử lý tập hợp dữ liệu.

### Nguy cơ

Việc sử dụng Java Stream API trong trường hợp này là không phù hợp vì Stream chủ yếu được thiết kế để xử lý Collection.

AI có thể:

* Viết mã phức tạp hơn.
* Làm giảm tính dễ đọc.
* Thay đổi luồng xử lý.
* Phát sinh lỗi logic trong quá trình refactor.

Điều này trái với mục tiêu của Clean Code là tạo ra mã nguồn rõ ràng, đơn giản và dễ bảo trì.

