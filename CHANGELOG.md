# Changelog

Mọi thay đổi đáng chú ý của profile README `tehasoftware/tehasoftware` được ghi tại đây.
Phiên bản theo [SemVer](https://semver.org/).

## [1.1.0] — 2026-12-10
Thiết kế lại toàn bộ giao diện profile theo phong cách sinh động hơn (tham khảo profile hasoftware, không sao chép).

### Thay đổi
- Header đổi sang kiểu `venom` (capsule-render) nền tím than, chữ cyan, hiệu ứng lấp lánh; dòng chữ gõ động font Fira Code.
- Hàng badge: GitHub, Projects, lượt xem profile (có sẵn mẫu Telegram/Facebook trong comment HTML để bật khi có link).
- Đường kẻ phân cách cầu vồng chuyển động giữa các mục.
- **About TEHA**: bảng thông tin (Team, Based in, We build, Approach, Motto, Open to) kèm ảnh động pixel-art phòng làm việc bên phải.
- **Tech Stack**: hàng logo vẽ tay chuyển động (JS, Python, VS Code, Vue, Node.js, Git, React, Android, GitHub) + hàng badge phẳng nền tối cho các công nghệ còn lại.
- **GitHub Summary**: thẻ stats (github-readme-stats-fast) + streak đặt cạnh nhau, thẻ profile-details có biểu đồ đóng góp theo theme tối.
- Footer sóng cùng tông màu + lời cảm ơn.

### Gỡ bỏ
- Bảng "What we do", khối code giới thiệu, icon skillicons, thẻ ngôn ngữ (đang trống vì tài khoản mới) và biểu đồ ghchart (ô trắng chói trên nền tối).

### Lưu ý / Việc cần làm
- Đã render thử qua GitHub Markdown API và kiểm tra mọi URL ảnh trả 200.
- Thông tin trong bảng About và tech stack là giả định chung — sửa lại cho đúng; thêm link mạng xã hội bằng cách bỏ comment mẫu trong hàng badge.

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
