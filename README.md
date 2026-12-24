<div align="center">

<img src="media/icon.png" alt="" width="112" />

# CmdPocket

Năm tiện ích bạn dùng mỗi ngày trên Mac, gọn trong một icon thanh menu.<br />
Lúc không dùng, nó không tốn lấy một chút CPU nào.

[Tải cho Mac](../../releases/latest) &nbsp;·&nbsp; [Thử ngay trên web](https://cmdpocket.pages.dev) &nbsp;·&nbsp; [Ghi chú phát hành](../../releases) &nbsp;·&nbsp; [Phím tắt](#phím-tắt-mặc-định)

[![Bản mới nhất](https://img.shields.io/github/v/release/heintruong/CmdPocket-releases?style=flat-square&color=f97316&label=b%E1%BA%A3n%20m%E1%BB%9Bi)](../../releases/latest)
[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-1c1d21?style=flat-square&logo=apple&logoColor=white)](#cài-đặt)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-arm64-1c1d21?style=flat-square)](#cài-đặt)
[![Dung lượng](https://img.shields.io/badge/dung_l%C6%B0%E1%BB%A3ng-~2_MB-1c1d21?style=flat-square)](#hiệu-năng)
[![MIT](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](LICENSE)

<br />

<img src="media/popover.png" alt="Menu CmdPocket trên thanh menu macOS: các nhóm Cửa sổ, Chuyển cửa sổ, Chụp màn hình và Giữ máy thức, mỗi mục có icon tròn và phím tắt bên phải" width="340" />

</div>

## Có gì bên trong

| | Module | Làm gì |
|---|---|---|
| 🪟 | **Cửa sổ** | Chia nửa, góc, phóng to, căn giữa, chuyển màn hình. Xếp chồng chéo, chia cột rồi xếp phần còn lại, đổi chỗ trong chồng. |
| 🔀 | **Chuyển cửa sổ** | ⌘Tab theo từng **cửa sổ** (có ảnh thu nhỏ), hoặc vuốt ngang 3 ngón trên trackpad. |
| ✂️ | **Finder** | ⌘X cắt file, ⌘V chuyển vào thư mục đang mở, như trên Windows. |
| 📸 | **Chụp màn hình** | Kéo chọn vùng, thêm mũi tên / khung / chữ / làm mờ, ⌘C là ảnh PNG nằm sẵn trong clipboard. |
| ☕ | **Giữ máy thức** | Giữ màn hình sáng; hoặc gập nắp mà máy vẫn chạy (màn hình tắt, nhạc và tải file không dừng). |
| 🔑 | **Mã 2FA** | Mã xác thực 2 bước ngay trên Mac, mở bằng Touch ID. Thêm từ ảnh QR, camera hoặc mã xuất từ Google Authenticator. |

Mỗi module bật/tắt riêng. Module tắt thì không chạy gì và phím tắt của nó trả lại cho hệ thống.
Giao diện tiếng Việt, tự chuyển sang tiếng Anh khi ngôn ngữ hệ thống không phải tiếng Việt.

## Xem nhanh

### Chia cột rồi xếp chồng phần còn lại

⌃⌥→ đưa một cửa sổ thành cột, ⌃⌥[ xếp chồng các cửa sổ khác. ⌃⌥= / ⌃⌥- hoặc kéo mép cột để chỉnh tỉ lệ,
cụm cửa sổ tự co giãn theo. Các cửa sổ xếp chéo, lệch nhau ít nhất 48 pt, nên cửa sổ nào cũng chừa một góc để click,
kể cả khi bạn đưa cửa sổ phía sau lên trước. Trên màn hình lớn, cửa sổ dừng ở 1440 × 900 pt và chồng trải từ góc này
sang góc đối diện. Kích thước tối đa và mép lộ ra chỉnh được trong **Cài đặt › Cửa sổ**.

<p align="center"><img src="media/cascade.gif" alt="Một cửa sổ được đưa thành cột bên phải, các cửa sổ còn lại xếp chồng ở phần còn lại; kéo mép cột thì cụm cửa sổ co giãn theo" width="860" /></p>

### ⌘Tab theo từng cửa sổ

Ảnh thu nhỏ hiện ngay từ lần mở thứ hai, bảng mở ra ở màn hình đang có chuột. Vuốt ngang 3 ngón cũng mở được,
với thứ tự cửa sổ cố định và dừng ở hai đầu.

<p align="center"><img src="media/alttab.gif" alt="Bảng chuyển cửa sổ với ảnh thu nhỏ của từng cửa sổ, ô chọn di chuyển qua từng cửa sổ rồi đưa cửa sổ được chọn lên trước" width="860" /></p>

### Chụp màn hình không có cửa sổ xem trước

⌘⇧1, kéo vùng, thêm chú thích, ⌘C là xong. Không có ảnh xem trước bật lên phải đóng.

<p align="center"><img src="media/screenshot.gif" alt="Chọn một vùng màn hình, thêm mũi tên đỏ và chữ Quan trọng, bấm ⌘C rồi dán ảnh vào một cửa sổ khác" width="860" /></p>

### Cắt / dán file trong Finder

<p align="center"><img src="media/finder.gif" alt="Chọn hai file trong Finder, ⌘X hiện thông báo Đã cắt 2 mục, ⌘V trong thư mục khác hiện Đã chuyển 2 mục" width="860" /></p>

## Hiệu năng

CmdPocket viết bằng Swift/AppKit thuần, không Electron, không chạy nền khi bạn không dùng.

| | Đo trên MacBook Apple Silicon |
|---|---|
| CPU lúc rảnh | **0.0%**, không đánh thức CPU định kỳ |
| Bộ nhớ (cột "Bộ nhớ" trong Activity Monitor) | khoảng 15–30 MB |
| Dung lượng app | khoảng 2 MB |
| Chia cửa sổ | 2–7 ms |
| Mở bảng ⌘Tab | 3–20 ms |
| Mở vùng chụp màn hình | khoảng 40 ms |
| Mở menu | khoảng 50–65 ms |

## Riêng tư

CmdPocket chỉ lên mạng khi bạn bấm **Kiểm tra cập nhật…** (hỏi GitHub bản mới nhất và tải về): không theo dõi, không tài khoản, không tự gửi dữ liệu đi đâu.
Ảnh chụp và ảnh thu nhỏ cửa sổ chỉ nằm trong bộ nhớ hoặc thư mục bạn chọn lưu.
Mã 2FA được mã hoá bằng khoá trong Secure Enclave của chính máy này, chỉ mở được bằng Touch ID hoặc mật khẩu máy, và tự khoá sau 90 giây.

## Cài đặt

1. Tải `CmdPocket.zip` ở trang [Releases](../../releases/latest), giải nén, kéo `CmdPocket.app` vào **Applications**.
2. App ký bằng chứng chỉ tự ký, chưa notarize với Apple, nên lần đầu macOS sẽ chặn. Mở app một lần, rồi vào
   **Cài đặt hệ thống › Quyền riêng tư & Bảo mật**, bấm **Vẫn mở** ở dòng nói về CmdPocket. Chỉ cần làm một lần.
3. Cấp quyền **Trợ năng** (phím tắt, cửa sổ), **Ghi màn hình** (chụp màn hình) và **Camera** (quét mã QR 2FA) khi app hỏi.
4. Icon nằm trên thanh menu. Nếu bị tai thỏ che, mở lại app từ Spotlight để vào Cài đặt.
5. Muốn dùng **Gập máy vẫn chạy**: lần đầu bật, vào **Cài đặt chung › Mục đăng nhập & tiện ích mở rộng ›
   Cho phép chạy nền** và bật CmdPocket (nhập mật khẩu quản trị).
6. Cập nhật: từ bản 1.0.7, mở menu CmdPocket › **Kiểm tra cập nhật…**. App tự tải bản mới, kiểm tra chữ ký rồi
   thay bản cũ và mở lại. Bản cũ hơn 1.0.7 thì tải tay một lần như bước 1.

<details>
<summary>Sau khi cập nhật, “Gập máy vẫn chạy” báo cần cho phép lại?</summary>

<br />

App tự ký nên sau một số bản cập nhật macOS thu hồi quyền chạy nền của trình trợ giúp. Khi menu hiện
**Cho phép / Bật lại trong Cài đặt hệ thống**: bấm vào đó, tắt rồi bật lại CmdPocket ở **Cho phép chạy nền**,
rồi bật lại công tắc. Nếu vẫn chưa được, thoát CmdPocket, mở lại và bật công tắc.

</details>

## Phím tắt mặc định

Đổi được trong **Cài đặt › Phím tắt** (trừ ⌘Tab/⌥Tab và ⌘X/⌘V của Finder).

| Hành động | Phím |
|---|---|
| Nửa trái / phải / trên / dưới | ⌃⌥← / ⌃⌥→ / ⌃⌥↑ / ⌃⌥↓ |
| Phóng to / Căn giữa | ⌃⌥↩ / ⌃⌥C |
| Góc trên trái / trên phải / dưới trái / dưới phải | ⌃⌥U / ⌃⌥I / ⌃⌥J / ⌃⌥K |
| Khôi phục khung cũ | ⌃⌥⌫ |
| Sang màn hình kế / trước | ⌥⌘→ / ⌥⌘← |
| Xếp chồng từ trên trái / từ dưới phải | ⌃⌥[ / ⌃⌥] |
| Cột dọc rộng hơn / hẹp hơn (sau khi xếp chồng; hoặc kéo mép cột) | ⌃⌥= / ⌃⌥- |
| Đổi chỗ với cửa sổ trên / dưới | ⌃⌥⇧↑ / ⌃⌥⇧↓ |
| Mở trình chuyển cửa sổ | ⌘Tab (hoặc ⌥Tab, chọn trong Cài đặt) |
| Cắt / chuyển file trong Finder | ⌘X / ⌘V |
| Chụp vùng màn hình | ⌘⇧1 |

## Gỡ cài đặt

1. Nếu đã dùng **Gập máy vẫn chạy**: tắt công tắc, rồi tắt CmdPocket ở **Cho phép chạy nền**.
2. Thoát CmdPocket và kéo `CmdPocket.app` vào Thùng rác.
3. Muốn không để lại gì: xoá `~/Library/Logs/CmdPocket`, `~/Library/Application Support/CmdPocket` (kho mã 2FA)
   và `~/Library/Preferences/com.heintruong.cmdpocket.plist`.

## Giấy phép

CmdPocket **miễn phí, mã nguồn mở** theo giấy phép [MIT](LICENSE). Mã nguồn: [heintruong/CmdPocket](https://github.com/heintruong/CmdPocket).
Repo này chỉ chứa bản phát hành.

<br />

<div align="center">
<sub>Nhẹ trước, đẹp sau.</sub>
</div>
