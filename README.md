# [BE-105] DevOps - Buổi 14: Tạo Dashboard với Grafana

## Bài 4: Vận dụng chuyên sâu - "Bảng điều khiển động (Variables)"

### 1. Mục tiêu bài tập
- Tạo biến (**Variable**) trong Grafana để tái sử dụng một Dashboard duy nhất cho nhiều máy chủ.
- Tạo menu thả xuống (**Dropdown**) ở đầu Dashboard giúp chuyển đổi nhanh dữ liệu giám sát giữa các server (`app-server-1`, `db-server-1`, `cache-server-1`).

---

### 2. Bối cảnh nghiệp vụ
Hệ thống mở rộng gồm 3 máy chủ chạy **Node Exporter**:
- `app-server-1`
- `db-server-1`
- `cache-server-1`

Thay vì tạo 3 Dashboard riêng lẻ gây khó khăn cho việc vận hành và bảo trì, ta sử dụng **Grafana Variables** (`$instance`) để lọc động toàn bộ biểu đồ trên cùng một Dashboard.

---

### 3. Hướng dẫn tạo biến `$instance` loại `Query` trong Grafana

1. Mở Dashboard giám sát hệ thống trên Grafana.
2. Nhấn vào biểu tượng **Dashboard settings** (hình bánh răng ở góc trên bên phải màn hình).
3. Ở thanh menu bên trái, chọn mục **Variables** -> nhấn **Add variable** (hoặc **New variable**).
4. Cấu hình các thông số cho biến như sau:
   - **General:**
     - **Name:** `instance` *(tên biến để gọi trong PromQL dưới dạng `$instance`)*
     - **Type:** `Query`
     - **Label:** `Server / Instance` *(tùy chọn hiển thị trên thanh công cụ)*
   - **Query options:**
     - **Data source:** Chọn `Prometheus`
     - **Query type:** `Label values` (hoặc nhập trực tiếp biểu thức PromQL tùy phiên bản Grafana)
     - **Query:**
       ```promql
       label_values(node_uname_info, instance)
       ```
       *(Hoặc lọc theo job cụ thể nếu cần: `label_values(node_uname_info{job="node_exporter"}, instance)`)*
   - **Selection options:**
     - **Multi-value:** Tắt (hoặc bật nếu muốn xem đồng thời nhiều server).
     - **Include All option:** Bật nếu muốn thêm tùy chọn `All` để xem tổng hợp.
5. Kiểm tra mục **Preview of values** phía dưới để đảm bảo Grafana đã lấy được danh sách các máy chủ (`app-server-1`, `db-server-1`, `cache-server-1` hoặc các địa chỉ `IP:9100` tương ứng).
6. Nhấn **Apply**, sau đó nhấn **Save dashboard** ở góc trên bên phải để lưu cấu hình.

---

### 4. Câu truy vấn PromQL lấy danh sách máy chủ Node Exporter

Để lấy danh sách tất cả giá trị của nhãn `instance` từ các máy chủ đang chạy Node Exporter, sử dụng hàm `label_values()` trên metric đặc trưng của Node Exporter như `node_uname_info` (hoặc `up{job="node_exporter"}`):

```promql
label_values(node_uname_info, instance)
```

**Giải thích:**
- `node_uname_info`: Metric luôn tồn tại trên mọi máy chủ cài đặt Node Exporter (chứa thông tin hệ điều hành, hostname).
- `instance`: Tên label định danh từng máy chủ trong Prometheus.

---

### 5. Cập nhật biểu đồ RAM sử dụng biến `$instance` (Xử lý phần bẫy)

#### Vấn đề (Query viết cứng - Hardcoded)
Ban đầu, biểu đồ đồ thị RAM đang cố định vào một máy chủ duy nhất:
```promql
node_memory_MemFree_bytes{instance="192.168.1.10:9100"}
```
Khi chọn server khác trên menu thả xuống, biểu đồ này không thay đổi dữ liệu vì giá trị `instance` bị viết cứng.

#### Giải pháp (Thay thế bằng biến động `$instance`)
1. Vào chế độ **Edit** của panel biểu đồ RAM.
2. Thay thế giá trị IP:port viết cứng bằng biến `$instance`:

```promql
node_memory_MemFree_bytes{instance="$instance"}
```

> **Lưu ý mở rộng:** Nếu bật tùy chọn **Multi-value** hoặc **Include All option** cho biến `$instance`, nên sử dụng toán tử so khớp regex `=~` để tránh lỗi truy vấn khi chọn nhiều giá trị:
> ```promql
> node_memory_MemFree_bytes{instance=~"$instance"}
> ```

---

### 6. Kiểm thử & Kết quả đạt được
- Trên thanh điều khiển phía trên Dashboard xuất hiện dropdown **Server / Instance** chứa danh sách các máy chủ (`app-server-1`, `db-server-1`, `cache-server-1`).
- Khi chuyển đổi lựa chọn giữa các server trên dropdown, biểu đồ **RAM (`node_memory_MemFree_bytes`)** tự động cập nhật dữ liệu tương ứng với máy chủ được chọn mà không cần chuyển sang Dashboard khác.

---

### 7. Cấu trúc thư mục nộp bài (Gợi ý)
```text
.
├── README.md                  # Tài liệu giải thích và hướng dẫn cấu hình bài tập
└── screenshots/               # (Tùy chọn) Ảnh chụp màn hình cấu hình Variable & Dashboard hoạt động
    ├── 01-variable-config.png
    └── 02-dashboard-ram.png
```
