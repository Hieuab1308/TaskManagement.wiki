# Sprint Review
* Review user stories of Day Four
## User story 14: Restful API (get)
### 1: Miêu tả
API GET dùng để lấy dữ liệu từ server. Đây là loại API phổ biến nhất trong các ứng dụng web/mobile, cho phép client truy xuất thông tin mà không làm thay đổi dữ liệu trên server.
- Mục đích:
   - Cung cấp dữ liệu cho client hiển thị.
   - Hỗ trợ lọc, phân trang, và tìm kiếm.
   - Giúp giảm tải cho client bằng cách chỉ gửi dữ liệu cần thiết.
- Kịch bản sử dụng:
   - GET /api/tasks
### 2: Code
- code API get trong phần controller
``` php
 public function index(Request $request)
    {
        $search = $request->input('search');

        $tasks = Task::query()
            ->when($search, function ($query, $search) {
                $query->where('title', 'like', "%{$search}%")
                    ->orWhere('description', 'like', "%{$search}%")
                    ->orWhere('status', 'like', "%{$search}%");
            })
            ->get();

        return view('tasks.index', compact('tasks'));
    }
```
- code gọi api get thêm vào route
``` php
Route::middleware(['auth'])->group(function () {
    Route::resource('tasks', TaskController::class);
    Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');
    Route::get('/calendar', [CalendarController::class, 'index'])->name('calendar');
```
### 3: Demo
- khi chạy trên máy gọi "/dashboard" chạy ra sản phẩm

![alt](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-10-10%20073550.png)
- khi test trên postman thì ta thấy nó trả về 200 ok nhưng do vấn đề đăng nhập lên không thể in ra các dữ liệu đã thêm

![alt](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-10-10%20073708.png)
## User story 15: Restful API (post)
### 1: Miêu tả
API POST dùng để tạo mới dữ liệu trên server. Đây là phương thức cần thiết cho các hành động như đăng ký, tạo đơn hàng, thêm sản phẩm, hay gửi thông tin từ client lên server.
Mục đích:
- Cho phép client tạo bản ghi mới trong hệ thống.
- Đảm bảo dữ liệu được validate trước khi lưu.
- Trả về thông tin bản ghi vừa tạo để client hiển thị hoặc sử dụng tiếp
### 2: Code
- code phần post với chức năng là thêm nhiêm vụ
``` php
public function store(Request $request)
    {
        $request->validate([
            'title' => 'required|string|max:255',
            'description' => 'nullable|string',
            'deadline' => 'nullable|date',
            'status' => 'nullable|string',
        ]);

        Task::create([
            'title' => $request->title,
            'description' => $request->description,
            'deadline' => $request->deadline,
            'status' => $request->status ?? 'Chưa hoàn thành',
            'user_id' => Auth::id(),
        ]);

        return redirect()->route('tasks.index')->with('success', 'Thêm công việc thành công!');
    }
```
### 3: Demo
- khi chạy tasks/create thì ta sẽ ra môt giao diện để nhập thông tin

![alt](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-10-10%20081137.png)