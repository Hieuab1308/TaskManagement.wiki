# 👥 Task Assignment - Task Management System

Hệ thống quản lý công việc sử dụng **Laravel** (Backend) và **Tailwind CSS** (Frontend).

---

## 👨‍💻 Thành viên

| Họ và tên           | Vai trò chung                  | Liên hệ                    |
|---------------------|--------------------------------|----------------------------|
| Nguyễn Danh Hiếu    | Fullstack Developer ⚙️🎨      |                            |
| Mạc Đức Dũng        | Fullstack Developer ⚙️🎨      |                            |

---

## ⚙️ Phân chia theo module chức năng

### 🔹 **1. Authentication & User Management**
**Người phụ trách chính:** Nguyễn Danh Hiếu  
**Hỗ trợ:** Mạc Đức Dũng  

**Backend (Laravel):**
- Cấu hình Laravel Breeze (đăng nhập, đăng ký, quên mật khẩu)
- Middleware bảo vệ route, phân quyền user (nếu có)
- Model & migration cho `users`  

**Frontend (Tailwind / Blade / Vue):**
- Trang login / register / profile  
- Thông báo lỗi & xác thực form  

---

### 🔹 **2. Task CRUD (Tạo – Xem – Sửa – Xóa công việc)**
**Người phụ trách chính:** Mạc Đức Dũng  
**Hỗ trợ:** Nguyễn Danh Hiếu  

**Backend:**
- `TaskController` – CRUD  
- Validation request & logic cập nhật trạng thái  

**Frontend:**
- Trang danh sách công việc (`tasks/index.blade.php`)  
- Form tạo/sửa công việc (`tasks/create.blade.php`, `tasks/edit.blade.php`)  
- Giao diện responsive và màu trạng thái (Pending, In Progress, Done)  

---

### 🔹 **3. Dashboard & Thống kê**
**Người phụ trách chính:** Nguyễn Danh Hiếu  
**Hỗ trợ:** Mạc Đức Dũng  

**Backend:**
- `DashboardController` – tính tổng số công việc theo trạng thái  
- API trả dữ liệu cho biểu đồ  

**Frontend:**
- Trang Dashboard (biểu đồ tròn, thanh, tổng quan số lượng công việc)  
- Hiển thị dữ liệu từ API backend  

---

### 🔹 **4. Calendar (Lịch công việc)**
**Người phụ trách chính:** Mạc Đức Dũng  
**Hỗ trợ:** Nguyễn Danh Hiếu  

**Backend:**
- API trả danh sách công việc theo ngày  

**Frontend:**
- Tích hợp **FullCalendar.js**  
- Hiển thị event, click vào event để xem chi tiết  
- Modal chi tiết công việc  

---

### 🔹 **5. Search & Filter**
**Người phụ trách chính:** Nguyễn Danh Hiếu  
**Hỗ trợ:** Mạc Đức Dũng  

**Backend:**
- API lọc theo trạng thái, từ khóa  
- Query builder nâng cao  

**Frontend:**
- Ô tìm kiếm và dropdown trạng thái  
- Cập nhật danh sách task theo kết quả lọc  

---

### 🔹 **6. UI/UX & Hiệu ứng**
**Người phụ trách chính:** Mạc Đức Dũng  
**Hỗ trợ:** Nguyễn Danh Hiếu  

- Cải thiện bố cục trang, thêm loading spinner, animation nhỏ  
- Hiển thị thông báo (success/error) bằng alert hoặc toast  
- Responsive toàn bộ ứng dụng  

---

## 📅 Tiến độ thực hiện

| Tuần | Công việc chính                              | Người phụ trách        |
|------|----------------------------------------------|------------------------|
| Tuần 1 | Thiết lập dự án, cấu hình Laravel & Breeze | Hiếu & Dũng            |
| Tuần 2 | Module Auth + CRUD Task cơ bản             | Hiếu & Dũng            |
| Tuần 3 | Dashboard & Lịch FullCalendar              | Dũng (FE) – Hiếu (API) |
| Tuần 4 | Hoàn thiện Search/Filter + UI cải thiện    | Hiếu & Dũng            |
| Tuần 5 | Kiểm thử, sửa lỗi,                         | Hiếu & Dũng            |
| Tuần 6 | Viết tài liệu                              | Hiếu & Dũng            |



