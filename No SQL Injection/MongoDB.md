<H1 style="color:Red;text-align: center">Mongo DB</H1>

## 📑 MỤC LỤC

**1. MONGO DB**
- [1.1. Dữ Liệu](#11-dữ-liệu)
- [1.2. MongoDB Fundamentals](#12-mongodb-fundamentals)



## **1.1. Dữ Liệu**
- MongoDB lưu dữ liệu dưới dạng các **Document**

Document là 1 đơn vị lưu trữ dữ liệu có cấu trúc gần giống JSON. VD:
```JSON
{
    "username": "admin",
    "password": "123456",
    "age": 22,
    "isAdmin": true,
    "skills": ["SQL", "Python"],   <-array
    "address": {                  <- Object
        "city": "Hanoi",
        "country": "Vietnam"
    }
}
```
## **1.2. MongoDB Fundamentals**
- 1. Database, Collection, Document.
- 2. CRUD Operations.
- 3. Query Operators.

### 1.2.1. Database, Collection, Document.
```text 
- DB: shop -> Collection: User -> Document1: Admin, Document2: John
          -> Colection: Product -> Docu1: Laptop,Docu2 : Mouse
```
=> Colection ~ Tabel, Document ~ Rows trong SQL

- Mongo DB Shell
```sql
use <db_name>                    <- Chọn DB SD
show dbs                         <- Xem DB
show collections                 <- Xem các col DB htai
db.createCollection("users")     <- Tạo Collection
```
### 1.2.2. CRUD Operations.
- G/S: Collection cần thao tác là **users**
- CREATE
```sql
insertOne(): Thêm 1 Document.

db.users.insertMany([
    {
        username: "admin",
        age: 22
    },
    {
        username: "john",
        age: 25
    }
])
```
- READ
```sql
db.users.find()             <- Lấy all data
db.users.findOne()          <- Lấy 1 Document
db.users.find({             <- Tìm kiếm theo ĐK
    username: "admin",
    age: 22
})
```
- UPDATE
```sql
updateMany: Cập nhật nhiều Document

db.users.updateOne(
    { username: "admin" },      <- Đk tìm Docu
    { $set: { age: 23 } }       <- Giá trị mới
)
```
- DELETE
```sql
deleteOne: Xóa 1 Document

db.users.deleteMany({
    age: 20
})
```
### 1.2.3. Query Operators.
- MongoDB có các Query Operators được ký hiệu bằng $
1. **Comparison Operators**

| Operator | Ý nghĩa | SQL tương đương |
| :--- | :--- | :--- |
| `$eq` | Bằng | `=` |
| `$ne` | Ko bằng | `!=` |
| `$gt` | Lớn hơn | `>` |
| `$gte` | Lớn hơn hoặc bằng | `>=` |
| `$lt` | Nhỏ hơn | `<` |
| `$lte` | Nhỏ hơn hoặc bằng | `<=` |
| `$in` | Thuộc danh sách | `IN` |
| `$nin` | Không thuộc danh sách | `NOT IN` |
VD:
```sql
db.users.insertMany([
    { username: "admin", age: 22 },
    { username: "john", age: 25 },
])
- Tìm người có tuổi bằng 22 

db.users.find({
    age: { $eq: 22 }
})
- Tìm người có username là admin hoặc alice.

db.users.find({
    username: {
        $in: ["admin", "alice"]
    }
})
```
2. **Logical Operators**

| Operator | Ý nghĩa |
| :--- | :--- |
| `$and` | AND |
| `$or` | OR |
| `$not` | NOT |
| `$nor` | NOT OR |
VD:
```sql
- Tìm người có tuổi từ 20 đến 25.

db.users.find({
    $and: [
        { age: { $gte: 20 } },
        { age: { $lte: 25 } }
    ]
})
- Tìm Document không thỏa mãn cả hai điều kiện.

db.users.find({
    $nor: [
        { username: "admin" },
        { age: 25 }
    ]
})
```
### 1.2.4. Kiến thức bổ sung
1. **$exists** – Kiểm tra Field có tồn tại không
```javascript
- Tìm những Document có Field password

db.users.find({
    password: { $exists: true }
})

$exists: false -> Ko có Field password
```
2. **$regex** – Tìm theo biểu thức chính quy
```javascript
- Tìm username bắt đầu bằng adm

db.users.find({
    username: { $regex: "^adm" }
})
```
| Regex | Ý nghĩa |
| :--- | :--- |
| `^adm` | Bắt đầu bằng adm |
| `admin$` | Kết thúc bằng admin |
| `^admin.*` | Bắt đầu bằng adm sau là bất kỳ ký tự nào |
3. **Object lồng nhau**
```js
{
    username: "admin",
    address: {
        city: "Hanoi",
        country: "Vietnam"
    }
}
- Muốn tìm người ở Hanoi:

db.users.find({
    "address.city": "Hanoi"       <- SD '.'
})
```
4. **$where**

