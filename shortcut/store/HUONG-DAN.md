# Shortcut – tài liệu Google Play

Ứng dụng: **com.bluechip.shortcut** (bản Play, publicFree). Tất cả file trong thư mục này.

| Mục trong Play Console | File / giá trị |
|---|---|
| Biểu tượng ứng dụng (512 × 512) | `icon-512.png` |
| Hình ảnh nổi bật (1024 × 500), theo ngôn ngữ | `feature-<ngôn ngữ>.png` |
| Ảnh chụp màn hình điện thoại (1080 × 1920), 4 ảnh mỗi ngôn ngữ | `screens/<ngôn ngữ>-1..4.png` |
| Tên ứng dụng / Mô tả ngắn / Mô tả đầy đủ (12 ngôn ngữ) | `play-listings.json` (`title`, `short`, `full`) |
| Chính sách quyền riêng tư | https://bluechiplta.github.io/shortcut/privacy.html |
| Trang web nhà phát triển (cho app-ads.txt) | https://bluechiplta.github.io |
| Email liên hệ | bluechiplta.dev@gmail.com |
| Danh mục | Công cụ (Tools) |

Ngôn ngữ (mã Play): en-US, vi, es-ES, pt-BR, fr-FR, de-DE, ru-RU, id, hi-IN, th, ja-JP, ko-KR.

Ảnh chụp: 1) Tạo bằng AI (kết quả thật) 2) Thư viện 3) Chi tiết một mẫu 4) Kiểm tra sức khoẻ.

## Khai báo cần điền
- **Quảng cáo:** Có (AdMob).
- **Mua trong ứng dụng:** Có – `premium_monthly`, `premium_yearly` (gói thuê bao), `premium_lifetime` (một lần).
- **Data safety** (theo trang chính sách): mã quảng cáo + tương tác + chẩn đoán (AdMob, Firebase); văn bản người dùng nhập khi dùng Tạo bằng AI/Hỏi AI được gửi đi để xử lý, không lưu; mã nhận dạng ẩn danh của ứng dụng; dữ liệu mã hoá khi truyền; không bán dữ liệu.
- **Dịch vụ trợ năng (Accessibility):** khai báo trong Nội dung ứng dụng; mô tả: thực hiện thao tác (khoá màn hình, về Home, chụp màn hình, chạm) theo Shortcut người dùng tự tạo; không thu thập nội dung màn hình. Có màn hình giải thích trong app trước khi bật.
- **Đối tượng:** 13+ (không hướng tới trẻ em).

## Sau khi tạo app trên Play Console
1. Mời `38430670-compute@developer.gserviceaccount.com` (Người dùng và quyền) với "Xem dữ liệu tài chính" + "Quản lý đơn hàng và gói thuê bao".
2. Tính toàn vẹn ứng dụng: liên kết dự án Cloud **screendistance**; gửi SHA-256 của "Chứng chỉ khoá ký ứng dụng" để gắn vào Firebase.
3. AdMob: liên kết app Shortcut với cửa hàng.

Tạo lại ảnh: `tools/store/capture.ps1` (chụp trên điện thoại) và `tools/store/make-store.ps1` trong repo Shortcut.
