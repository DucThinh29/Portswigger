<H1 style="color:Red;text-align: center">LAP ACCESS CONTROL</H1>

## 📑 MỤC LỤC
- [0. Lý Thuyết](#0-lý-thuyết)
- [1. Unprotected admin functionality](#1-unprotected-admin-functionality)
- [2. Admin function with URL ko đoán đc](#2-admin-function-with-url-ko-đoán-đc)
- [3. User role controlled by request parameter](#3-user-role-controlled-by-request-parameter)
- [4. User role can be modified in user profile](#4-user-role-can-be-modified-in-user-profile)
- [5. Vượt qua URL-based access control](#5-vượt-qua-url-based-access-control)
- [6. Method-based access control can be circumvented (Xem Giải)](#6-method-based-access-control-can-be-circumvented)
- [7. User ID controlled by request parameter](#7-user-id-controlled-by-request-parameter)
- [8. User ID controlled by request parameter with unpredictable user ID](#8-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)
- [9. User ID controlled by request parameter with data leakage in redirect](#9-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)
- [10. User ID controlled by request parameter with password disclosure](#10-user-id-controlled-by-request-parameter-with-password-disclosure)
- [11. Insecure direct object references(IDOR)](#11-insecure-direct-object-references)
- [12. Multi-step process with no access control on one step](#12-multi-step-process-with-no-access-control-on-one-step)
- [13. Referer-based access control](#13-referer-based-access-control)

## **0. Lý Thuyết**
**Access control** là việc áp đặt các ràng buộc đối với người hoặc đối th đc phép thực hiện hành động or truy cập tài nguyên.
- **Authentication**: Giúp user nhận biết họ chính là người mà họ tự xưng.
- **Session management**: Xác định HTTP requests nào đang đc thực hiện bởi cùng 1 user
- **Access control**: Xác định user có được phép thực hiện hành động mà họ đang cố gắng thực hiện hay không.

Các kiểu Access control:
- **Nâng cao đặc quyền theo chiều dọc:** user truy cập vào các chức năng mà họ không được phép truy cập, or update từ 1 Tk quyền thấp lên quyền admin    
VD: User truy cập chức năng ADMIN (/admin)  
+) Phương pháp kiểm soát truy cập dựa trên tham số(VD: admin=true / role=1)  
+) Lỗi kiểm soát truy cập do cấu hình nền tảng không chính xác: dùng `X-Original-URL / X-Rewrite-URL` để ghi đè URL header (Bài 5)  
+) Thay đổi phương thức HTTP request để thực hiện 1 hành động (Bài 6)
- **Nâng cao đặc quyền theo chiều ngang:** 1 TK user này truy cập trái phép vào data or chức năng của 1 TK khác có cùng cấp bậc quyền hạn (IDOR: Bài 7)  
+) Tham số SD GUID nên ko dự đoán đc, Nhưng có thể tìm GUID của user khác ở các nơi khác trong web(như tin nhắn, đánh giá) (Bài 8)  
+) Web bt user k có quyền và return 301. Reponse chứa trang chuyển hướng có thể có data hữu ích (Bài 9)   
+) Quy trình nh bước: VD - chọn user - update quyền - xác nhận: đôi khi web sẽ kiểm soát truy cập với 1 số bước but bỏ qua các bước khác (Bài 12)  
+) 1 số Web dựa vào Header REFERER để thiết lập quyền truy cập - VD: web kiểm soát truy cập nghiêm tại /admin but trang con /admin/delete chỉ ktra referer. nếu chứa Referer=/admin thì y/c đc cho phép (Bài 13)

## **1. Unprotected admin functionality**
- Trên URL truy cập vào **/robots.txt**:
```text
User-agent: *
Disallow: /administrator-panel
```
=> Truy cập vô chức năng admin
## **2. Admin function with URL ko đoán đc**
Trong file src index.html có để lại thông tin url ẩn (url này có ký tự đặc bt nên k brute force đc)

=> **/admin-gel4k1**
## **3. User role controlled by request parameter**
- Chặn request login của TK đc cấp request có header cookie như sau:
```
Cookie: Admin=false; session=efVZN...
```
=> **Thay thành true là đc**
## **4. User role can be modified in user profile**
Đề cho: Phòng này có bảng quản trị tại /admin, Chỉ user login với quyền admin roleid=2 mới có thể truy cập được.
- Login với TK đc cấp wiener:peter -> Chọn tính năng thay email rồi thêm **"roleid":2** 
<p align="center">
  <img src="./image/id2.png" width="600">
</p>

## **5. Vượt qua URL-based access control**
/admin : trả về "Access denied" - response đơn giản nên có thể xuất phát từ **front-end system**

- thử `X-Original-URL: /invalid` - response = "Not Found" => Xác định đc Hệ thống đang xử lý URL từ `X-Original-URL: /invalid`

**=>** Thay GET /admin thành GET /
<p align="center">
  <img src="./image/url.png" width="600">
</p>

**=>** Xóa Tk đề yêu cầu
<p align="center">
  <img src="./image/url1.png" width="600">
</p>

## **6. Method-based access control can be circumvented**   
> (Xem giải)
- Đề bài: Cho ta TK,MK Admin và chức năng nâng quyền hạn cho các TK(carlos,admin,wiener) - cho ta TK admin để làm quen giao diện 

=> Ta cần tìm lỗi để đưa wiener:peter lên thành Admin

- **Tóm lại**, trang admin cho ta thông tin sau: có 1 endpoint là **/admin-roles**, admin dùng nó kèm method POST, body là username=carlos&action=upgrade 

- **Giải:**

Giờ ta thử làm nó nhưng khi ta là wiener:

1. Tránh việc thiếu/sai header của http request, ta SD request **update role** của admin, thay cookie thành của wiener rồi làm → nó báo 401(chưa xác thực)
2. Tuy nhiên, nếu ta change method thành GET thì thành công (nhớ chuyển username admin thành wiener)

## **7. User ID controlled by request parameter**
- Đề bài: Cho ta TK wiener:peter - khi login sẽ có 1 API KEY của TK đó 

=> Ta cần lấy API KEY của carlos:

=> Thay trên URL từ ?id=wiener -> id=carlos là xong  
<p align="center">
  <img src="./image/idor1.png" width="600">
</p>

## **8. User ID controlled by request parameter with unpredictable user IDs**

- Đề bài: Giống hệt Bài 7

Tuy nhiên lần này, `GET /my-account?id=38bacee7-9a42-49e3-91d8-46232125c43e HTTP/2` -> ta cần đi tìm id của carlos

=> Ta tìm các blog của carlos, thấy tên tác giả (ô carlos) có link ấn vào thì ra `GET /blogs?userId=e5666275-857d-4ba4-aa08-1d4907b14ffa HTTP/2` -> Thay ID carlos vào là xong 
## **9. User ID controlled by request parameter with data leakage in redirect**
- Đề bài: Giống hệ bài 7-8

- **Y hệt bài 7:** nhưng thay trên url sẽ bị chuyển hướng(302) đến lại trang login chứ k trả ra API KEY luôn như bài 7

-> Ta cần SD Burp để xem request chuyển hướng(301) lúc thay id=carlos. Trong body 301 có để lại response chứa API KEY của carlos

=> GET /my-account?id=wiener HTTP/2: Thay ID=carlos trong **BURP SUITE** là xong 

## **10. User ID controlled by request parameter with password disclosure**
- Đề cho wiener:peter, muốn ta đăng nhập là admin
và xóa TK carlos. Khi login vào TK Wiener sẽ có chức năng UPDATE PASS kèm với mk có sẵn of TK đó

=> `GET /my-account?id=wiener HTTP/2` đổi id thành administrator và xem trong response của burp là có password của admin
## **11. Insecure direct object references**
- Đề bài: Ban đầu không cho gì, muốn ta login vào dưới danh nghĩa là carlos  
+) Web này có tính năng chat qua socket, và view-transcript để tải xuống đoạn chat theo id là STT.

Tải xuống bản ghi và có API sau: 
- API: `GET /download-transcript/2.txt HTTP/2` sẽ tải về đoạn chat mình vừa chat

=> thay 2.txt -> 1.txt là xem đc lịch sử chat của carlos trong đó có MK của carlos
## **12. Multi-step process with no access control on one step**

- Đề bài: Y hệt Bài 6 chỉ khác ở bước upgrade lên admin sẽ có thêm 1 tham số để xác nhận upgrade `confirmed=true`

- **Giải:**

Giờ ta thử làm nó nhưng khi ta là wiener:

1. Tránh việc thiếu/sai header của http request, ta SD request **update role** của admin, thay cookie thành của wiener rồi và sửa trong body username=wiener là xong 

POST /admin-roles HTTP/2
body: `action=upgrade&confirmed=true&username=wiener`

## **13. Referer-based access control**
- Đề bài và cách giải y hệt bài 6: khác ở chỗ bài này có API như sau: `GET /admin-roles?username=carlos&action=upgrade HTTP/2`

-> có thể giải như các bài trc lấy toàn bộ request này và thay cookie; - nhưng bài muốn cta làm theo referer

- **REFERER header**: Cho server biết địa chỉ URL của trang trước đó mà request hiện tại bắt nguồn từ đó (vd: /admin-role-request htai có referer=/admin - trang trc khi bấm vô role)

> Cái referer trong đề bài có ý nghĩa thế nào? Ý của dev là nếu referer không tới từ trang https://lab-id/admin thì không được (vì user thường đâu có vào được trang admin), tuy nhiên, referer này hoàn toàn bị người dùng kiểm soát (như vậy bài lab này là 1 VD cho thấy nếu ko dùng repeater cho request update của chính admin, mà ta tự chế ra dựa theo endpoint và param thì còn lâu mới ra (do sót mất cái referer))

-> khi ta login vào TK wiever thì referer=/login xong ta thay `GET /admin-roles?username=wiever&action=upgrade HTTP/2` thì p sửa `refer=/admin` thì mới ra đc(refer=/login thì tết mới ra)