<H1 style="color:Red;text-align: center">OS Command Injection</H1>

## 📑 MỤC LỤC
**1. Linux**
- [1.1. Các lệnh](#11-các-lệnh)
- [1.2. Shell Operators](#12-shell-operators)
- [1.3. Variables and Assignment](#13-variables-and-assignment)
- [1.4. Command Substitution](#14-command-substitution)

**2. Injection**
- [2.1. Bản chất](#21-bản-chất)

**3. OS Command Injection**
- [3.1. VD NSLookUP](#31-vd-nslookup)

# **1. Linux**

## **1.1. Các lệnh**

- **1. head**: Đọc 10 dòng đầu tiên của file

- **2. tail**: Đọc 10 dòng cuối của file

- **3. cat**: Đọc cả file

- **4. find**: Tìm các file theo tham số name (VD: find / -name "*.txt")

## **1.2. Shell Operators**
```bash
1) ";"
    - Để ngắt nhiều lệnh chạy cùng nhau
    VD: echo 'thinh' ; whoami   
        => 2 lệnh đều đc chạy

2) ">"
    - Chuyển hướng Output
    VD: cat /etc/passwd > pass.txt
        => ko in ra màn hình mà Output được lưu vào file pass.txt(tạo mới/ghi đè file)

3) ">>"
    - Giống ">" nhưng chỉ ghi thêm vào cuối file 
    => ko làm mất data(Ko Ghi đè)

4) "&&" (AND)
    - AND, Thực hiện lệnh sau nếu lệnh trc OK
    VD: rm t.txt && echo 'Xoa thanh cong'
    => nếu xóa OK thì in ra 

5) "||" (OR)
    - Lệnh trc ERROR thì sẽ chạy lệnh sau

6) "|" (PipeLine)
    - OUTPUT lệnh trước là INPUT của lệnh sau
```

## **1.3. Variables and Assignment**
- Variable (biến) là nơi lưu trữ một giá trị để sử dụng lại nhiều lần.

`VD: name="thinh"`
- Muốn lấy gtri biến SD: "$"
```bash
echo $name                  -> thinh

- Thực thi biến trong string sử dụng: ""
echo "Chao $name"           -> Chao thinh

- Nối biến giúp xác định chính xác tên biến SD: {}
echo "Chao ${name} 12"      -> Chao thinh 12
```

## **1.4. Command Substitution**
- Lấy kết quả OUTPUT của lệnh đó và SD kết quả như một giá trị trong 1 lệnh khác   

> => Gán kết quả OUTPUT của 1 lệnh(ls/pwd/,...) vào trong 1 biến => Substitution 

- **Có 2 cách:** $() , `` 

Ví dụ:
```bash
- Đang gán chuỗi whoami vào biến chứ không thực thi lệnh:

user="whoami"
echo $user                  -> whoami

- Thực thi lệnh: 

user=$(whoami) / user=`whoami`
echo $user                  -> root
```

# **2. Injection**
## **2.1. Bản chất**
> Khi thực hiện Injection phải luôn đảm bảo PAYLOAD đc chèn vào hợp lệ (Ko gây ra lỗi hệ thống)

- **UNTRUSTED DATA** (Dữ liệu ko tin cậy): Các vị trí INPUT do user nhập vào ko đc kiểm tra trước khi xử lý

=> Phải có input mới xảy ra lỗi injection -> nó fix cứng data k cho nhập chịu chết
# **3. OS Command Injection**
## **3.1. VD NSLookUP**
- Giả sử trang Web PHP có chức năng tra cứu DNS Address
<p align="center">
  <img src="./image/ns.png" width="600">
</p>

- Vì nslookup là lệnh của OS mà PHP ko chạy trực tiếp được nên cần qua hàm SYSTEM() (như 1 SHELL để chạy lệnh OS) => PROGRAM EXECUTION FUNTION

> **PROGRAM EXECUTION FUNTION(PEF)** có nvu thực thi lệnh OS
> => Ngôn ngữ lập trình nào cx có **PEF** nhưng ở tên hàm khác nhau
- VD: Python có check_output(), Golang có exec.command()
<p align="center">
  <img src="./image/valid.png" width="600">
</p>

- Code ko có hàm **Validate** biến domain do user nhập => HACKER nhập vào gì cũng được 

=> VD PAYLOAD: `google.com; cat /etc/passwd`

<p align="center">
  <img src="./image/trus.png" width="600">
</p>

- VD: Trường hợp TRUSTED DATA 

## **3.2. Bản chất OS Command**

- Là việc xử lý **UNTRESTED DATA** khi SD **PEF** trong các ngôn ngữ lập trình

## **3.3. White Box Testing**

- Yêu cầu tìm OS Command trong Source Code thì tìm như nào ?
```text
1. Xác định ngôn ngữ source code
2. Xác định PEF đc hỗ trợ trong ngôn ngữ đó
3. Xác định VỊ TRÍ PEF đc SD trong code
4. Chỉ tìm những hàm nhận Input đc 
```

## **3.4. Các dạng OS Command**

**1) Non-Blind OS**
- Nhìn thấy kết quả của lệnh chèn vào 

**2) Blind OS**
- Ko thấy kết quả của lệnh chèn vào