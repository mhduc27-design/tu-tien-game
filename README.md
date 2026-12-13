# ⛰️ Tu Tiên · Dã Ngưu Thôn

Web-game RPG Tu Tiên (Xianxia) phong cách Pixel Art, chạy trực tiếp trên trình duyệt, tối ưu khung dọc điện thoại (9:16).

## Chạy game

Mở `index.html` bằng trình duyệt (không cần build, không cần server). Trên điện thoại: mở file hoặc host tĩnh (GitHub Pages) là chơi được ngay.

## Tính năng

- **Đồ hoạ**: Pixel Art vẽ 100% bằng code trên Canvas (procedural sprite, không cần file ảnh), hiệu ứng hào quang theo cảnh giới, hạt linh khí bay thời gian thực, nhấp nháy khi trúng đòn, hiệu ứng chém kiếm / độc tố / đột phá, scanline CRT.
- **Cảnh giới**: Phàm nhân → Luyện khí (T1–T10) → Trúc Cơ → Kết Đan → Nguyên Anh → Hoá Thần (mỗi kỳ Sơ/Trung/Hậu) → **Phi Thăng**.
- **Thuộc tính**: Khí huyết, Linh lực, Thọ nguyên (hết thọ nguyên = Toạ Hoá), Thần thức (mở khu vực cấm chế + kháng khống), Tinh lực (luyện đan/luyện khí), Công kích/Phòng thủ/Chí mạng/Kháng ngũ hành.
- **Bản đồ Dã Ngưu Thôn**: 6 khu vực mở khoá theo Thần thức; săn Lợn rừng / Độc xà / Độc nhãn ưng / Bạch Yêu Lang / Ảnh Ma; hái Ngưng Khí Thảo, Trúc Cơ Quả, Hỏa Linh Quả, Kim Tinh Thảo...
- **Tiến trình đầu game**: dùng Nội đan cấp thấp *Tôi luyện thân thể* (đủ 100% mở linh căn) → hấp thụ nội đan + bế quan tăng tu vi Luyện khí T1–T10 → luyện **Trúc Cơ Đan** để đột phá.
- **HUD 5 tab**: Bản đồ · Nhân vật (đột phá) · Nhẫn trữ vật (phân loại + 8 ô trang bị: Vũ khí, Áo, Quần, Ngọc bội, Hộ uyển, Giày, Nhẫn, Bổn mệnh pháp bảo) · Công pháp (10 kỹ năng nâng cấp) · Kỹ nghệ (Luyện đan + Luyện khí, tỷ lệ thành công theo Tinh lực).
- **Chiến đấu theo lượt** có kỹ năng ngũ hành (tương khắc Kim→Mộc→Thổ→Thủy→Hỏa), độc tố, khống chế theo Thần thức, trọng thương khi thua.
- **Tự động lưu** tiến trình vào `localStorage` (mỗi 8 giây + sau mỗi hành động).

## Kỹ thuật

- 1 file `index.html` tự chứa (~63KB), không phụ thuộc backend.
- Font pixel hỗ trợ tiếng Việt: Pixelify Sans / VT323 (Google Fonts).
- Canvas nội bộ 400×300, scale theo thiết bị (DPR), `image-rendering: pixelated`.
