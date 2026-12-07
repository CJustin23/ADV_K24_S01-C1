# S01-C1. Việc đến hạn hôm nay

## Các dòng sai trong diff và hậu quả

1. **Dòng `+  const today = now.toISOString().slice(0, 10);`**
   - Dùng `toISOString()` để lấy ngày theo múi giờ UTC thay vì lấy ngày hiện tại theo giờ máy bằng hàm `todayLocal(now)`.
   - Hậu quả: Khi giờ máy ở múi giờ lệch UTC bị khác ngày so với UTC (ví dụ giờ Việt Nam từ 00:00 đến trước 07:00 sáng hoặc giờ New York buổi tối), `today` bị lệch 1 ngày; cụ thể lúc 06:30 ngày 08/12 giờ Việt Nam (23:30 ngày 07/12 UTC), mục "Hôm nay cần xong" hiện sai sang việc ngày 07/12 (`T2`, `T5`) thay vì ngày 08/12 (`T4`, `T6`).

2. **Dòng `+  return tasks.filter(t => t.due === today);`**
   - Thiếu điều kiện kiểm tra việc chưa hoàn thành (`!t.done`) theo đúng định nghĩa "việc chưa xong và có hạn đúng bằng ngày hôm nay".
   - Hậu quả: Các việc có hạn hôm nay nhưng đã làm xong (`done: true`) vẫn bị trả về trong danh sách; cụ thể lúc 09:00 ngày 07/12, hàm trả về thừa `T5` ("Đặt phòng họp", `done: true`) cùng với `T2`, thay vì chỉ trả về `T2`.

## Cách sửa

```js
function dueToday(tasks, now) {
  const today = todayLocal(now);
  return tasks.filter(t => !t.done && t.due === today);
}
```
