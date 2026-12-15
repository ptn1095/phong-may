# Đăng ký phòng máy tính

Web xem lịch và đăng ký mượn **Phòng máy 1 (117T)** và **Phòng máy 2 (119T)**.

- Xem thời khóa biểu theo tuần, biết phòng nào đang có lớp học.
- Đăng ký mượn theo tiết, hoặc theo **giờ cụ thể** trong khung ngoài giờ học (**Nghỉ trưa** 11:25–13:35, **Cuối giờ học** 15:45–17:45; CLB 16:30–17:45 ở 117T thứ 4, thứ 5 và 119T thứ 5).
- Nếu trùng với lớp học, CLB hoặc người mượn khác thì web báo lỗi.
- Một lần đăng ký chọn được **nhiều khung giờ, nhiều ngày, nhiều tuần**: bấm ＋ Mượn trên lịch, xem lại và xác nhận từng tuần, rồi điền thông tin một lần.
- Phiếu đăng ký được lưu vào Google Sheet (cùng một mã đăng ký, mỗi khung một dòng), kèm email xác nhận cho người mượn.

![Giao diện](xem-truoc.png)

## Cấu trúc
| File | Vai trò |
|---|---|
| `index.html` | Giao diện chạy trên GitHub Pages. Gọi tới Apps Script qua biến `SCRIPT_URL` |
| `apps-script/Code.gs` | Phần xử lý trên Google Apps Script (gắn với Google Sheet) |
| `apps-script/Index.html` | Giao diện khi mở trực tiếp bằng link Apps Script (`/exec`) |

## Đổi link Apps Script
Trong `index.html`, tìm dòng `const SCRIPT_URL = '...'` và thay bằng link Web app (đuôi `/exec`).
Web app phải được triển khai với **Execute as: Me** và **Who has access: Anyone**.

## Quản lý
- Hủy lượt mượn: trong trang **DangKy** của Google Sheet, chọn Trạng thái **"Đã hủy"**.
- Đổi thời khóa biểu: sửa trang **TKB** trong Google Sheet.
- Khung ngoài giờ: là dòng **Nghỉ trưa** và **Cuối giờ học** trong trang TKB. Sửa cột Bắt đầu/Kết thúc để đổi giờ.
  Trong ô của khung này ghi `CLB` (chiếm cả khung) hoặc `CLB Robotics 16:00–17:00` (chỉ chiếm khoảng giờ đó).

## Khóa đăng ký toàn bộ (Admin)
1. Mở Google Sheet → tải lại trang → menu **🔒 Phòng máy → Đặt / đổi mật khẩu quản trị** (lần đầu bắt buộc, ≥ 6 ký tự).
2. Trên web, bấm **🔑 Quản trị** ở chân trang → nhập mật khẩu → **Khóa đăng ký toàn bộ** (có thể ghi thông báo).
3. Khi khóa: mọi người vẫn xem lịch; các tiết đã đăng ký / đã duyệt **giữ nguyên**; chỉ chặn đăng ký mới.
4. Mở lại: bấm **🔑 Quản trị → Mở đăng ký**, hoặc dùng menu **🔒 Phòng máy** trong Sheet.
Nhập sai mật khẩu 5 lần → tạm chặn 10 phút.

## Sơ đồ chỗ ngồi (`sodo.html`)
Nút **🪑 Sơ đồ chỗ ngồi** trên trang chính. Chọn phòng, chọn lớp, rồi:
- Lấy danh sách: **🔑 Dùng danh sách có sẵn** (trang *DanhSach* của bảng *Kết quả Phiếu tương tác*, cần mật khẩu quản trị), hoặc **Dán** / tải **Excel**.
- **🔤 Xếp theo tên A→Z** hoặc **🎲 Xếp ngẫu nhiên**; bấm 1 máy rồi bấm máy khác (hoặc kéo thả) để đổi chỗ.
- Bấm vào máy có học sinh: **📌 Ngồi cố định**, **🚫 Vắng hôm nay**, **📝 Ghi chú**, **↩ Bỏ ra khỏi chỗ**.
- **🙅 Không ngồi cạnh nhau**: khi xếp ngẫu nhiên máy tách các cặp này ra; ngồi gần nhau thì viền đỏ.
- **🛠 Máy hỏng**: máy đó bị bỏ qua khi xếp. Lớp đông hơn số máy thì vài máy có 2 em ngồi chung.
- **📺 Chiếu lên màn hình** (bấm tên để đánh dấu vắng), **🖨 In A4**, **⚙️ Bố cục phòng** (số dãy, số máy mỗi bàn, máy số 1 ở góc nào).
- **📅 Lớp đang học**: đọc thời khoá biểu, mở đúng lớp đang học ở phòng máy.

Sơ đồ lưu trên máy đang dùng. Khi đã nhập mật khẩu, sơ đồ lưu thêm vào trang tính **SoDo** của Google Sheet để mở trên máy khác.

**Cập nhật Apps Script (làm 1 lần):** mở Google Sheet phòng máy → *Tiện ích mở rộng → Apps Script* → dán toàn bộ `apps-script/Code.gs` mới → Lưu →
*Triển khai → Quản lý các bản triển khai* → ✏️ → *Phiên bản: Phiên bản mới* → *Triển khai*. Lần đầu Google hỏi quyền mở bảng *Kết quả Phiếu tương tác*: chọn *Cho phép*.
