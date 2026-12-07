## Kull Aegisub Renderer 2.1.1 — sửa lỗi render với đường dẫn có dấu nháy đơn

**[⬇️ Tải KullAegisubRenderer-2.1.1.exe](https://github.com/zingky/kull-aegisub-renderer/releases/download/v2.1.1/KullAegisubRenderer-2.1.1.exe)** (~98 MB) — vẫn chỉ **một file `.exe`**, không cần cài đặt.

### 🐛 Sửa lỗi

- **“Video xem được nhưng không render được”** khi đường dẫn chứa dấu nháy đơn `'` — ví dụ thư mục `The Guy She Was Interested In Wasn't a Guy at All ov`. Trước đây filter `subtitles=...` bị cắt chuỗi ngay tại `'`, FFmpeg báo:
  ```
  Unable to open E:/.../The Guy She Was Interested In Wasnt a Guy at All.ass,format=yuv420p
  Error initializing filters
  ```
  dù file `.ass` vẫn tồn tại và preview vẫn chạy. Nay đường dẫn được escape đúng **2 tầng** của filtergraph FFmpeg (option value → cả filtergraph), nên render bình thường.
- Cùng bản sửa này xử lý luôn tên file/thư mục chứa `[ ] , ;`.
- Áp dụng cho **render chính**, **ghép intro/outro** và **render preview frame**.

### Cách dùng

1. Double-click file vừa tải. Lần đầu SmartScreen có thể cảnh báo (app chưa ký số) → **More info → Run anyway**.
2. **Lần đầu mở**, app tự giải nén `ffmpeg`, `ffprobe`, `AviSynth`, `VSFilter`, `VSFilterMod` vào `%LOCALAPPDATA%\Kull Aegisub Renderer` (~208 MB, mất vài giây). Các lần sau mở gần như tức thì.
3. File `.exe` có thể để ở bất kỳ đâu (Desktop, USB, Downloads…). Dữ liệu đã giải nén dùng chung, không cần chép kèm.

> Cần **Windows 10/11 64-bit** và **WebView2** (Windows 11 có sẵn; Windows 10 thường có sẵn theo Microsoft Edge).

### Lưu ý

- Không cần tải lại bản 2.1.0; bản 2.1.1 thay thế trực tiếp.
- Muốn gỡ: xóa file exe và thư mục `%LOCALAPPDATA%\Kull Aegisub Renderer`.
- **Icon ứng dụng** lấy từ anime 「きみが死ぬまで恋をしたい」 — *Kimi ga Shinu made Koi wo Shitai* ([kimishinu-anime.com](https://kimishinu-anime.com/)); bản quyền hình ảnh thuộc về tác giả/nhà sản xuất, không thuộc giấy phép MIT của mã nguồn.
