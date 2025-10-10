# Sprint Review
* Review user stories of Day Four
## User story 14: Restful API (get)
### 1: Miêu tả
Mục tiêu của API GET là lấy dữ liệu từ server. API này sẽ nhận các tham số nếu cần, truy vấn cơ sở dữ liệu hoặc dịch vụ, và trả về dữ liệu ở định dạng JSON.
- Một số miêu tả trong dự án:
 - Lấy danh sách tất cả task hoặc tìm kiếm task theo từ khóa.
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
- khi chạy trên máy gọi http://127.0.0.1:8000/dashboard chạy ra sản phẩm
![alt](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-10-10%20073550.png)
- khi test trên postman thì ta thấy nó trả về 200 ok nhưng do vấn đề đăng nhập lên không thể in ra các dữ liệu đã thêm
![alt](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-10-10%20073708.png)
## User story 15: Restful API (post)
### 1: Miêu tả
### 2: Code
### 3: Demo