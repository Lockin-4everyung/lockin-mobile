# LockIn - Tài liệu dự án (CO3043 · Nhóm L02_4everYung)

> **Cập nhật 24/12/2026:** Ứng dụng **LockIn v1.0.0** đã hoàn thiện triển khai trên Android 13+, phát hành APK công khai, hoàn tất kiểm thử 5 người dùng ngoài nhóm (`P02`–`P06`), giám sát Sentry + Supabase SQL và hợp nhất bản vá `v1.0.1` (`Lockin-FE#5`).
> Xem tổng hợp mới nhất tại **[GitHub Wiki](https://github.com/Lockin-4everyung/lockin-mobile/wiki)** và trang **[21. Release v1.0.0 & Evaluation](https://github.com/Lockin-4everyung/lockin-mobile/wiki/21-Release-v1.0.0-and-Evaluation)**.

## Hệ sinh thái sản phẩm (Assignment 3 - v1.0.0)

| Hạng mục | Liên kết | Ghi chú |
|---|---|---|
| **Mobile App (`Lockin-FE`)** | [Repository](https://github.com/Lockin-4everyung/Lockin-FE) · [Release APK v1.0.0](https://github.com/Lockin-4everyung/Lockin-FE/releases/tag/v1.0.0) | Expo SDK 58 / React Native 0.88 / TS, Mobile CI pass 41/41 tests |
| **Backend (`lockin-backend`)** | [Repository](https://github.com/Lockin-4everyung/lockin-backend) · [Swagger API Docs](https://lockin-backend-mgme.onrender.com/api/docs) | NestJS 11 / Prisma 6 / Supabase PostgreSQL 17 / Mailjet HTTPS / Sentry |
| **Landing Page** | [Trang giới thiệu live](https://lockin-4everyung.github.io/lockin-landing-page/) · [Repository](https://github.com/Lockin-4everyung/lockin-landing-page) | Tải APK, hướng dẫn cài đặt 4 bước Android 13+, kênh feedback |
| **Poster A0 (PDF)** | [LockIn_A0_Poster.pdf (Google Drive)](https://drive.google.com/file/d/1mL_gDE903sldg2ds9lq7CARZ9D3tbF-W/view?usp=sharing) | Khổ ISO A0 kèm mã QR tải APK & Landing Page |
| **Figma & Behance (A2)** | [Figma LockIn_MobileApp](https://www.figma.com/design/7Vm0iAHHDj2LtIL7AGjpC7/LockIn_MobileApp) · [Behance Case Study](https://www.behance.net/gallery/258989129/LockIn-Mobile-App-UIUX-Case-Study) | Thiết kế giao diện & kết quả usability test A2 |
| **GitHub Project #1** | [Board](https://github.com/orgs/Lockin-4everyung/projects/1/views/1) · [All Tasks](https://github.com/orgs/Lockin-4everyung/projects/1/views/2) | 19/20 task `lockin-mobile` Done; `Lockin-FE#1` đã sửa (`PR #5`) |
| **User Testing & Monitoring** | [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSeymKfYuWzOMaqU557EviiTlY2Ij6vxWmzIYd8Z4J3fXWtKWQ/viewform) · [Drive `MobileAppp`](https://drive.google.com/drive/folders/1Cf6MeFAtNHUrylF5VjWRe4waSCYhXzD7) · [`Monitoring-Evidence`](https://drive.google.com/drive/folders/1fqgP4Zy8EokjHHTTlLeBLdD8ZOAClSef?usp=sharing) | 5 tester ngoài nhóm (100% tác vụ, Usability 4,30/5, Reliability 4,60/5), Sentry 0 errors |

---

## Lưu trữ giai đoạn Assignment 1 (20/10/2026)

Repo này lưu giữ toàn bộ tài liệu nghiên cứu sản phẩm (Product Discovery), khảo sát nền (đã mở rộng từ 12 lên **19 phản hồi** trên [Wiki Survey Summary](https://github.com/Lockin-4everyung/lockin-mobile/wiki/Survey-Summary)), đặc tả kiến trúc ban đầu và nguồn Wiki của dự án.

## Làm việc với bộ tài liệu

- Nguồn chuẩn: Markdown trong docs/wiki; research aggregate trong docs/research.
- Kiểm tra liên kết, ID, số liệu và backlog: python scripts/check_docs.py
- Xuất bộ Wiki để review/upload: python scripts/export_wiki.py
- Bộ xuất hiện tại: dist/wiki và dist/LockIn-Assignment1-Wiki.zip, đều local/ignored.
- [Hướng dẫn đưa lên GitHub](docs/PUBLISHING.md). Export chỉ tạo thư mục dist/wiki local; không push hoặc thay đổi GitHub.
- [Backlog CSV](planning/backlog.csv), [mốc công việc](planning/milestones.csv), [những sửa đổi](docs/REVIEW-NOTES.md).
- [Đối tượng GitHub đã tạo](planning/github/published-state.json): issue URL, milestone và Project item thật. [Phân công nhóm](planning/team.json) được xác nhận ngày 20/10/2026; các task code/QA phần mềm còn trống, deadline chưa tự đặt.
