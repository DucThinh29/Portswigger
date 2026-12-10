# PortSwigger Web Security Academy - Học tập & Ghi chép

> Mục tiêu: hiểu bản chất để tự khai thác được biến thể, không chỉ tick đủ 100% lab.
> Góc nhìn bổ sung: mỗi lỗ hổng đều ghi thêm **Detection** (dấu hiệu trong log / hướng viết rule SIEM).

## 📊 Tiến độ

| # | Chủ đề | Apprentice | Practitioner | Expert | Cheatsheet | Ôn lại |
|---|--------|-----------|--------------|--------|-----------|--------|
| 01 | SQL injection | 0/0 | 0/0 | 0/0 | ☐ | ☐ |
| 02 | Authentication | | | | ☐ | ☐ |
| 03 | Access control | | | | ☐ | ☐ |
| 04 | Path traversal | | | | ☐ | ☐ |
| 05 | OS command injection | | | | ☐ | ☐ |
| 06 | XSS | | | | ☐ | ☐ |
| 07 | CSRF / CORS / Clickjacking | | | | ☐ | ☐ |
| 08 | SSRF / XXE | | | | ☐ | ☐ |
| 09 | File upload / Business logic / Race condition | | | | ☐ | ☐ |
| 10 | JWT / OAuth | | | | ☐ | ☐ |
| 11 | SSTI / Deserialization | | | | ☐ | ☐ |
| 12 | Request smuggling / Cache poisoning / Prototype pollution | | | | ☐ | ☐ |

## 🗂 Cấu trúc thư mục

```
portswigger/
├── README.md
├── 01-sql-injection/
│   ├── theory.md          # lý thuyết tự tóm tắt
│   ├── cheatsheet.md      # tổng hợp sau khi xong chủ đề
│   ├── lab-01-<ten-lab>.md
│   └── ...
├── 02-xss/
└── tools/burp-tips.md
```

## 🔁 Quy trình học mỗi chủ đề

1. **Đọc lý thuyết** của chủ đề trên Academy → tự tóm tắt vào `theory.md` bằng lời của mình.
2. **Làm lab theo thứ tự** Apprentice → Practitioner → Expert (Expert để vòng 2).
3. Với mỗi lab:
   - Tự làm **30-45 phút**, không xem gợi ý. Ghi lại các giả thuyết đã thử.
   - Bí → xem **Hint** trước, chưa xem Solution.
   - Vẫn bí → xem Solution, rồi ghi: *"Vì sao mình không nghĩ ra bước này?"*
   - Viết write-up (template bên dưới).
4. **Sau 1-2 ngày làm lại** lab không nhìn note (đánh dấu ⭐ nếu đã phải xem solution).
5. Xong chủ đề → viết `cheatsheet.md`.
6. Cuối tuần: ôn lại 2-3 lab ⭐ + review Anki.

## 📝 Cấu trúc `theory.md`

- Lỗ hổng là gì, vì sao tồn tại (root cause)
- Các biến thể / loại chính (sơ đồ hoặc bảng)
- Điều kiện để khai thác được
- Tác động thực tế
- Link tài liệu gốc (Academy, OWASP, CVE ví dụ)

## 📌 Cấu trúc `cheatsheet.md`

1. **Quy trình kiểm tra** (checklist từng bước từ dò → xác nhận → khai thác)
2. **Cách nhận diện** từng biến thể (dấu hiệu response, lỗi, độ trễ...)
3. **Payload quan trọng** (tự xây, kèm giải thích ngắn vì sao chạy)
4. **Bypass hay gặp** (filter, WAF, encoding)
5. **Lỗi hay mắc / chỗ từng bị kẹt**
6. **Phòng chống** (fix đúng, không chỉ "validate input")
7. **Detection**: pattern trong log, ý tưởng rule Wazuh/SIEM

## ✍️ Template write-up (`lab-XX-<ten>.md`)

```markdown
# [Tên lab] - [Chủ đề] - [Apprentice/Practitioner/Expert]
⭐ Phải xem solution: có/không | Ngày làm: ... | Ngày làm lại: ...

## Tóm tắt lỗ hổng
1-2 câu: lỗi nằm ở đâu, vì sao tồn tại.

## Cách nhận diện
Dấu hiệu khiến mình nghi ngờ (param, response, hành vi lạ).

## Hướng khai thác
Các bước chính + payload cuối. Ngắn gọn, tập trung vào *tư duy*.

## Điểm mấu chốt
Điều học được và chỗ mình đã bị kẹt.

## Phòng chống
Root cause + cách fix đúng.

## Detection
Dấu hiệu trong log khi bị tấn công / ý tưởng rule.

## Liên quan
Link tới lab hoặc chủ đề có kỹ thuật tương tự.
```

## ✅ Nguyên tắc

- Hiểu rồi mới copy payload; tự xây payload cheatsheet.
- Ghi chép ngắn, không chép lại cả solution.
- **Không publish solution chi tiết từng bước** (theo quy định của PortSwigger). Viết theo hướng phương pháp luận và bài học rút ra.
- Học Burp song song: Repeater, Intruder, Decoder, Comparer, Collaborator; thử cả thủ công và extension.
- Đều đặn 1-2 lab/ngày, dành 1 buổi/tuần để viết cheatsheet và ôn tập.
- Mục tiêu sau cùng: ôn tập và thi **BSCP**.

## ▶️ Việc tiếp theo

- [ ] Chủ đề đang làm: ...
- [ ] Lab đang làm: ...
- [ ] Lab ⭐ cần làm lại: ...