# Ghi chú bàn giao dữ liệu – Đề tài 1: Phân tích dữ liệu bán hàng

Dữ liệu: Olist Brazilian E-Commerce (09/2016 – 10/2018). Đã làm sạch và ghép bởi nhóm dữ liệu. Chi tiết từng bước xem notebook `notebook_xu_ly_du_lieu.ipynb` và `docs/tu_dien_du_lieu.xlsx`.

## 1. Nên dùng bảng nào cho yêu cầu nào?

| Yêu cầu của đề tài | Bảng nên dùng | Gợi ý cách tính |
|---|---|---|
| Doanh thu theo **sản phẩm / danh mục** | `master_order_items.csv` | `groupby('product_category_name_english')['price'].sum()` (lọc `is_valid_sale == True`) |
| Doanh thu theo **khu vực** | `master_order_items.csv` | `groupby('customer_state')` hoặc `customer_region` (khu vực khách); `seller_state` (khu vực cửa hàng) |
| Doanh thu theo **thời gian**, xu hướng theo **tháng** | `master_order_items.csv` | `groupby('purchase_year_month')['price'].sum()` |
| Sản phẩm / người bán có **doanh thu cao nhất** | `master_order_items.csv` | `groupby('product_id')` hoặc `groupby('seller_id')` |
| Số đơn, giá trị đơn trung bình, thanh toán, đánh giá, giao hàng | `master_orders.csv` | `items_revenue`, `gmv`, `payment_total`, `review_score`, `delivery_days`, `is_late` |
| Khách hàng mua lại | `master_orders.csv` | đếm đơn theo `customer_unique_id` |

## 2. Quy ước

- Tiền tệ: **BRL** (real Brazil). **Doanh thu hàng hóa = `price`**; **GMV = `price` + `freight_value`**.
- Mặc định tính doanh thu trên các đơn `is_valid_sale == True` (loại đơn `canceled` và `unavailable`): **13,494,401 BRL**.
  Nếu muốn chặt hơn, chỉ lấy `order_status == 'delivered'`: 13,221,498 BRL. **Nhóm cần chọn một cách và ghi rõ trong báo cáo.**
- Số đơn: `nunique(order_id)`; số khách hàng thật: `nunique(customer_unique_id)` (96,096 khách).

## 3. Những điểm dễ sai cần tránh

1. **`customer_id` không phải mã khách hàng thật** – mỗi đơn có một `customer_id` riêng. Muốn đếm khách hàng/khách mua lại phải dùng `customer_unique_id`.
2. **Mức dòng khác nhau:** `master_order_items` là 1 dòng/sản phẩm trong đơn, `master_orders` là 1 dòng/đơn. **Không cộng `payment_total` hay đếm đánh giá trên `master_order_items`** (một đơn nhiều sản phẩm sẽ bị cộng lặp); dùng `master_orders`.
3. **Độ phủ thời gian không đều:** 2016 rất thưa, không có đơn nào tháng 11/2016, tháng 09–10/2018 gần như trống. Khi vẽ xu hướng theo tháng nên giới hạn **2017-01 → 2018-08** (hoặc ghi chú rõ trên biểu đồ).
4. **Không có dữ liệu lợi nhuận:** bộ Olist không có giá vốn/chi phí. Đề xuất: (a) dùng doanh thu cùng các chỉ số hiệu quả có sẵn (giá trị đơn trung bình, điểm đánh giá, tỷ lệ giao trễ, tỷ lệ hủy) để "đánh giá hiệu quả kinh doanh"; (b) nếu bắt buộc phải có "lợi nhuận", tự đặt giả định (ví dụ biên lợi nhuận x% trên `price`) và ghi rõ đó là **giả định**, không phải số liệu thật.
5. **775 đơn không có sản phẩm** (chủ yếu `unavailable`/`canceled`) → có trong `master_orders` với `n_items = 0`, không có trong `master_order_items`.
6. **Danh mục `unknown`** gồm các sản phẩm gốc thiếu danh mục (610 sản phẩm) – nên nêu riêng hoặc loại khỏi biểu đồ top danh mục.
7. **Giá trị thiếu còn lại là có chủ đích** (ngày giao của đơn chưa giao, bình luận trống…) – xem sheet "Nhật ký xử lý".
8. **Đọc lại CSV mất kiểu dữ liệu:** cần `parse_dates` và đọc mã zip dạng chuỗi (xem bên dưới).

## 4. Đọc nhanh dữ liệu

```python
import pandas as pd
mi = pd.read_csv('data/processed/master_order_items.csv',
                 parse_dates=['order_purchase_timestamp', 'shipping_limit_date',
                              'order_delivered_customer_date', 'order_estimated_delivery_date'])
mo = pd.read_csv('data/processed/master_orders.csv',
                 parse_dates=['order_purchase_timestamp', 'order_approved_at', 'order_delivered_carrier_date',
                              'order_delivered_customer_date', 'order_estimated_delivery_date'],
                 dtype={'customer_zip_code_prefix': str})
mi = mi[mi.is_valid_sale]                                   # chỉ tính đơn hợp lệ
doanh_thu_thang = mi.groupby('purchase_year_month')['price'].sum()
```

## 5. Quy mô sau xử lý

- `master_order_items`: 112,650 dòng × 40 cột
- `master_orders`: 99,441 đơn (98,207 đơn hợp lệ) × 36 cột
- Danh sách đầy đủ các file và từ điển cột: `docs/tu_dien_du_lieu.xlsx`
