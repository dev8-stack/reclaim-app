# Hướng dẫn sử dụng Reclaim

[English](GUIDE.md) · [Trang chính](README.md)

**Mục lục:** [Cài đặt](#cài-đặt) · [Tổng quan](#tổng-quan) · [Dọn dẹp](#dọn-dẹp) · [Gỡ ứng dụng](#gỡ-ứng-dụng) · [Khởi động](#khởi-động) · [Dung lượng](#dung-lượng) · [Sức khoẻ](#sức-khoẻ) · [Lấy lại thứ đã xoá](#lấy-lại-thứ-đã-xoá) · [Cập nhật Reclaim](#cập-nhật-reclaim) · [Gỡ Reclaim](#gỡ-reclaim)

## Cài đặt

1. Tải tệp `Reclaim-Setup-…-x64.exe` ở [trang tải](https://github.com/dev8-stack/reclaim-app/releases/latest).
2. Mở tệp vừa tải. Nếu Windows hiện khung xanh "Windows protected your PC", bấm **More info**, rồi **Run anyway**. Windows cảnh báo vì bộ cài chưa có chữ ký số.
3. Windows hỏi quyền quản trị: bấm **Yes**. Sau đó làm theo bộ cài.

Không có nút **Run anyway**, hoặc Windows chặn hẳn? Máy đang bật Smart App Control hoặc do công ty quản lý. Đừng tắt lớp bảo vệ của máy chỉ để cài Reclaim; hãy đợi bản có chữ ký số.

<details><summary>Kiểm tra tệp tải về còn nguyên vẹn (không bắt buộc)</summary>

Mở PowerShell trong thư mục chứa tệp và chạy lệnh dưới, rồi so kết quả với mã SHA-256 ghi ở trang tải:

```powershell
Get-FileHash .\Reclaim-Setup-*-x64.exe
```
</details>

## Tổng quan

Mở Reclaim là thấy màn này. Reclaim kiểm bốn việc: rác, ứng dụng tự chạy, sức khoẻ máy và bản ghi gỡ cài bị hỏng. Bước này chỉ đọc, không thay đổi gì.

![Tổng quan](images/vi/1-overview.png)

Bấm vào một dòng để mở đúng màn xử lý việc đó.

## Dọn dẹp

![Dọn dẹp](images/vi/2-cleanup.png)

1. Xem danh sách. Mục an toàn được chọn sẵn; mục nào có điều cần biết thì ghi ngay bên dưới.
2. Bỏ chọn mục muốn giữ.
3. Bấm nút **Dọn …** và xác nhận.

> **Dọn dẹp xoá hẳn, không lấy lại được.** Mục **Thùng rác** không được chọn sẵn: dọn nó là mất cả những thứ Reclaim đang giữ để khôi phục.

Reclaim không đụng tới cookie, lịch sử và mật khẩu của trình duyệt.

## Gỡ ứng dụng

Vào **Công cụ** → **Gỡ ứng dụng**.

![Gỡ ứng dụng](images/vi/3-uninstall.png)

1. Chọn ứng dụng ở cột trái. Reclaim liệt kê những gì sẽ xoá.
2. Xem thẻ **Sẽ xoá**. Thẻ **Chỉ trùng tên** là những mục có cùng tên nhưng chưa chắc thuộc về ứng dụng đó, nên không được chọn sẵn. Không chắc thì để nguyên.
3. Bấm **Gỡ … mục** và xác nhận. Trình gỡ của chính ứng dụng chạy trước, sau đó Reclaim dọn phần còn sót.

Ứng dụng đã gỡ bằng trình gỡ của hãng thì phải cài lại nếu muốn dùng tiếp.

## Khởi động

Vào **Công cụ** → **Khởi động** để xem ứng dụng nào tự chạy khi đăng nhập.

![Khởi động](images/vi/4-startup.png)

Gạt công tắc để tắt. Ứng dụng vẫn còn và vẫn mở được như thường, chỉ không tự chạy nữa. Gạt lại lúc nào cũng được.

## Dung lượng

Vào **Công cụ** → **Dung lượng**, chọn ổ đĩa hoặc thư mục rồi bấm **Quét**.

![Dung lượng](images/vi/5-disk.png)

Ô càng lớn thì chiếm càng nhiều chỗ. **Tệp lớn** và **Tệp trùng** giúp tìm thứ có thể bỏ. Tệp xoá ở đây vào Thùng rác, trừ khi chọn xoá vĩnh viễn.

## Sức khoẻ

Vào **Công cụ** → **Sức khoẻ** để xem ổ đĩa, pin, bảo mật Windows và lỗi hệ thống gần đây. Màn này chỉ báo tình trạng, không sửa gì.

## Lấy lại thứ đã xoá

Mở **Lịch sử**, chọn lần thay đổi, xem mục nào khôi phục được, rồi bấm **Khôi phục**.

![Lịch sử](images/vi/6-history.png)

| Lấy lại được | Không lấy lại được |
|---|---|
| Ứng dụng đã tắt khởi động | Rác đã dọn |
| Tệp còn trong Thùng rác | Tệp đã chọn xoá vĩnh viễn |
| Thiết lập Reclaim đã sao lưu khi gỡ ứng dụng | Phần do trình gỡ của hãng xoá |

## Vì sao có nút hình khiên?

Việc đó thay đổi phần chung của máy nên cần quyền quản trị. Windows hỏi trước, rồi Reclaim mở lại ở đúng màn. Chưa có gì thay đổi cho tới khi xác nhận trong Reclaim.

## Cập nhật Reclaim

Mở **Cài đặt** → **Kiểm tra bản mới**. Có bản mới thì bấm **Mở trang tải**, đóng Reclaim, tải bộ cài và cài đè lên. Thiết lập và lịch sử được giữ nguyên.

Bật **Tự báo khi có bản mới** thì Reclaim hỏi GitHub mỗi lần mở. Reclaim không tự tải và không tự cài.

## Gỡ Reclaim

Mở **Settings** của Windows → **Apps** → **Installed apps** → **Reclaim** → **Uninstall**. Bản sao lưu để khôi phục được giữ lại trong thư mục `C:\ProgramData\Reclaim`; thiết lập ở `%LocalAppData%\Reclaim`. Không cần nữa thì xoá hai thư mục đó.

## Cần giúp?

Mục **Trợ giúp** trong Reclaim trả lời những câu hay gặp. Còn vướng thì gửi ảnh chụp màn hình tới [phuong.dev8@outlook.com](mailto:phuong.dev8@outlook.com) hoặc Telegram [@lunariovn](https://t.me/lunariovn).
