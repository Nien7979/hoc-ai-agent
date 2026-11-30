# Ultimate Oracle Sql: Beginner to Sql Database Pro — Ghi chú học

- Giảng viên: ARUNNACHALAM SHANMUGARAAJAN
- Học viên: Lê Niên (lhnien95@gmail.com) — đăng ký 0đ đợt 150 (29/11/2026, mã D88F6DFE7F5545B62547), học xong 25/25 bài + trắc nghiệm ngày 29/11/2026
- Thời lượng: 1 giờ 8 phút (xem 2x), 4 phần, 25 bài giảng + 1 bài trắc nghiệm + 1 bài tập
- Chứng chỉ: UC-4710141c-25a7-4ecf-92a7-7ddc997008a8 — https://www.udemy.com/certificate/UC-4710141c-25a7-4ecf-92a7-7ddc997008a8/ (file PDF lưu ở hidden_files của goal)
- Trắc nghiệm "ORACEL SQL MCQ ALL LEVELS" (10 câu): 9/10 ngay lần đầu; câu DISTINCT làm lại theo cách diễn đạt của giảng viên ("Deletes duplicate rows from the result set") thì đúng.
- Bài tập "5 SQL PROGRAMS ASSIGNMENT" đã nộp thành công trên bảng `students`.

## SQL là gì

SQL (Structured Query Language) — ngôn ngữ truy vấn có cấu trúc, dùng để truy xuất và thao tác dữ liệu trong cơ sở dữ liệu quan hệ. Ưu điểm: truy xuất nhanh/hiệu quả, bảo mật, khả năng mở rộng; đảm bảo toàn vẹn dữ liệu, kiểm soát giao dịch theo ACID (Atomicity — tính nguyên tử, Consistency — nhất quán, Isolation — cô lập, Durability — bền vững), độc lập dữ liệu. Nghề liên quan: quản trị CSDL (DBA), chuyên viên phân tích dữ liệu, lập trình viên CSDL.

## Tạo bảng và chèn dữ liệu

```sql
CREATE TABLE students (
  rollno INT PRIMARY KEY,
  name   VARCHAR(20),
  course VARCHAR(20),
  dept   VARCHAR(20),
  age    INT
);

INSERT INTO students VALUES (105, 'kumar', 'maths', 'cse', 23);
```

Kiểu dữ liệu dùng trong khóa: `VARCHAR`, `INT`, `CHAR`, `FLOAT`, `BOOLEAN`, `BINARY`.

## Truy vấn cơ bản

```sql
SELECT * FROM students;
SELECT name, age FROM students;
SELECT * FROM students WHERE age > 20;
SELECT * FROM students WHERE age > 20 AND dept = 'cse';
SELECT * FROM students WHERE age > 20 OR dept = 'cse';
SELECT DISTINCT dept FROM students;   -- loại giá trị trùng
```

- `WHERE` lọc theo điều kiện; `AND` yêu cầu cả hai điều kiện cùng đúng; `OR` chỉ cần một đúng; `NOT` phủ định.
- `LIKE` với ký tự đại diện `%`: `'A%'` bắt đầu bằng A, `'%A'` kết thúc bằng A; `NOT LIKE` ngược lại.

## Hàm tổng hợp và sắp xếp

```sql
SELECT MIN(age) AS MinimumAge FROM students;
SELECT MAX(age), COUNT(age), AVG(rollno), SUM(id) FROM students;
SELECT dept, COUNT(*) FROM students GROUP BY dept HAVING COUNT(*) > 1;
SELECT * FROM students ORDER BY age ASC;   -- ASC là mặc định
SELECT * FROM students ORDER BY age DESC;
```

- `MIN`, `MAX`, `COUNT`, `AVG`, `SUM`; ví dụ trong khóa: tuổi nhỏ nhất 20, lớn nhất 25; `COUNT(age) = 5`; `COUNT(age)` với `age > 20` bằng 3; `AVG(rollno) = 102`.
- `AS` đổi tên cột kết quả.
- `GROUP BY` đi kèm hàm tổng hợp; `HAVING` như `WHERE` nhưng dùng cho điều kiện trên hàm tổng hợp, đặt sau `GROUP BY`.

## Gộp bảng và JOIN

```sql
SELECT * FROM students UNION SELECT * FROM teacher;  -- gộp kết quả hai SELECT
SELECT * FROM students INNER JOIN teacher ON students.rollno = teacher.rollno;
SELECT * FROM students LEFT JOIN teacher ON students.rollno = teacher.rollno;
SELECT * FROM students RIGHT JOIN teacher ON students.rollno = teacher.rollno;
```

- `INNER JOIN`: chỉ lấy giá trị chung của hai bảng. `LEFT JOIN`: lấy theo bảng trái. `RIGHT JOIN`: lấy theo bảng phải. `FULL JOIN`: lấy cả hai.

## Ràng buộc (constraints)

- `PRIMARY KEY`: duy nhất, không trùng, không null.
- `FOREIGN KEY`: tham chiếu khóa chính của bảng khác.
- `CHECK`: ví dụ `age > 20` mới được chèn.
- `NOT NULL`: không để trống.
- `UNIQUE`: giá trị không trùng (thêm bằng `ALTER TABLE ... ADD CONSTRAINT ... UNIQUE`).

## Thay đổi cấu trúc bảng

```sql
ALTER TABLE students ADD COLUMN email VARCHAR(50);
ALTER TABLE students DROP COLUMN email;
ALTER TABLE students RENAME TO student_list;
ALTER TABLE students RENAME COLUMN name TO full_name;
TRUNCATE TABLE students;  -- chỉ xóa dữ liệu trong bảng
DROP TABLE students;      -- xóa cả bảng
```

## Giao dịch (transactions)

```sql
SAVEPOINT sp1;
-- ... thay đổi dữ liệu ...
ROLLBACK TO sp1;   -- hoàn tác các thay đổi sau điểm lưu
COMMIT;            -- lưu vĩnh viễn, không hoàn tác được
```

- `SAVEPOINT`: điểm lưu/checkpoint. `ROLLBACK TO savepoint`: hoàn tác về điểm lưu. `COMMIT`: xác nhận vĩnh viễn.

## Cập nhật và xóa dữ liệu

```sql
UPDATE students SET name = 'Ajay' WHERE age = 20;
DELETE FROM students WHERE rollno = 105;
```

⚠️ `UPDATE` bắt buộc có `WHERE` nếu không sẽ đổi toàn bộ bảng.

## Áp dụng vào công việc của anh Hoai

- SQL là nền tảng cho mọi app quản lý dữ liệu: HomeHub (quản lý NAS/file), app điện (lưu thông số thiết bị, lịch bảo trì), công cụ quét voucher/deals (lưu mã, trạng thái đã đăng).
- Các mẫu `SELECT ... WHERE`, `GROUP BY ... HAVING`, `JOIN` dùng ngay khi truy vấn log/statistic từ SQLite/Postgres trong các tool nội bộ.
- Quy tắc giao dịch `SAVEPOINT`/`ROLLBACK`/`COMMIT` áp dụng khi viết script migration dữ liệu — luôn đặt savepoint trước thao tác hàng loạt để hoàn tác khi lỗi.
