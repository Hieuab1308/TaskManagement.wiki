# Sprint Review
* Review user stories of Day two
## User Story 5: Route
### 1. Route là gì trong Coursera?

Trong các khóa học web development trên **Coursera**, **Route** được hiểu là "tuyến đường" ánh xạ từ URL mà người dùng truy cập đến **logic xử lý** trong ứng dụng.  

- Trong Coursera (hoặc các khóa học về web dev), Route thường được định nghĩa là "con đường" (địa chỉ URL) để người dùng truy cập vào một chức năng hoặc tài nguyên cụ thể trong ứng dụng web.
- Khi người dùng gõ vào URL hoặc bấm một liên kết, Route sẽ ánh xạ (map) URL đó đến một controller hoặc hàm xử lý tương ứng trong backend.
- Trong PHP (Laravel), Route là một phần quan trọng để kết nối request từ client → logic xử lý → trả response. 

---

### 2. Code Route trong bài tập giữa kỳ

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
### 1. Controllers là gì trong Cousera?
Trong Laravel (và các khóa học Coursera về PHP/Laravel), Controller là một lớp (class) PHP có nhiệm vụ:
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
### 1. Views là gì trong Cousera?
- Trong Laravel, View là phần giao diện (UI) hiển thị cho người dùng
- View thường được viết bằng Blade Template (.blade.php), cho phép nhúng PHP trực tiếp trong HTML.
- Nó nhận dữ liệu từ Controller, rồi render ra nội dung trình duyệt.
- Trong Coursera, khi học về Laravel MVC (Model – View – Controller), View được ví như “màn hình” mà người dùng thấy, còn Model xử lý dữ liệu và Controller làm cầu nối.
### 2. Code cụ thể của Views trong dự án
Ví dụ view bạn gửi để hiển thị Dashboard quản lý công việc:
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