# Sprint Review
* Review user stories of Day Three
## User Story 8: Model
### 1: Model là gì trong Cousera??
- Model (trong PHP/Laravel, hay mô hình MVC) là lớp (class) đại diện cho dữ liệu và logic xử lý dữ liệu.
- Nó gắn liền với một bảng trong database.
- Model cho phép bạn:
 - Thêm dữ liệu vào bảng (insert).
 - Lấy dữ liệu ra (select).
 - Cập nhật dữ liệu (update).
 - Xóa dữ liệu (delete).
### 2: Code mẫu trong dự án
- Khai báo Route:
``` php
Route::resource('tasks', TaskController::Class);
```
- Route trên có mục đích là: Tự động tạo ra nhóm route request tương ứng với CRUD
Đây là code Model trong bảng "Task"
``` php
class Task extends Model
{
    use HasFactory;

    protected $fillable = [
        'title',
        'description',
        'deadline',
        'status',
        'user_id',
        'completed',
    ];
}
```
- Ví dụ một bảng task hoàn chỉnh
``` php
Task::create([
   'title' => 'Học Laravel',
   'description' => 'Xong Coursera',
   'deadline' => '2025-09-20',
   'status' => 'Chưa hoàn thành',
   'user_id' => 1,
   'completed' => false,
]);
```
### 3 Database là gì trong Cousera?
- Database (cơ sở dữ liệu) là nơi lưu trữ thông tin một cách có tổ chức.
- Trong PHP (Laravel), database thường là MySQL, PostgreSQL, SQLite, SQL Server.
- Dữ liệu được lưu trong bảng (tables), mỗi bảng có:
 - Cột (columns): định nghĩa thuộc tính (vd: title, description, user_id).
 - Hàng (rows/records): chứa dữ liệu cụ thể (vd: Học Coursera, user_id=1).
### 4 Code tạo bảng trong dự án
Đây là một ví dụ về tạo bảng trong dự án
``` php
Schema::create('tasks', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('description')->nullable();
    $table->date('deadline')->nullable();
    $table->string('status')->default('Chưa hoàn thành');
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->timestamps();
});
```
### 5: Câu hỏi thường gặp
- Model là gì trong Laravel?
> Model là lớp (class) trong Laravel dùng để làm việc với một bảng trong cơ sở dữ liệu. Mỗi model đại diện cho một bảng, và mỗi đối tượng của model tương ứng với một dòng dữ liệu (record).
- Database là gì?
> Database (cơ sở dữ liệu) là hệ thống lưu trữ và quản lý dữ liệu có tổ chức. Trong Laravel, database thường là MySQL hoặc PostgreSQL, được dùng để lưu thông tin người dùng, sản phẩm, bài viết, task…
- Model liên kết với database như thế nào?
> Laravel dùng Eloquent ORM để ánh xạ model ↔ bảng trong database. Ví dụ, model Task sẽ mặc định làm việc với bảng tasks.
### 6: Ảnh minh họa
![Bảng Task](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-09-12%20071728.png)
![Bảng database](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-09-12%20071813.png)
## User Story 9: ORM
### 1: ORM là gì?
- ORM viết tắt của Object-Relational Mapping (Ánh xạ Đối tượng – Quan hệ).
- Đây là kỹ thuật giúp bạn làm việc với cơ sở dữ liệu bằng đối tượng trong ngôn ngữ lập trình, thay vì phải viết trực tiếp câu lệnh SQL.
- ORM sẽ tự động chuyển đổi dữ liệu giữa database (bảng, cột, hàng) ↔ object (class, thuộc tính, phương thức).

| Lệnh | Chức năng |
|------|-----------|
| `php artisan make:migration create_tasks_table` | Tạo file migration mới |
| `php artisan migrate` | Chạy tất cả migration chưa chạy (tạo bảng) |
| `php artisan migrate:rollback` | Quay lại migration trước đó |
| `php artisan migrate:reset` | Quay lại tất cả migration (xóa bảng) |
| `php artisan migrate:fresh` | Xóa tất cả bảng rồi chạy lại migration |
| `php artisan migrate:fresh --seed` | Xóa bảng, chạy lại migration, sau đó seed dữ liệu |
| `php artisan migrate:refresh` | Rollback hết migration rồi chạy lại |
| `php artisan migrate:refresh --seed` | Rollback + migrate lại + seed dữ liệu |

---

### 2 Code trong dự án
``` php
class Task extends Model
{
    use HasFactory;

    protected $fillable = [
        'title',
        'description',
        'deadline',
        'status',
        'user_id',
        'completed',
    ];
}
```
Giải thích
- class Task extends Model
→ Task là một Eloquent Model, mặc định ánh xạ tới bảng tasks.
- use HasFactory;
→ Cho phép sử dụng factory để tạo dữ liệu giả (fake data) khi test.
- $fillable
→ Khai báo danh sách các cột cho phép mass assignment (gán giá trị hàng loạt).
### 3 Câu hỏi thường gặp
- ORM là gì?
> ORM (Object-Relational Mapping) là kỹ thuật ánh xạ giữa class trong code và bảng trong database, giúp lập trình viên thao tác dữ liệu bằng object thay vì viết SQL thủ công.
- ORM trong Laravel gọi là gì?
> Laravel sử dụng Eloquent ORM. Đây là ORM mặc định giúp kết nối model với database.
### 4: Review
![Bảng database](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-09-12%20071813.png)
## User Story 10: CRUD
### 1: CRUD là gì?
Trong Coursera PHP (và lập trình web nói chung), CRUD là một thuật ngữ rất quan trọng. CRUD là viết tắt của:
- C – Create: Tạo dữ liệu mới (ví dụ: thêm bản ghi mới vào database).
- R – Read: Đọc dữ liệu (ví dụ: hiển thị danh sách người dùng, tìm thông tin từ database).
- U – Update: Cập nhật dữ liệu đã có (ví dụ: sửa thông tin tài khoản).
- D – Delete: Xoá dữ liệu (ví dụ: xoá một bài viết hoặc tài khoản).
### 2: Code trong dự án
- C – Create
``` php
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
- R - Read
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
- U-Update
``` php
public function edit(Task $task)
{
    $this->authorize('update', $task);
    return view('tasks.edit', compact('task'));
}
```
→ Trả về form chỉnh sửa công việc cụ thể.
- Xử lý cập nhật dữ liệu:
``` php
public function update(Request $request, Task $task)
{
    $this->authorize('update', $task);

    $request->validate([
        'title' => 'required|string|max:255',
        'description' => 'nullable|string',
        'deadline' => 'nullable|date',
        'status' => 'nullable|string',
    ]);

    $task->update($request->all());

    return redirect()->route('tasks.index')->with('success', 'Cập nhật công việc thành công!');
}
```
- D-Delete
``` php
public function destroy(Task $task)
{
    $this->authorize('delete', $task);
    $task->delete();

    return redirect()->route('tasks.index')->with('success', 'Xóa công việc thành công!');
}
```
### 3: Câu hỏi thường gặp
- CRUD là gì?
> CRUD là viết tắt của Create – Read – Update – Delete, 4 thao tác cơ bản khi làm việc với cơ sở dữ liệu.
- Trong Laravel, thao tác Create thường nằm trong hàm nào của Controller?
> Trong Laravel, Create thường được thực hiện bởi 2 hàm:
> - create() → hiển thị form tạo mới.
> - store() → xử lý dữ liệu từ form và thêm bản ghi mới vào DB.
- Thao tác Delete trong Laravel thực hiện ở đâu?
> Xoá bản ghi thường viết trong hàm destroy($id) của Controller, dùng $model->delete().
### 4: Ảnh minh Họa
![Sửa](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-09-12%20073728.png)
![Xóa](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-09-12%20073741.png)
![Thêm](https://github.com/Hieuab1308/TaskManagement/blob/main/image/Screenshot%202025-09-12%20073756.png)