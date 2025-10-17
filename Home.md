# 📝 Task Management System

Hệ thống quản lý công việc đơn giản sử dụng **Laravel** và **Tailwind CSS**, hỗ trợ quản lý công việc, xem lịch trình và theo dõi trạng thái công việc một cách trực quan.

## 🚀 Tính năng chính

- 👋 **Quản lý công việc:** Tạo, sửa, xóa công việc với mô tả, ngày hết hạn và trạng thái.
- 🎨 **Giao diện trực quan:** Hiển thị danh sách công việc với màu sắc phân biệt theo trạng thái.
- 📅 **Trang Lịch:** Hiển thị công việc trên lịch FullCalendar, giúp dễ dàng theo dõi.
- 📊 **Dashboard:** Thống kê nhanh số lượng công việc theo trạng thái.
- 🔍 **Tìm kiếm & Lọc:** Hỗ trợ tìm kiếm theo tên công việc và lọc theo trạng thái.
- 🔒 **Xác thực người dùng:** Sử dụng Laravel Breeze để xử lý đăng nhập & đăng ký.

---

## 🛠️ Cài đặt

### 1️⃣ Yêu cầu hệ thống

- PHP `>= 8.1`
- Composer
- Node.js & npm
- MySQL hoặc SQLite

### 2️⃣ Clone repository
```sh
git clone https://github.com/Hieuab1308/TaskManagement.git
cd task-management
```

### 3️⃣ Cài đặt dependencies
```sh
composer install
npm install
```

### 4️⃣ Cấu hình môi trường
```sh
cp .env.example .env
php artisan key:generate
```
**Cập nhật thông tin kết nối database trong `.env`**  
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 5️⃣ Chạy migration & seed dữ liệu
```sh
php artisan migrate --seed
```

### 6️⃣ Build frontend & khởi chạy server
```sh
npm run build
npm run dev
php artisan serve
```
Mở trình duyệt và truy cập: [http://127.0.0.1:8000](http://127.0.0.1:8000)

---

## 🎨 Hướng dẫn sử dụng

### **1. Đăng nhập**
- Đăng ký tài khoản nếu chưa có.
- Đăng nhập để bắt đầu sử dụng hệ thống.

### **2. Quản lý công việc**
- Nhấn **"Thêm công việc"** để tạo task mới.
- Nhấn **"Sửa"** để chỉnh sửa task.
- Nhấn **"Xóa"** để xóa task.

### **3. Sử dụng lịch**
- Vào mục **"Lịch"** để xem công việc theo ngày.
- Nhấn vào sự kiện trên lịch để xem chi tiết.

### **4. Dashboard**
- Xem thống kê số lượng công việc theo trạng thái.

---

## ⚙️ Cấu trúc thư mục chính
```
💚 task-management
🗂️ app/Http/Controllers      # Controllers xử lý logic
🗂️ app/Models                # Mô hình dữ liệu (Eloquent)
🗂️ database/migrations       # Các file migration database
🗂️ resources/views           # Blade templates
🗂️ public                    # Assets (CSS, JS, images)
🗂️ routes                    # Định tuyến Laravel
🗂️ resources/js              # Mã nguồn frontend (Vue/Tailwind)
📂 .env                      # Cấu hình môi trường
```

# Sprint Review
* Review user stories of Day one
## User Story 1: PHP Syntax

Trong PHP, cú pháp được sử dụng để khai báo biến, thực hiện các phép toán, và điều khiển luồng thực thi của mã. Ví dụ dưới đây mô tả cách khai báo một biến, kiểm tra điều kiện và in kết quả:

### Ví Dụ:
```php
public function index(){
    $dung = "Say hello ";
    echo $dung; // In ra thông điệp "Say hello"

    $tuoi = 13; // Khai báo biến tuổi

    // Kiểm tra điều kiện nếu tuổi lớn hơn 18
    if($tuoi > 18){
        echo " tuoi du tuoi"; // In ra nếu tuổi lớn hơn 18
    }
    else{
        echo " chua du tuoi"; // In ra nếu tuổi nhỏ hơn hoặc bằng 18
    }

    return view('testView'); // Trả về view
}
```
![php Syntax](https://github.com/Hieuab1308/web/blob/main/image/test.png)
## User Story 2: php programming Control
### 1. Nó là gì trong Cousera PHP
- Control (Control Structures) trong PHP là các câu lệnh điều khiển luồng chương trình.
- Bao gồm:
 - Cấu trúc điều kiện: if, else, elseif, switch.
 - Cấu trúc lặp: for, while, do...while, foreach.
- Đây là nền tảng quan trọng để quyết định chạy lệnh nào, bao nhiêu lần, tuỳ theo điều kiện.
### 2. Code cụ thể
``` php
<?php
$age = 20;

// If - else
if ($age >= 18) {
    echo "Bạn đã đủ tuổi trưởng thành.";
} else {
    echo "Bạn chưa đủ tuổi.";
}

// Vòng lặp for
echo "<br>Số từ 1 đến 5: ";
for ($i = 1; $i <= 5; $i++) {
    echo $i . " ";
}

// Foreach
$colors = ["Đỏ", "Xanh", "Vàng"];
echo "<br>Màu sắc: ";
foreach ($colors as $color) {
    echo $color . " ";
}
?>
```
### 3. Kết quả chạy
``` css
Bạn đã đủ tuổi trưởng thành.
Số từ 1 đến 5: 1 2 3 4 5 
Màu sắc: Đỏ Xanh Vàng
```
## User Story 3: Method
### 1. Nó là gì trong Cousera?
- Method trong PHP là hàm (function) bên trong class.
- Dùng để thực hiện hành động cụ thể, có thể nhận tham số và trả về kết quả. 
- Trong OOP PHP, method giúp đóng gói logic liên quan đến một đối tượng.
### 2. Code cụ thể
``` php
<?php
class Calculator {
    // Method cộng
    public function add($a, $b) {
        return $a + $b;
    }

    // Method trừ
    public function subtract($a, $b) {
        return $a - $b;
    }
}

$calc = new Calculator();
echo "5 + 3 = " . $calc->add(5, 3);
echo "<br>5 - 3 = " . $calc->subtract(5, 3);
?>
```
### 3. Kết quả
``` css
5 + 3 = 8
5 - 3 = 2
```
## User Story 4: php in web devolopment
### 1. Nó là gì trong Cousera?
- PHP (Hypertext Preprocessor) là ngôn ngữ kịch bản chạy phía server.
- Được dùng rộng rãi để phát triển web động (Dynamic Web).
- Trong Coursera, PHP được giới thiệu như công cụ để:
  - Xử lý form.
  - Làm việc với cơ sở dữ liệu (MySQL).
  - Quản lý session, cookie.
  - Kết hợp với HTML, CSS, JS để làm website hoàn chỉnh.
### 2. Code cụ thể
``` php
<!-- form.html -->
<form action="welcome.php" method="post">
  Tên: <input type="text" name="name">
  <input type="submit">
</form>
```
### 3. Kết quả
```
Xin chào, Hiếu
```
# Sprint Review
* Review user stories of Day two
## User Story 5: Route
### 1. Route là gì?

Trong Backend development, **Route** được hiểu là "tuyến đường" ánh xạ từ URL mà người dùng truy cập đến **logic xử lý** trong ứng dụng.  

- Route thường được định nghĩa là "con đường" (địa chỉ URL) để người dùng truy cập vào một chức năng hoặc tài nguyên cụ thể trong ứng dụng web.
- Khi người dùng gõ vào URL hoặc bấm một liên kết, Route sẽ ánh xạ (map) URL đó đến một controller hoặc hàm xử lý tương ứng trong backend.
- Trong PHP (Laravel), Route là một phần quan trọng để kết nối request từ client → logic xử lý → trả response. 

---

### 2. Code Route của project

Đây là đoạn code sử dụng trong hệ thống **xác thực người dùng**:

```php
<?php

use App\Http\Controllers\Auth\AuthenticatedSessionController;
use App\Http\Controllers\Auth\ConfirmablePasswordController;
use App\Http\Controllers\Auth\EmailVerificationNotificationController;
use App\Http\Controllers\Auth\EmailVerificationPromptController;
use App\Http\Controllers\Auth\NewPasswordController;
use App\Http\Controllers\Auth\PasswordController;
use App\Http\Controllers\Auth\PasswordResetLinkController;
use App\Http\Controllers\Auth\RegisteredUserController;
use App\Http\Controllers\Auth\VerifyEmailController;
use Illuminate\Support\Facades\Route;

// Nhóm route cho khách (chưa đăng nhập)
Route::middleware('guest')->group(function () {
    Route::get('register', [RegisteredUserController::class, 'create'])->name('register');
    Route::post('register', [RegisteredUserController::class, 'store']);

    Route::get('login', [AuthenticatedSessionController::class, 'create'])->name('login');
    Route::post('login', [AuthenticatedSessionController::class, 'store']);

    Route::get('forgot-password', [PasswordResetLinkController::class, 'create'])->name('password.request');
    Route::post('forgot-password', [PasswordResetLinkController::class, 'store'])->name('password.email');

    Route::get('reset-password/{token}', [NewPasswordController::class, 'create'])->name('password.reset');
    Route::post('reset-password', [NewPasswordController::class, 'store'])->name('password.store');
});

// Nhóm route cho người đã đăng nhập
Route::middleware('auth')->group(function () {
    Route::get('verify-email', EmailVerificationPromptController::class)->name('verification.notice');
    Route::get('verify-email/{id}/{hash}', VerifyEmailController::class)
        ->middleware(['signed', 'throttle:6,1'])
        ->name('verification.verify');

    Route::post('email/verification-notification', [EmailVerificationNotificationController::class, 'store'])
        ->middleware('throttle:6,1')
        ->name('verification.send');

    Route::get('confirm-password', [ConfirmablePasswordController::class, 'show'])->name('password.confirm');
    Route::post('confirm-password', [ConfirmablePasswordController::class, 'store']);

    Route::put('password', [PasswordController::class, 'update'])->name('password.update');

    Route::post('logout', [AuthenticatedSessionController::class, 'destroy'])->name('logout');
});
```
#### Giải thích 
- Nhóm guest: chỉ cho phép khi chưa đăng nhập. Bao gồm register, login, forgot-password, reset-password
- Nhóm auth: chỉ cho phép khi đã đăng nhập. Bao gồm verify-email, confirm-password, update password, logout
- Middleware:
   - auth: kiểm tra người dùng đã đăng nhập.
   - guest: kiểm tra người dùng chưa đăng nhập.
   - throttle:6,1: giới hạn số request (tối đa 6 lần/phút).
   - signed: đảm bảo link xác thực email hợp lệ.
### 3. Một số câu hỏi thường gặp
- Nhóm Route::middleware('guest') dùng để làm gì?
> Dùng để gom các route chỉ cho phép người chưa đăng nhập (ví dụ: login, register, forgot password).
- Nhóm Route::middleware('auth') có ý nghĩa gì?
> Dùng để gom các route yêu cầu người dùng đã đăng nhập (ví dụ: verify email, đổi mật khẩu, logout).
- Route verify-email/{id}/{hash} có middleware signed và throttle để làm gì?
> signed: đảm bảo đường dẫn chứa chữ ký hợp lệ, chống sửa URL.<br>
> throttle:6,1: giới hạn tối đa 6 request trong 1 phút để chống spam.
- Route password.reset và password.store khác nhau thế nào?
> password.reset (GET): hiển thị form nhập mật khẩu mới khi có token hợp lệ.<br>
> password.store (POST): xử lý lưu mật khẩu mới vào hệ thống.
## User Story 6: Controllers
### 1. Controllers là gì?
Trong Laravel (PHP/Laravel), Controller là một lớp (class) PHP có nhiệm vụ:
- Đóng vai trò “người trung gian” giữa Route và Model/View.
- Khi người dùng gửi request đến một Route, route đó sẽ gọi Controller để xử lý logic (lấy dữ liệu, kiểm tra điều kiện, gọi model, trả về view hoặc JSON).
- Controller giúp tách biệt logic xử lý khỏi file route → làm code gọn gàng, dễ bảo trì.
Nói ngắn gọn: Route định nghĩa URL → Controller xử lý logic → trả kết quả về cho client.
### 2. Code Controllers trong dự án
Ví dụ trong dự án **quản lý công việc (Task Management)**, ta có một `DashboardController` để thống kê task.

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Task;

class DashboardController extends Controller
{
    public function index()
    {
        $taskCounts = [
            'completed' => Task::where('status', 'Đã hoàn thành')->count(),

            'overdue' => Task::where('deadline', '<', now()->startOfDay()) // Chỉ lấy những task có hạn trước hôm nay
                ->where('status', '!=', 'Đã hoàn thành')
                ->count(),

            'upcoming' => Task::whereBetween('deadline', [now()->startOfDay(), now()->addDays(3)->endOfDay()])
                ->where('status', '!=', 'Đã hoàn thành')
                ->count(),

            'not_due' => Task::where('deadline', '>', now()->addDays(3)->endOfDay()) // Chỉ lấy task có hạn sau 3 ngày nữa
                ->where('status', '!=', 'Đã hoàn thành')
                ->count(),
        ];

        $recentTasks = Task::latest()->take(5)->get();

        return view('tasks.dashboard', compact('taskCounts', 'recentTasks'));
    }
}
```
#### Giải thích:
- DashboardController là controller trong Laravel, chịu trách nhiệm xử lý logic cho trang dashboard (bảng điều khiển).
- Nó tính toán số lượng công việc (task) theo trạng thái, lấy danh sách công việc mới nhất, rồi gửi dữ liệu sang view để hiển thị.
### 3. Câu hỏi thường gặp
- Controller trong Laravel là gì?
> Là class PHP trung gian giữa Route và Model/View, chịu trách nhiệm xử lý logic của ứng dụng.
- Trong code trên, $taskCounts['overdue'] tính như thế nào?
> Đếm số task có deadline trước hôm nay và chưa hoàn thành.
- Ý nghĩa của đoạn code:
``` php
$recentTasks = Task::latest()->take(5)->get();
```
> Lấy 5 task mới nhất trong bảng tasks, sắp xếp theo thời gian tạo (created_at).
- Hàm compact('taskCounts', 'recentTasks') dùng để làm gì?
> Đóng gói các biến $taskCounts và $recentTasks thành mảng để truyền sang view.
- Lợi ích của việc dùng Controller thay vì viết trực tiếp trong Route là gì?
> Controller giúp code gọn gàng, dễ bảo trì, dễ kiểm thử và tái sử dụng.
## User Story 7: Views
### 1. Views là gì?
- Trong Laravel, View là phần giao diện (UI) hiển thị cho người dùng
- View thường được viết bằng Blade Template (.blade.php), cho phép nhúng PHP trực tiếp trong HTML.
- Nó nhận dữ liệu từ Controller, rồi render ra nội dung trình duyệt.
- Khi học về Laravel MVC (Model – View – Controller), View được ví như “màn hình” mà người dùng thấy, còn Model xử lý dữ liệu và Controller làm cầu nối.
### 2. Code cụ thể của Views trong dự án
Ví dụ view để hiển thị Dashboard quản lý công việc:
``` php
<x-app-layout>
    <div class="p-6 space-y-6">

        <!-- Thống kê số lượng công việc -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div class="p-4 bg-green-100 border border-green-400 rounded-lg text-center">
                <h4 class="text-lg font-semibold text-green-700">Đã hoàn thành</h4>
                <p class="text-2xl font-bold">{{ $taskCounts['completed'] }}</p>
            </div>
            <div class="p-4 bg-red-100 border border-red-400 rounded-lg text-center">
                <h4 class="text-lg font-semibold text-red-700">Quá hạn</h4>
                <p class="text-2xl font-bold">{{ $taskCounts['overdue'] }}</p>
            </div>
            <div class="p-4 bg-yellow-100 border border-yellow-400 rounded-lg text-center">
                <h4 class="text-lg font-semibold text-yellow-700">Sắp đến hạn</h4>
                <p class="text-2xl font-bold">{{ $taskCounts['upcoming'] }}</p>
            </div>
            <div class="p-4 bg-blue-100 border border-blue-400 rounded-lg text-center">
                <h4 class="text-lg font-semibold text-blue-700">Chưa đến hạn</h4>
                <p class="text-2xl font-bold">{{ $taskCounts['not_due'] }}</p>
            </div>
        </div>

        <!-- Biểu đồ công việc -->
        <div class="bg-white border border-gray-300 rounded-lg shadow-md p-6">
            <h3 class="text-lg font-semibold mb-4">Thống kê công việc</h3>
            <div class="flex justify-center">
                <div style="width: 300px; height: 300px;">
                    <canvas id="taskChart"></canvas>
                </div>
            </div>
        </div>

        <!-- Danh sách công việc gần đây -->
        <div class="bg-gray-100 border border-gray-300 rounded-lg p-6">
            <h3 class="text-lg font-semibold mb-4">Công việc gần đây</h3>
            <ul>
                @foreach ($recentTasks as $task)
                <li class="py-2 border-b last:border-b-0 flex justify-between">
                    <span class="font-semibold">{{ $task->title }}</span>
                    <span class="{{ $task->status === 'completed' ? 'text-green-600' : ($task->status === 'overdue' ? 'text-red-600' : 'text-gray-600') }}">
                        {{ ucfirst($task->status) }}
                    </span>
                </li>
                @endforeach
            </ul>
        </div>
    </div>

    <!-- Biểu đồ Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script>
        const taskData = @json($taskCounts);
        new Chart(document.getElementById('taskChart'), {
            type: 'pie',
            data: {
                labels: ['Đã hoàn thành', 'Quá hạn', 'Sắp đến hạn', 'Chưa đến hạn'],
                datasets: [{
                    data: [taskData.completed, taskData.overdue, taskData.upcoming, taskData.not_due],
                    backgroundColor: ['#22c55e', '#ef4444', '#eab308', '#3b82f6']
                }]
            }
        });
    </script>
</x-app-layout>
```
#### Giải thích:
View này nhận dữ liệu $taskCounts và $recentTasks từ DashboardController để hiển thị:
- 4 ô thống kê (đã hoàn thành, quá hạn, sắp đến hạn, chưa đến hạn).
- Biểu đồ hình tròn bằng Chart.js.
- Danh sách công việc gần đây.
### 3. Câu hỏi thường gặp
- View trong Laravel dùng để làm gì? 
> Dùng để hiển thị giao diện cho người dùng. Nó nhận dữ liệu từ Controller và render ra HTML.
- File View trong Laravel được lưu ở đâu?
> Trong thư mục resources/views/. Thường có đuôi .blade.php.
- Trong code trên, dữ liệu $taskCounts và $recentTasks lấy từ đâu?
> Được Controller (DashboardController@index) truyền sang bằng lệnh:
``` php
return view('tasks.dashboard', compact('taskCounts', 'recentTasks'));
```
- Tại sao trong View lại có @foreach và {{ }}?
> Vì Laravel dùng Blade Template Engine, hỗ trợ viết vòng lặp (@foreach) và hiển thị biến ({{ $variable }}) trong HTML.

# Sprint Review
* Review user stories of Day Three
## User Story 8: Model
### 1: Model là gì??
- Model (trong PHP/Laravel, hay mô hình MVC) là lớp (class) đại diện cho dữ liệu và logic xử lý dữ liệu.
- Nó gắn liền với một bảng trong database.
- Model cho phép bạn:
 - Thêm dữ liệu vào bảng (insert).
 - Lấy dữ liệu ra (select).
 - Cập nhật dữ liệu (update).
 - Xóa dữ liệu (delete).
### 2: Code mẫu trong dự án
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
### 3 Database là gì?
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
- Khai báo Route:
``` php
Route::resource('tasks', TaskController::Class);
```
- Route trên có mục đích là: Tự động tạo ra nhóm route request tương ứng với CRUD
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