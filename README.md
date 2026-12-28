# Thư viện Tạ Quang Bửu 3D

Mô hình 3D Thư viện Tạ Quang Bửu và khuôn viên xung quanh, chạy trực tiếp trong trình duyệt.

## Cách chạy nhanh

Cần Chrome hoặc Edge. Nên bật tăng tốc phần cứng (Cài đặt → Hệ thống → "Sử dụng tăng tốc phần cứng") để trang dùng card đồ họa của máy.

**Windows (PowerShell):**

```powershell
git clone https://github.com/congngoc308/DHMT.git; start DHMT\index.html
```

**macOS / Linux:**

```sh
git clone https://github.com/congngoc308/DHMT.git && open DHMT/index.html   # Linux: xdg-open DHMT/index.html
```

Không dùng git: tải mã nguồn dạng zip từ trang repo, giải nén, rồi mở `index.html` bằng Chrome hoặc Edge.

## Điều khiển

- Thanh dưới cùng: chọn góc nhìn, thời điểm trong ngày, và mức đồ họa (phím số 1–9 và 0 tương ứng).
- Kéo chuột để xoay mô hình.
- Chế độ **Tự đi bộ**: di chuyển bằng phím (xem gợi ý hiện ở góc phải màn hình), Shift để chạy, Space để nhảy, Alt để hiện chuột.

## Cấu trúc

- `index.html`: toàn bộ trang, đã gói sẵn giao diện, engine 3D, React và font. Không cần cài thêm gì, không cần build.

Tệp này xuất từ artifact "Thư viện Tạ Quang Bửu 3D" trên claude.ai. Muốn cập nhật, xuất lại bản HTML mới và thay `index.html`.
