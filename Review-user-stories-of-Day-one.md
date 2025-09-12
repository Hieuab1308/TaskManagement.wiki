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