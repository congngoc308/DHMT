# Thư viện Tạ Quang Bửu 3D

Mô hình 3D Thư viện Tạ Quang Bửu, Hồ Tiền và khuôn viên xung quanh, làm cho môn Đồ họa máy tính ở Đại học Bách khoa Hà Nội (HUST). Chạy trực tiếp trong trình duyệt.

![Toàn cảnh Thư viện Tạ Quang Bửu buổi tối](anh/toan-canh-toi.jpg)

## Câu chuyện

Ở Bách khoa có vài chuyện mình tiếc vì chưa kịp làm, như trộm xoài hay có gái theo. Project này là chỗ để mình làm nốt những chuyện đó, ít nhất là trong mô hình.

Hiện mô hình mới có Thư viện Tạ Quang Bửu, Hồ Tiền và khuôn viên quanh đó, các khu khác chưa làm. Trong mô hình, bạn có thể đi bộ quanh thư viện, ném dép hái xoài, có gái theo, bơi ở Hồ Tiền và cưỡi cá chép. Nhân vật cũng đổi được giới tính và trang phục.

Nếu bạn cũng có điều gì tiếc vì chưa kịp làm, hoặc từng sợ không dám làm, hãy gửi cho mình qua email **congvn308@gmail.com**. Mình sẽ hiện thực hóa nó trong mô hình.

## Hình ảnh

| | |
|---|---|
| ![Mặt trước thư viện](anh/mat-truoc.jpg) | ![Sân trước buổi tối](anh/buoi-toi.jpg) |
| Mặt trước | Sân trước, buổi tối |
| ![Đi bộ góc nhìn thứ ba](anh/di-bo.jpg) | ![Chọn đồng phục Bách khoa](anh/trang-phuc.jpg) |
| Tự đi bộ | Đổi giới tính và trang phục |
| ![Hồ Tiền buổi sáng](anh/ho-tien-sang.jpg) | ![Hồ Tiền buổi tối](anh/ho-tien-toi.jpg) |
| Hồ Tiền, buổi sáng | Hồ Tiền, buổi tối |

## Hồ Tiền

Trong chế độ **Tự đi bộ**, đi xuống Hồ Tiền là nhân vật bơi được.

- **Bơi và lặn**: C để lặn (ngậm ống sậy để thở), bấm C lần nữa để ngoi lên. Space để phóng lên khỏi mặt nước.
- **Cưỡi cá chép**: bơi lại gần cá chép rồi bấm E. Shift để cá phóng nhanh, Space để cá nhảy vọt qua vũ môn, E để xuống cá.
- **Ném thia lia**: đứng trên bờ, bấm F để cầm dép, R để chuẩn bị ném, hạ tầm ngắm thấp rồi bấm chuột trái để ném là là mặt nước. Kỷ lục số lần nảy hiện ở góc trên bên phải.
- **Buổi tối**: mặt hồ phản chiếu đèn đường, có đom đóm bay và các cặp đôi bên hồ. Số "bát cẩu lương" đã ăn cũng hiện ở góc trên bên phải.

| | |
|---|---|
| ![Cưỡi cá chép trên Hồ Tiền](anh/ho-tien-cuoi-ca.jpg) | ![Cá chép nhảy vọt](anh/ho-tien-vu-mon.jpg) |
| Cưỡi cá chép | Cá chép vượt vũ môn |
| ![Lặn ngậm ống sậy](anh/ho-tien-lan.jpg) | ![Bơi ở Hồ Tiền buổi tối](anh/ho-tien-dem.jpg) |
| Lặn | Bơi buổi tối |

## Cách chạy nhanh

Cần Chrome hoặc Edge. Nên bật tăng tốc phần cứng (Cài đặt → Hệ thống → "Sử dụng tăng tốc phần cứng") để trang dùng card đồ họa của máy.

Laptop có hai card đồ họa thường để trình duyệt chạy bằng card tích hợp. Muốn dùng card rời, vào Cài đặt Windows → Hệ thống → Màn hình → Đồ họa, chọn Edge hoặc Chrome, đặt "Hiệu suất cao", rồi mở lại trình duyệt.

**Windows, không cần cài gì (Command Prompt):**

1. Bấm phím Windows, gõ `cmd`, nhấn Enter.
2. Dán dòng dưới đây rồi nhấn Enter:

```bat
cd /d %USERPROFILE%\Downloads && curl -L -o DHMT.zip https://github.com/congngoc308/DHMT/archive/refs/heads/main.zip && tar -xf DHMT.zip && start DHMT-main\index.html
```

Mô hình nằm trong thư mục `Downloads\DHMT-main`. Lần sau chỉ cần mở `index.html` trong thư mục đó. Muốn lấy bản mới nhất, chạy lại dòng lệnh trên.

**Windows, dùng Git:** máy cần có Git (tải ở https://git-scm.com/download/win). Nếu cmd báo `'git' is not recognized`, nghĩa là máy chưa có Git: dùng cách trên. Có Git rồi thì dán lần lượt:

```bat
cd /d %USERPROFILE%\Downloads
git clone https://github.com/congngoc308/DHMT.git
start DHMT\index.html
```

Muốn lấy bản mới nhất, vào thư mục `Downloads\DHMT` và chạy `git pull`.

Dùng PowerShell thì chạy: `git clone https://github.com/congngoc308/DHMT.git; start DHMT\index.html`

**macOS / Linux:**

```sh
git clone https://github.com/congngoc308/DHMT.git && open DHMT/index.html   # Linux: xdg-open DHMT/index.html
```

Không dùng git: tải mã nguồn dạng zip từ trang repo, giải nén, rồi mở `index.html` bằng Chrome hoặc Edge.

## Điều khiển

- Thanh dưới cùng: chọn góc nhìn, thời điểm trong ngày và mức đồ họa. Phím số 1–9 và 0 bấm nhanh các nút theo thứ tự.
- Kéo chuột để xoay mô hình.
- **Tự đi bộ**: di chuyển bằng phím (xem gợi ý ở góc phải màn hình), Shift để chạy, Space để nhảy, Alt để hiện chuột. Nút **Thứ nhất** và **Thứ ba** đổi góc nhìn người thứ nhất hoặc thứ ba.
- **Trộm xoài**: F để cầm hoặc cất dép, R để chuẩn bị ném, chuột trái để ném. Hết dép thì bấm E khi màn hình gợi ý "Xin dép". Số xoài đã ăn hiện ở góc trên bên phải.
- **Trang phục**: trong chế độ đi bộ, chọn nam hoặc nữ và một trong sáu bộ đồng phục Bách khoa (áo khoác, polo, thể dục, bomber, xanh trắng, lễ phục).

## Cấu trúc

- `index.html`: toàn bộ trang, đã gói sẵn giao diện, engine 3D, React và font. Không cần cài thêm gì, không cần build.
- `anh/`: ảnh chụp mô hình dùng trong README.

Tệp này xuất từ artifact "Thư viện Tạ Quang Bửu 3D" trên claude.ai. Muốn cập nhật, xuất lại bản HTML mới và thay `index.html`.
