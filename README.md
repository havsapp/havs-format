# H-FORMAT — Chuẩn hóa thể thức văn bản Word 1-Click

**Chuẩn hóa thể thức văn bản Word trong một lần bấm** — ứng dụng desktop và add-in Microsoft Word trên Windows: tự nhận diện 6 quy chuẩn (NĐ 30, TT 68, HD 05, HD 29, NĐ 250/2026, CV 5512), rà soát lỗi thể thức, sửa chính tả offline, kéo thả nhiều tệp `.docx`/`.doc` và tạo văn bản từ 23 mẫu dựng sẵn.

- Tải bản dùng ngay mới nhất: [Releases](../../releases/latest)
- Gửi góp ý / báo lỗi: [Issues](../../issues)

## Bản dùng ngay

- **Windows 10/11 x64** — bản portable một tệp `HFormat.exe`, giải nén là chạy, không cần cài đặt hay đăng ký.
- Xử lý **100% trên máy**, không gửi dữ liệu văn bản ra ngoài. Tệp `.docx` không cần Microsoft Word; tệp `.doc` cần Microsoft Word trên Windows để chuyển đổi.
- Gói tải về gồm `HFormat.exe`, `LICENSE`, `NOTICE`, `THIRD-PARTY-NOTICES.md`; tệp gốc không bị sửa.
- Định dạng nhận: `.docx`, `.doc`; kết quả luôn là `.docx`.

## Kiểm tra trước khi chạy

Mỗi bản phát hành kèm tệp `.zip`, tệp `.sha256` và mã SHA-256 trong ghi chú phát hành. Bản dựng chưa ký số nên Windows SmartScreen có thể cảnh báo — bấm **More info → Run anyway** sau khi đã đối chiếu SHA-256.

```powershell
Get-FileHash .\HFormat-App.zip -Algorithm SHA256
Get-Content .\HFormat-App.zip.sha256
Expand-Archive .\HFormat-App.zip -DestinationPath .\HFormat
.\HFormat\HFormat.exe
```

Kho này chỉ chứa bản dùng ngay đã đóng gói.

© 2026 HAVS · Phạm Văn Long
