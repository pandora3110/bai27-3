# 📸 Dự án Kochi Lens - Website Thiết bị Ngành ảnh

Hệ thống thương mại điện tử chuyên biệt cho thiết bị nhiếp ảnh, tích hợp quản lý kho (PIM) và xử lý đơn hàng (OMS) thời gian thực.

---

## 📋 Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) - Chức năng [2.1] Quản lý Sản phẩm (PIM)

### 1. Mô hình hóa quy trình (Business Flow)

#### 1.1. Sơ đồ Use Case
Xác định các tác nhân chính tương tác với hệ thống Quản lý thông tin sản phẩm:
* **Admin:** Quản lý danh mục, cấu hình biến thể sản phẩm và thiết lập giá.
* **Warehouse Staff (Nhân viên kho):** Cập nhật số lượng tồn kho, kiểm kê hàng hóa.
* **Customer (Khách hàng):** Xem thông tin, chọn biến thể dựa trên nhu cầu (màu sắc, ngàm, tiêu cự).

#### 1.2. Sơ đồ Activity (Luồng đặt hàng & Cập nhật kho)
Mô tả quy trình từ lúc khách hàng chọn sản phẩm đến khi dữ liệu kho được cập nhật:
1.  **Chọn biến thể:** Khách hàng chọn cấu hình sản phẩm cụ thể.
2.  **Kiểm tra tồn kho:** Hệ thống truy vấn Database theo SKU tương ứng.
3.  **Thanh toán:** Tích hợp cổng thanh toán VNPay/Momo.
4.  **Cập nhật dữ liệu:** Sau khi thanh toán thành công, số lượng tồn kho (`stock_quantity`) tự động giảm theo thời gian thực.

---

### 2. Đặc tả chức năng (Functional Requirements)

Hệ thống được thiết kế dựa trên các User Story thực tế:

| ID | Vai trò | Mong muốn (User Story) | Mục đích |
|:---|:---|:---|:---|
| US01 | **Admin** | Tạo các nhóm thuộc tính linh hoạt (màu sắc, ngàm ống kính). | Quản lý hàng nghìn mã hàng một cách khoa học. |
| US02 | **Admin** | Thiết lập mã SKU riêng biệt cho từng biến thể. | Tránh nhầm lẫn trong khâu đóng gói và kế toán. |
| US03 | **Warehouse** | Nhận thông báo khi tồn kho xuống mức tối thiểu. | Chủ động trong việc nhập hàng (Restock). |
| US04 | **Customer** | Xem trạng thái còn hàng/hết hàng theo thời gian thực. | Tăng trải nghiệm mua sắm và độ tin cậy. |

---

### 3. Đặc tả dữ liệu (Data Schema)

Cấu trúc cơ sở dữ liệu được thiết kế để phục vụ việc đổ dữ liệu về BackEnd cho bộ phận kho và kế toán.

#### 3.1. Đối tác (Partner)
* `name`: Tên khách hàng hoặc tên doanh nghiệp.
* `tax_code`: Mã số thuế (Bắt buộc với khách hàng B2B).
* `shipping_address`: Địa chỉ giao hàng chính xác.

#### 3.2. Sản phẩm & Biến thể (Product & Variant)
* `sku`: Mã định danh duy nhất (Unique ID).
* `barcode`: Mã vạch phục vụ quét kho vật lý.
* `sale_price`: Giá bán niêm yết.
* `vat_rate`: Thuế suất (8% hoặc 10%).
* `stock_quantity`: Số lượng tồn kho hiện tại.

#### 3.3. Đơn hàng (Order)
* `order_number`: Số đơn hàng (VD: KL-2026-001).
* `status`: Trạng thái luồng đơn hàng (`Draft`, `Confirmed`, `Cancelled`).
* `payment_method`: Hình thức thanh toán (VNPay/Momo/COD).

---

## 🛠 Công nghệ sử dụng
* **Framework:** Laravel (PHP)
* **Database:** MySQL / PostgreSQL
* **Payment Gateway:** VNPay & MoMo API .