# Changelog

Mọi thay đổi đáng chú ý của profile README `tehasoftware/tehasoftware` được ghi tại đây.
Phiên bản theo [SemVer](https://semver.org/).

## [1.0.1] — 2026-12-10
Sửa các thẻ thống kê GitHub bị lỗi không hiển thị.

### Sửa lỗi
- Thẻ stats / top languages (github-readme-stats.vercel.app) trả 503 và biểu đồ hoạt động (github-readme-activity-graph) trả 402 — các instance công cộng đã hết hạn mức/ngừng hoạt động, nên trên profile hiện ảnh vỡ.
- Đã thay bằng github-profile-summary-cards (profile details, stats, giờ commit theo UTC+7, ngôn ngữ theo repo và theo commit); giữ thẻ streak (demolab) vì vẫn hoạt động. Đã kiểm tra mọi URL ảnh trả 200.

## [1.0.0] — 2026-12-10
Thay template mặc định của GitHub bằng profile README hoàn chỉnh cho TEHA Software.

### Thêm mới
- `README.md`: header/footer dạng sóng (capsule-render), dòng chữ gõ động (readme-typing-svg), badge followers và lượt xem profile.
- Mục **About us** (giới thiệu + khối code mô tả nhóm), **What we do** (bảng lĩnh vực), **Tech stack** (icon skillicons.dev chia nhóm Languages / Frontend / Backend / DevOps).
- Mục **GitHub stats**: thẻ thống kê, top ngôn ngữ, streak, biểu đồ hoạt động — tự cập nhật theo tài khoản.
- Mục **Let's work together** với badge liên kết GitHub.

### Gỡ bỏ
- Template "Hi there" mặc định của GitHub.

### Lưu ý / Việc cần làm
- Ảnh stats dùng dịch vụ công cộng (vercel/demolab), đôi khi chậm hoặc lỗi tạm thời; tài khoản mới nên số liệu còn ít.
- Nội dung giới thiệu và tech stack đang để chung chung — chỉnh trong `README.md` cho đúng thực tế (thêm website, email, mạng xã hội nếu muốn).
- Chưa thêm hiệu ứng "contribution snake" vì cần GitHub Action bên thứ ba (Platane/snk); có thể bổ sung sau nếu chủ repo đồng ý.
