# CmdPocket

<img src="media/popover.png" alt="Menu CmdPocket trên thanh menu" width="300" align="right">

App menu bar gọn nhẹ cho macOS: 5 tiện ích hay dùng trong một icon, nghỉ là không tốn CPU (0.0 %).
Giao diện tiếng Việt (tiếng Anh khi ngôn ngữ hệ thống không phải tiếng Việt). Mỗi module bật/tắt riêng;
module tắt thì không tốn gì và phím tắt của nó trả lại cho hệ thống.

**[⬇ Tải bản mới nhất](../../releases/latest)** · macOS 14+ · Apple Silicon · 1.2 MB · miễn phí

| Module | Làm gì |
|---|---|
| Cửa sổ | Chia nửa, góc, phóng to, căn giữa, chuyển màn hình; xếp chồng (cascade) và đổi chỗ trong chồng. |
| Chuyển cửa sổ | ⌘Tab theo từng **cửa sổ** (có ảnh thu nhỏ), tuỳ chọn vuốt 3 ngón trên trackpad. |
| Finder | ⌘X cắt file, ⌘V chuyển vào thư mục đang mở. |
| Chụp màn hình | Chọn vùng, chú thích (bút, mũi tên, khung, chữ, làm mờ), ⌘C chép PNG / ⌘S lưu. |
| Giữ máy thức | Giữ màn hình sáng; giữ máy chạy khi gập nắp (kể cả không cắm màn ngoài). |

<br clear="right">

## Xem nhanh

**Chia cột rồi xếp chồng phần còn lại** — ⌃⌥→ đưa một cửa sổ thành cột, ⌃⌥[ xếp chồng các cửa sổ khác;
⌃⌥= / ⌃⌥- hoặc kéo mép cột để chỉnh tỉ lệ, cụm cửa sổ tự co giãn theo. Các cửa sổ xếp chéo, lệch nhau
32 pt (chỉnh được ở **Cài đặt › Cửa sổ › Dải lộ ra**), nên cửa sổ nào cũng chừa một góc để click.

**Vuốt 3 ngón** trên trackpad để mở trình chuyển cửa sổ: thứ tự cửa sổ cố định, bắt đầu từ cửa sổ đang dùng,
dừng ở hai đầu.

![Chia cột và xếp chồng cửa sổ](media/cascade.gif)

**⌘Tab theo từng cửa sổ** — có ảnh thu nhỏ, hiện ở màn hình đang có chuột.

![Chuyển cửa sổ bằng ⌘Tab](media/alttab.gif)

**Chụp vùng màn hình** — ⌘⇧1 kéo vùng, thêm mũi tên / chữ, ⌘C là ảnh PNG nằm sẵn trong clipboard, không có cửa sổ xem trước phải đóng.

![Chụp màn hình có chú thích](media/screenshot.gif)

**Cắt / dán file trong Finder** — ⌘X rồi ⌘V để chuyển file như trên Windows.

![Cắt và dán file trong Finder](media/finder.gif)

### Phím tắt mặc định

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

## Yêu cầu

- macOS 14 trở lên, máy Apple Silicon.

## Cài đặt

1. Tải `CmdPocket.zip` ở trang [Releases](../../releases/latest), giải nén, kéo `CmdPocket.app` vào **Applications**.
2. App ký bằng chứng chỉ tự ký, chưa notarize với Apple, nên lần đầu macOS sẽ chặn. Mở app một lần, rồi vào
   **Cài đặt hệ thống › Quyền riêng tư & Bảo mật**, bấm **Vẫn mở** ở dòng nói về CmdPocket.
3. Cấp quyền **Trợ năng** (phím tắt, cửa sổ) và **Ghi màn hình** (chụp màn hình) khi app hỏi.
4. Icon nằm trên thanh menu. Nếu bị tai thỏ che, mở lại app từ Spotlight để vào Cài đặt.
5. Muốn dùng **Gập máy vẫn chạy**: lần đầu bật, vào **Cài đặt chung › Mục đăng nhập & tiện ích mở rộng ›
   Cho phép chạy nền** và bật CmdPocket (nhập mật khẩu quản trị).
   Sau mỗi lần cập nhật CmdPocket, macOS có thể thu hồi quyền này: khi menu hiện **Cho phép / Bật lại trong Cài đặt
   hệ thống**, bấm vào đó, tắt rồi bật lại CmdPocket ở **Cho phép chạy nền**, rồi bật lại công tắc. Nếu vẫn chưa
   được, thoát CmdPocket, mở lại và bật công tắc.

Gỡ: thoát app, xoá `CmdPocket.app`.

## Điều khoản

CmdPocket là phần mềm **miễn phí, mã nguồn đóng**. Xem [LICENSE](LICENSE).
Repo này chỉ chứa bản phát hành; mã nguồn không công khai.
