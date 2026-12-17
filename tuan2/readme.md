# Thực Hành & Bài Tập Tuần 2 
 **Đối tượng học:** Mini-Platform Thương Mại Đơn Hàng Đa Bước (PHP + MySQL)

---

## 1. `HieuHV31-ThucHanhTuan2.docx`

Thiết kế Prompt và sử dụng AI để phân tích chức năng **Đặt hàng đa bước (Checkout Wizard 3 bước & Tạo đơn hàng bằng PDO Transaction)** trong dự án Mini-Platform:

* **So sánh 3 mức độ Prompt (Tệ, Khá, Tốt):**
  * Đánh giá sự khác biệt về chất lượng đầu ra của AI khi thay đổi độ chi tiết của ngữ cảnh, phạm vi, ràng buộc chống suy đoán và định dạng đầu ra.
* **Mô tả luồng chức năng bằng Prompt tốt theo 3 lượt hỏi mẫu:**
  * *Lượt 1 (Mapping):* Lập bảng bản đồ 7 thành phần chính tham gia vào module Đặt hàng kèm đường dẫn file.
  * *Lượt 2 (Deep Dive):* Truy vết tuần tự 8 bước thực thi từ phía trình duyệt qua Front Controller .
  * *Lượt 3 (Verify Assumptions):* Kiểm tra tình huống ngoại lệ khi sản phẩm hết tồn kho hoặc ngừng bán, trích dẫn nguyên văn code xử lý 2 lớp bảo vệ và cơ chế `rollBack()`.
* **Đối chiếu với mã nguồn & tài liệu thật:**
  * Lập bảng kiểm chứng 5 điểm trọng yếu, phát hiện và đánh dấu `[SAI]` các điểm lệch giữa tài liệu/giả định AI với code thực tế (cấu hình `SameSite=Lax`, số lượng test case thực tế là 34 thay vì 32, `hasValidShipping()` chưa validate regex SĐT, khối `catch` nối thẳng `$e->getMessage()` và `order_code` chưa có retry).
* **Vẽ sơ đồ luồng dạng văn bản:** Minh họa luồng xử lý của `POST /checkout/place-order` bao gồm cả nhánh thành công và nhánh lỗi/rollback.
* **Xây dựng nháp bộ 5 mẫu Prompt chuẩn hóa** cho các tác vụ đọc hiểu và kiểm thử mã nguồn.

---

## 2. `HieuHV31-BaiTapTuan2_BatBuoc1.docx`

**5 mẫu Prompt** áp dụng trực tiếp vào dự án Mini-Platform. Mỗi mẫu đều được trình bày đầy đủ gồm: *Nội dung Prompt mẫu*, *Ví dụ đầu vào (Input)*, *Kết quả AI nhận được* và *Nhận xét (Tốt / Chưa tốt)*:

1. **Mẫu 1 — Lập bản đồ kiến trúc chức năng:**
   * *Áp dụng:* Chức năng Quản trị & Chuyển trạng thái đơn hàng .
   * *Kết quả:* AI liệt kê đúng bảng 3 cột gồm 6 thành phần có thật trong dự án kèm số dòng cụ thể.
2. **Mẫu 2 — Truy vết luồng thực thi theo thứ tự:**
   * *Áp dụng:* Thao tác khách hàng xác nhận đặt hàng (`POST /checkout/place-order`).
   * *Kết quả:* AI truy vết chính xác chuỗi 7 bước gọi hàm tuần tự, khớp 100% thứ tự bảo vệ và số dòng trong mã nguồn.
3. **Mẫu 3 — Kiểm tra giả định & rẽ nhánh ngoại lệ:**
   * *Áp dụng:* Tình huống sản phẩm không đủ tồn kho hoặc ngừng bán tại thời điểm đặt hàng.
   * *Kết quả:* AI chỉ rõ 2 lớp rẽ nhánh, trích dẫn nguyên văn code chứng minh trong `Order.php` và phát hiện rủi ro rò rỉ thông báo lỗi SQL thô tại `CheckoutController.php`.
4. **Mẫu 4 — Đối chiếu tài liệu với mã nguồn thật:**
   * *Áp dụng:* Đối chiếu `README.md` và tài liệu kiến trúc với code thật tại `public/index.php`, `CheckoutController.php` và `tests/suites/`.
   * *Kết quả:* Phát hiện chính xác 3 sai lệch thực tế (`samesite => 'Lax'`, 34 test cases thay vì 32, và thiếu validate regex SĐT).
5. **Mẫu 5 — Sinh sơ đồ luồng & kịch bản kiểm thử (Flowchart & Test Cases):**
   * *Áp dụng:* Chức năng Hủy đơn hàng hoàn kho (`POST /admin/orders/cancel`).
   * *Kết quả:* Sinh sơ đồ luồng văn bản gọn gàng (<= 52 ký tự/dòng) và đề xuất 3 ca kiểm thử trọng tâm khớp với bộ test E2E thực tế (`T5.4`, `T5.6`, `T5.7`).

---

## 3. `HieuHV31-BaiTapTuan2_BatBuoc2.docx` 

T**bản sạch sơ đồ luồng chức năng Đặt hàng (`POST /checkout/place-order`)** đã được đối chiếu theo mã nguồn:

* **Quy ước đánh dấu kiểm chứng:** Phân loại rõ từng nút xử lý theo 3 nhãn: `[ĐÃ KIỂM CHỨNG - CODE]`, `[ĐÃ KIỂM CHỨNG - TÀI LIỆU]` và `[SAI LỆCH — ĐÃ SỬA]`.
* **Sơ đồ luồng dạng hình ảnh & dạng văn bản:**
  * Trình bày trực quan toàn bộ luồng từ trình duyệt (`step3_review.php`, `app.js`) đến Front Controller, 4 lớp bảo vệ tại `CheckoutController::placeOrder()`, giao dịch PDO Transaction (`ksort`, `SELECT ... FOR UPDATE`, trừ kho 2 lớp, ghi log, `commit`/`rollBack`) và phản hồi cuối cùng.
  * Gắn nhãn kiểm chứng và ghi chú sửa sai lệch trực tiếp lên từng khối trong sơ đồ.
* **Bảng đánh dấu chi tiết các điểm kiểm chứng:**
  * Liệt kê 12 hạng mục đối chiếu cụ thể kèm đường dẫn tệp và số dòng chính xác cho cả luồng đặt hàng và bộ test tự động.
* **Trích dẫn mã nguồn đối chứng trọng yếu:**
  * Trích nguyên văn 3 đoạn code cốt lõi làm bằng chứng từ `app/Controllers/CheckoutController.php` (dòng 149–183) và `app/Models/Order.php` (dòng 44–75, 134–168).