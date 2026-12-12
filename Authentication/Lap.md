<H1 style="color:Red;text-align: center">LAP AUTHENTICATION</H1>

## 📑 MỤC LỤC
- [0. Lý Thuyết](#0-lý-thuyết)
- [1. Username enumeration via different responses](#1-username-enumeration-via-different-responses)
- [2. Username enumeration via subtly different responses](#2-username-enumeration-via-subtly-different-responses)
- [3. Username enumeration via response timing (Xem Giải)](#3-username-enumeration-via-response-timing)
- [4. Broken brute-force protection, IP block](#4-broken-brute-force-protection-ip-block)
- [5. Username enumeration via account lock (Xem Giải)](#5-username-enumeration-via-account-lock)
- [6. Broken brute-force protection multiple credentials per request (EXPERT)](#6-broken-brute-force-protection-multiple-credentials-per-request)
- [7. 2FA simple bypass](#7-2fa-simple-bypass)
- [8. 2FA broken logic (Cần BURP PRO)](#8-2fa-broken-logic)
- [9. 2FA bypass using a brute-force attack (EXPERT)](#9-2fa-bypass-using-a-brute-force-attack)
- [10. ](#10-)
- [11. ](#11-)
- [12. Password reset broken logic](#12-password-reset-broken-logic)
- [13. ](#13-)
- [14. Password brute-force via password change (Có khi vô Stage 2)](#14-password-brute-force-via-password-change)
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
1. **Vulnerabilities in password-based login**

Username enumeration: khi Brute force nên chú ý các sự khác biệt:
- **Status codes:** Các lần login sai sẽ trả mã 200, login success sẽ trả mã 300
- **Error messages:** Response trả về khác nhau tùy thuộc TK/MK sai(Bài 1). Thg trả về Tbao chung^2 nhưng đôi khi có sự khác biệt do việc lỗi đánh máy nhỏ (Bài 2) 
- **Response times:** Các TK sai sẽ có time ngang nhau, Tk đúng sẽ phải xử lý thêm MK(MK >100 ký tự) nên có sự khác biệt về time(Bài 3)

2. **Vulnerabilities in multi-factor authentication**

Two-factor authentication tokens(2fa): là các mã xác thực tạm thời hoặc thiết bị/ứng dụng tạo mã dùng làm yếu tố xác minh thứ hai (bên cạnh mật khẩu) để bảo vệ tài khoản 
- VD: Mã TOTP, Mã OTP qua SMS/Email, Token phần cứng

**Bypassing two-factor authentication:**
- Có 2 bước login(1.Mk,2.Mã OTP). Khi login B1 thực chất user đã ở trạng thái login nên nếu Web ko check B2 đã hoàn thành chưa thì bn có thể bypass qua luôn(Bài 7)

3. **Vulnerabilities in other authentication mechanisms**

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
## **4. Broken brute-force protection IP block**
Đề bài: Bài cho sẵn TK wiener:peter yêu cầu brute force tìm MK tài khoản carlos 

- Ta sẽ bị block nếu nhập MK sai 3 lần liên tiếp, tuy nhiên, nếu nhập sai 2 lần, lần thứ 3 ta login hợp lệ(wiener) thì không sao và đc reset số lần sai

=> Ta cần tạo 2 list để dùng **pitchfork** trong intruder:
1. **username**: Cứ 2 dòng carlos lại có 1 dòng wiener
2. **list password của Portswigger**: Cứ 2 dòng cần chèn 1 dòng peter  
=> Ta có thể tạo list thủ công/dùng AI tạo hộ (list nó cũng k quá dài) / làm cách tham khảo sau:

Tham Khảo:
```
`awk 'ORS=NR%2?"\n":"\npeter\n"' passwords.txt > list_password.txt`

`awk '{print (NR%3==0) ? "wiener" : "carlos"}' list_password.txt > list_username.txt`
```
>Lưu ý: Nhớ sửa maximum concurrent request = 1
<p align="center">
  <img src="./image/max.png" width="600">
</p>

- Cần **bật maximum = 1** vì cần request chạy đúng thứ tự cứ sau 2 lần sẽ cần 1 lần đúng, Mặc định Burp Pro bắn **đồng thời nhiều request** nên nó ch kịp chạy wiener:peter để reser số lần sai => Cần chỉnh = 1 để mỗi lần chỉ gửi 1 request đi để đúng thứ tự

VD chạy pitchfork attack
|STT|TK(List 1)|MK(List 2)|
|---|---|---|
|1|carlos|123456|
|2|carlos|admin|
|3|wiener|peter|
|4|carlos|password|

## **5. Username enumeration via account lock**
- Đề bài: Bài này phải brute force cả username lẫn password

Tuy nhiên có cơ chế lock tài khoản gì đó, nhưng ta thử nhập pass với username vài chục lần không thấy khoá → suy ra có lẽ nó chỉ khoá với username đúng nhưng nhập MK sai nhiều lần

- Brute force USERNAME:
```
username=$xxx$&password=a$$

Cluster bomb:
- Payload 1: list các Username
- Payload 2: Null payloads (Generate = 5)   <- Như VD trên thì gửi 5 lần password = a
```
-> username: auth sai 5 lần nên có response lock account
- Brute force PASSWORD:
```
username=auth&password=$a$

simple list:
- payload: list MK
```
-> Ko có mã 300 nhưng có response khác nhau(lock account, invalid user, Ko có Tbao)

=> MK ko có Thông báo là MK đúng vì do Tk đang bị lock nên nó ko chuyển hướng đc nên vẫn trả mã 200
## **6. Broken brute-force protection multiple credentials per request**   

(Chưa làm expert)
## **7. 2FA simple bypass**
Đề: Khi login sẽ có thêm 1 bước xác thực mã OTP đc gửi qua chức năng Email. Nhập OTP bước này mới vô đc trang Account.  
-> Tìm cách để bypass qua bước Check OTP
- Your credentials: wiener:peter
- Victim's credentials: carlos:montoya

**Root cause** của bài như sau: Sau khi Login nhập username và password, server cấp cho user 1 token (cookie) với full quyền hạn. Từ đây có thể cầm token này đi truy cập tới các trang khác luôn mà ko cần thêm bước xác thực OTP nữa

=> Login Tk carlos lấy token(cookie) TK đó và SD Token đó để vào trang account luôn(Bỏ qua OTP) 
## **8. 2FA broken logic**
(Cần Burp Pro)
## **9. 2FA bypass using a brute-force attack**
(Chưa làm expert)
## **10. **
HỌC XONG XSS RỒI LÀM
## **11. **

## **12. Password reset broken logic**
Đề: Yêu cầu ta đặt lại MK của carlos rồi login vào đó
- Your credentials: wiener:peter 
- Victim's username: carlos

Bài có chức năng: Forgot password, exploit server và mail server

Ta Tiến hành reset password:
- sau khi nhập Tên TK, nó sẽ gửi cho ta 1 link đặt lại mk kèm token
```js
POST /forgot-password?temp-forgot-password-token=8tpb1lkydmrr2z0inhsrmqlkcgrcsyi7 HTTP/2
Host: 0a700077039075bc819cc5c800c7005c.web-security-academy.net
Cookie: session=fcnasxSBCT8UUe77HkWQ8YV6mwcFLbfO
Content-Length: 113

temp-forgot-password-token=8tpb1lkydmrr2z0inhsrmqlkcgrcsyi7&username=wiener&new-password-1=123&new-password-2=123
```
=> Ta đặt ở token=x và sửa tên là carlos là đổi được pass của carlos

root cause ở đây là chỉ check token reset có hợp lệ không chứ không gắn token đó với tài khoản nào và khi reset nó k check Token đó có khớp username không mà reset thẳng luôn theo username=carlos
## **13. **

## **14. Password brute-force via password change**
Đề: Brute force tìm MK Tk Carlos cho trước TK Wiener:Peter 
- Brute force trang login sai quá 3 lần sẽ bị block luôn

Khi login success sẽ có chức năng ẩn Thay đổi MK:
```js
POST /my-account/change-password HTTP/2
Host: 0a79003d0325816a800d2b21008500d7.web-security-academy.net
Cookie: session=xJHEE4t2GN9tG6wR9oQRT42aGbtbMWte
Content-Length: 73

username=wiener&current-password=peter&new-password-1=21&new-password-2=21
```
Có 4 Trường hợp:
- TH1: un: đúng, cu-pass: true, new1/2: giống nhau  -> Đổi MK success
- TH2: un: đúng, cu-pass: false, new1/2: giống nhau  -> response = 300 và Về lại trang login và bị lock TK 1 lúc (và mình bị kẹt ở đây :v)
- TH3: un: đúng, cu-pass: false, **new1/2: khác nhau**  -> response = 200 và có **Current password is incorrect**
- TH4: un: đúng, cu-pass: true, **new1/2: khác nhau**   -> response = 200 và có **New passwords do not match**

=> từ TH3 và 4 ta thay un = carlos và tiến hành brute force MK theo list là ra