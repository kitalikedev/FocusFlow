# Self-report: Lê Nguyễn Thảo Anh (24090028)

| Mục | Nội dung |
| :--- | :--- |
| Họ tên | Lê Nguyễn Thảo Anh |
| MSSV | 24090028 |
| GitHub | [AnhTe0301](https://github.com/AnhTe0301) |
| Vai trò | UI/UX Designer, Frontend Developer |
| Dự án | FocusFlow, nhóm 1, lớp 24SE1, môn Web Basic (CSB25022) |

---

## Sprint 1: Đặc tả và nền tảng (05/11 – 06/11/2026)

### 1. Việc đã làm

- Tham gia họp chốt đề tài và phân vai trong nhóm (biên bản họp [Issue #23](https://github.com/kitalikedev/FocusFlow/issues/23)).
- Đóng góp ý tưởng định hướng giao diện cho sản phẩm: thiết kế giao diện trực quan, có hình nền và thư viện theme để người dùng tự do lựa chọn không gian làm việc phù hợp (ý tưởng này được nhóm chốt làm hướng phát triển chính và mở rộng thành 12 theme ở các sprint sau).
- Tìm hiểu tài liệu đặc tả dự án (`PRD`, `Architecture`, `ERD`) và chuẩn bị môi trường làm việc.

### 2. Khó khăn và cách giải quyết

- Khó khăn lúc đầu là còn chưa thống nhất chủ đề, sau khi được thầy nhận xét cả nhóm đã chốt được chủ đề cho cả nhóm

### 3. Tự đánh giá đóng góp

- Mức độ đóng góp (1 – 5): 5
- Nhận xét: Tham gia đầy đủ các buổi họp định hướng, đóng góp được ý tưởng 
---

## Sprint 2: Tính năng workspace (07/11 – 10/11/2026)

### 1. Việc đã làm

| Việc | Pull request / nơi lưu |
| :--- | :--- |
| Wireframe workspace (máy tính và điện thoại), theme Pixel Cyberpunk | [#14](https://github.com/kitalikedev/FocusFlow/pull/14), `docs/wireframes/` |

- Đề xuất bố cục tổng thể cho workspace: đặt đồng hồ ở trung tâm, gom các công cụ ở hai góc dưới màn hình trên máy tính; tối ưu trải nghiệm di động bằng cách chuyển các công cụ thành dạng bảng trượt từ dưới lên (bottom sheet). Được cả nhóm duyệt và triển khai theo wireframe.
- Đề xuất và trực tiếp thiết kế, lập trình theme **Pixel Cyberpunk** để đa dạng hóa phong cách cho thư viện theme của ứng dụng.

### 2. Khó khăn và cách giải quyết

- Khó khăn: Nhiều thành viên code giao diện song song dễ đụng file; bố cục cần hiển thị tốt trên cả desktop và mobile.
- Cách giải quyết: Chia module độc lập trong `src/features` theo quy tắc ESLint của nhóm và vẽ wireframe chi tiết cho từng loại màn hình trước khi code.

### 3. Tự đánh giá đóng góp

- Mức độ đóng góp (1 – 5): 5
- Nhận xét: Hoàn thành đúng tiến độ bộ wireframe cho 2 phiên bản pc và mobile, hiện thực thành công theme Pixel Cyberpunk.

---

## Sprint 3: Website nhiều trang (13/11 – 17/11/2026)

### 1. Việc đã làm

- Tham gia thảo luận cùng nhóm để chuyển đổi ứng dụng thành website nhiều trang (tách workspace sang `/app` và bổ sung các trang Home, Themes, Analytics, Tracking, About) nhằm đáp ứng tiêu chí của barem môn học.
- Đề xuất phương án thiết kế thanh điều hướng (menu) gọn gàng, tối ưu trải nghiệm trên thiết bị di động bằng menu 3 gạch (hamburger menu) — phương án này được áp dụng vào [PR #27](https://github.com/kitalikedev/FocusFlow/pull/27).

### 2. Khó khăn và cách giải quyết

- Khó khăn: Chuyển từ app một màn hình sang website nhiều trang dễ làm thanh điều hướng bị rối trên màn hình điện thoại nhỏ.
- Cách giải quyết: Tách riêng workspace sang `/app` và đề xuất gom gọn menu thành dạng 3 gạch (hamburger menu) trên mobile.

### 3. Tự đánh giá đóng góp

- Mức độ đóng góp (1 – 5): 5
- Nhận xét: Tích cực đóng góp ý tưởng cấu trúc website theo barem và đề xuất giải pháp điều hướng gọn gàng cho giao diện di động.

---

## Sprint 4: Giám sát, hiệu năng, dữ liệu mẫu, giao diện mới (18/11 – 20/11/2026)

### 1. Việc đã làm

| Việc | Pull request / nơi lưu |
| :--- | :--- |
| Wireframe các trang website ([#22](https://github.com/kitalikedev/FocusFlow/issues/22)) và lập trình giao diện website mới ([#34](https://github.com/kitalikedev/FocusFlow/issues/34)) | [#39](https://github.com/kitalikedev/FocusFlow/pull/39), [#42](https://github.com/kitalikedev/FocusFlow/pull/42) |

- Đề xuất và thực hiện vẽ lại wireframe cho toàn bộ các trang website; bổ sung các thành phần tăng tính tương tác ở trang chủ gồm: nút chuyển đổi giao diện sáng/tối, tính năng dùng thử timer trực tiếp và mục liên hệ.
- Lập trình giao diện website mới dựa trên bản wireframe đã thống nhất, đảm bảo giao diện đồng bộ và thay đổi linh hoạt theo theme người dùng lựa chọn.

### 2. Khó khăn và cách giải quyết

- Khó khăn: Repo chặn push thẳng lên `main` và hook Git LFS trong Codespace chặn lệnh push.
- Cách giải quyết: Tạo nhánh riêng, mở Pull Request để merge và gỡ bỏ các hook Git LFS không dùng.

### 3. Tự đánh giá đóng góp

- Mức độ đóng góp (1 – 5): 5
- Nhận xét: Đảm nhận khối lượng công việc lớn từ khâu lên ý tưởng, thiết kế wireframe đến trực tiếp lập trình giao diện mới cho toàn bộ website, giúp nâng cao tính thẩm mỹ và trải nghiệm tương tác của sản phẩm.

---

## Sprint 5: Hoàn thiện và nộp bài (21/11 – 26/11/2026)

### 1. Việc đã làm

- Đảm nhận phần **đánh giá và kiểm thử giao diện nội bộ (UI/UX review)** cho sản phẩm **FocusFlow** trong giai đoạn tổng hợp hoàn thiện dự án của nhóm (cùng lúc các thành viên khác thực hiện tối ưu Lighthouse lần 2, sửa lỗi, hoàn thiện báo cáo `README` và quay video demo).
- Trực tiếp rà soát, kiểm tra lại toàn bộ luồng trải nghiệm, độ đồng bộ màu sắc của bộ 12 theme và khả năng hiển thị responsive trên cả desktop lẫn mobile sau khi các tính năng của nhóm được gộp lại.
- Ghi nhận các điểm chưa đồng nhất về bố cục, khoảng cách và phản hồi tương tác trên giao diện để báo cho các thành viên phụ trách điều chỉnh kịp thời trước khi chốt bản nộp.

### 2. Khó khăn và cách giải quyết

- **Khó khăn:** Nhiều phần giao diện và tính năng mới được ghép lại cùng lúc nên dễ phát sinh lỗi lệch bố cục hoặc hiển thị chưa đồng đều giữa các theme và kích thước màn hình.
- **Cách giải quyết:** Đứng ở góc độ người dùng cuối để kiểm thử lần lượt từng trang (Home, Themes, Analytics, Tracking, About và `/app`) trên nhiều kích thước màn hình, liệt kê rõ các lỗi hiển thị cần chỉnh sửa để nhóm khắc phục gọn trước deadline.

### 3. Tự đánh giá đóng góp

- Mức độ đóng góp (1 – 5): 4
- Nhận xét: Hoàn thành nhiệm vụ rà soát, đánh giá giao diện nội bộ đúng tiến độ, giúp đảm bảo tính đồng bộ và thẩm mỹ cho sản phẩm trước khi nhóm nộp bài.
---

## Sprint 6: Sửa theo bản chấm thử (26/11 – 29/11/2026)

### 1. Việc đã làm

| Việc | Pull request / nơi lưu |
| :--- | :--- |
| Đánh giá chéo UI/UX nhóm PawPass lần 1 & lần 2, theo dõi đối soát và cập nhật báo cáo vào `docs/PEER_REVIEW.md` ([#65](https://github.com/kitalikedev/FocusFlow/issues/65), [#100](https://github.com/kitalikedev/FocusFlow/issues/100)) | [PawPass #23](https://github.com/iceruychi-netizen/PawPass-Hosothucung/issues/23), [PawPass PR #27](https://github.com/iceruychi-netizen/PawPass-Hosothucung/pull/27), `docs/PEER_REVIEW.md` |
| Dự họp rà soát lược đồ cơ sở dữ liệu tối 26/11 trên Discord (đủ 5 người) | Buổi 7 trong `docs/MEETING_NOTES.md` |

- **Đánh giá chéo lần 1 (27/11/2026):** Kiểm thử giao diện **PawPass** trên máy tính và điện thoại (`375px`), tổng hợp và báo cáo lỗi font chữ viết tay chưa hỗ trợ đủ dấu tiếng Việt trên 5 màn hình (`#/login`, `#/dashboard`, `#/search`, `#/pets`, `#/account`) kèm đề xuất thay thế bộ font hỗ trợ subset `vietnamese` tại [PawPass #23](https://github.com/iceruychi-netizen/PawPass-Hosothucung/issues/23).
- **Đánh giá chéo lần 2 (27/11/2026):** Kiểm thử lại toàn bộ các trang (`/`, `#/pets`, `#/search`, `#/account` và cửa sổ Thêm thú cưng) trên Laptop (Chrome) và giả lập iPhone 16 (`393 × 852 px`) theo đủ 3 tiêu chí (**Thẩm mỹ**, **Dễ dùng**, **Thân thiện**); ghi nhận 4 điểm mạnh và bổ sung 2 đề xuất cải thiện kèm ảnh chụp minh họa:
  1. Thêm tùy chọn ẩn/hiện mật khẩu tại màn hình Đăng nhập, Đăng ký và Đổi mật khẩu.
  2. Viết hoa chữ cái đầu cho các tiêu đề phụ để đồng nhất văn bản toàn trang.
- **Theo dõi phản hồi & hoàn thiện tài liệu:** Đối soát phản hồi ngày 27–28/11 của nhóm PawPass (nhóm bạn đã bổ sung checkbox *"Hiện mật khẩu"* qua [PR #27](https://github.com/iceruychi-netizen/PawPass-Hosothucung/pull/27), giải trình lý do giữ thiết kế viết thường cho tiêu đề phụ và đóng Issue #23), sau đó cập nhật toàn bộ kết quả cùng ảnh minh họa vào `docs/PEER_REVIEW.md` để đóng Issue #100.
- Tham gia họp nhóm buổi 7 trên Discord để rà soát và thống nhất lược đồ cơ sở dữ liệu cùng các thành viên.

### 2. Khó khăn và cách giải quyết

- **Khó khăn:** Ở lần đánh giá đầu tiên (27/11), nội dung góp ý mới chỉ xoay quanh một lỗi lặp lại (font chữ tiếng Việt) nên chưa bao quát đủ 3 tiêu chí theo yêu cầu bản chấm thử.
- **Cách giải quyết:** Thực hiện kiểm thử bổ sung lần 2 trên toàn bộ các trang ở cả giao diện máy tính (Chrome) và giả lập iPhone 16 (`393 × 852 px`), chụp ảnh minh họa cho từng góp ý mới, theo dõi đến khi nhóm bạn phản hồi và merge PR sửa lỗi, đồng thời cập nhật đầy đủ vào `docs/PEER_REVIEW.md`.

### 3. Tự đánh giá đóng góp

- Mức độ đóng góp (1 – 5): 5
- Nhận xét: Hoàn thành đầy đủ 2 vòng kiểm thử và đánh giá chéo UI/UX trên cả PC và Mobile theo nhận xét bản chấm thử, theo dõi đối soát đến khi nhóm bạn khắc phục và cập nhật trọn vẹn báo cáo vào repository của nhóm.
