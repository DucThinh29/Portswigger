<H1 style="color:Red;text-align: center">LAP OS</H1>

## 📑 MỤC LỤC
- [1. Tên mục](#11-tên-mục)
- [1. Tên mục](#12-tên-mục)
- [1. Tên mục](#13-tên-mục)

## **1. OS command, simple case**
- Chỉ cần chạy được lệnh Whoami là xong (Ko cho TK xuất phát)
- Giả sử đề cho:
```text
- Web có tính năng cho user xem hàng đó có còn hàng ở 1 cửa hàng ko qua URL:
+) https://insecure-website.com/stockStatus?productID=381&storeID=29

- Để lấy ttin tồn kho, chức năng này thực hiện = cách gọi lệnh shell với productID, storeID làm đối số: 
+) stockreport.pl 381 29

-> Lệnh này in ra tồn kho của mặt hàng được chỉ định và trả về kết quả cho USER.
```
- Minh họa code:
```php
<?php
$productID = $_GET['productID'];
$storeID = $_GET['storeID'];

// Ghép dữ liệu người dùng vào lệnh Shell
$command = "stockreport.pl " . $productID . " " . $storeID;

// Thực thi lệnh
$output = shell_exec($command);
echo $output;
?>
```
## **2. Tên mục**

## **3. Tên mục**
