# 🤖 VACUUM CLEANER AGENT SIMULATION (Robot Hút Bụi Tự Động)

## 📌 1. Giới thiệu dự án

Đây là một chương trình mô phỏng **robot hút bụi tự động (Vacuum Cleaner Agent)** bằng Python.

Robot hoạt động trong một môi trường dạng lưới 2D (10x10), có nhiệm vụ:
- Di chuyển trong phòng
- Tìm bụi (giá trị `1`)
- Hút bụi (chuyển thành `0`)
- Lặp lại cho đến khi toàn bộ phòng sạch

---

## 🧠 2. Ý tưởng bài toán

Bài toán mô phỏng một **Agent đơn giản (Simple Reflex Agent)** trong AI:

- Không biết trước bản đồ
- Không ghi nhớ đường đi
- Chỉ phản ứng theo trạng thái hiện tại:
  - Có bụi → hút
  - Không có bụi → di chuyển ngẫu nhiên

---

## 🏠 3. Mô tả môi trường

Phòng được tạo bằng ma trận 10x10:

```python
room = [[random.randint(0,1) for j in range(10)] for i in range(10)]