<H1 style="color:Red;text-align: center">LAP AUTHENTICATION</H1>

## 📑 MỤC LỤC
- [0. Lý Thuyết](#0-lý-thuyết)
- [1. Username enumeration via different responses](#1-username-enumeration-via-different-responses)
- [2. Username enumeration via subtly different responses](#2-username-enumeration-via-subtly-different-responses)
- [3. Username enumeration via response timing](#3-username-enumeration-via-response-timing)
- [4. ](#4-)
- [5. ](#5-)
- [6. ](#6-)
- [7. ](#7-)
- [8. ](#8-)
- [9. ](#9-)
- [10. ](#10-)
- [11. ](#11-)
- [12. ](#12-)
- [13. ](#13-)
- [14. ](#14-)
## **0. Lý Thuyết**
- **Authentication** là quá trình xác minh danh tính của user/client có 3 loại chính:  
+) Những thông tin bạn biết: VD. password, answer security question  
+) Thứ bạn sở hữu: a physical object (phone, security token)  
+) Những gì bạn là hoặc làm: sinh trắc học, hành vi của bạn
- **Authentication and Authorization** sự khác nhau:
```
- Authentication là check xem user đó có đúng là người mà họ tự nhận hay không. 
- Authorization xác minh xem user đó có được phép thực hiện 1 việc gì đó hay không.
```
## **1. Username enumeration via different responses**
- Đề bài: Brute force Tên TK & MK qua list TK,MK đc cấp sẵn

Để làm đc thì vô POST /login, body: `username=$a$&password=b` lần lượt đặt $ để gửi vô intruder(simple list), brute force lần lượt username và password.
- Bài này thì response trả về khác nhau ở:
```
Incorrect password      <- Length = 3354
Invalid username        <- Length = 3352
```
- Dựa vào Length thấy có response all là 3352 có 1 cái là 3354 và dựa vào phản hồi -> USERNAME = alpha

=> Brute force nốt MK dựa vào status = 300 tìm cho nhanh
## **2. Username enumeration via subtly different responses**
Đề bài: Y hệt bài 1, cách làm cx vậy:
- Bài này thì response trả về khác nhau ở 1 dấu "."
```
Invalid username or password.     
Invalid username or password
```
-> Nên cần SD Grep-Match/GREP-Extract để xem sự khác biệt => USERNAME = adsl 
<p align="center">
  <img src="./image/1.png" width="600">
</p>
-> Thay username và Brute force nốt MK chú ý status code = 300 

## **3. Username enumeration via response timing**
- Đề bài: Y 2 bài trên và bài cho sẵn TK wiener (chắc để xem khác biệt về thời gian)
-  **ĐẶC BIỆT** bài này có cơ chế chống brute force = cách **block IP** nếu thực hiện login nhiều lần k hợp lệ 

=> Bypass = cách SD **X-Forwarded-For** Header
> X-Forwarded-For cho phép bạn giả mạo địa chỉ IP và bypass bảo vệ chống brute force dựa trên IP

> Pitchfork attack: Kiểu attack trong intruder sẽ SD cho bài này, nó giúp ghép nối 2 payload theo thứ tự cố định
- Root cause của bài này như sau: nếu username sai, nó lập tức trả về invalid. Nếu username đúng nhưng password sai, nó tiến hành băm MK đã nhập này lại để so sánh với cái băm trong database. Như vậy nếu đưa vào 1 MK rất dài thì băm sẽ lâu hơn các request khác (ở đây ví dụ ta nhập 100 chữ a thì request sẽ tới tận 3s thay vì 500ms như các cái khác)

**Bài làm:**
- Để bypass block IP ta thêm header và đặt $:
```
X-Forwarded-For: 127.0.0.$1$ 
- Type: Numbers; 1-110

-> Như vậy mỗi lần gửi request IP sẽ được thay đổi  
```
- Pitchfork attack đặt $ ở username và password có ký tự dài để brute force -> Response nào có time lâu hơn -> Tên username

-> brute force nốt MK
- VD chạy Pitchfork attack:
```
request 1: 127.0.0.1 ; carlos
request 2: 127.0.0.2 ; admin ...
```
## **4. **

## **5. **

## **6. **   

## **7. **

## **8. **

## **9. **

## **10. **

## **11. **

## **12. **

## **13. **
