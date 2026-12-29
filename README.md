# Kho Trắc Nghiệm Đo Lường & Cảm Biến — HCMUTE (`SEME431744`)

Web tĩnh chuẩn GitHub Pages (HTML/CSS/JS thuần, chạy mượt 100% offline không cần backend hay CDN toán học) được thiết kế đồng bộ với [`may-dien-quiz`](https://tranvantuantu7726-hue.github.io/may-dien-quiz/).

## Nội dung & Tính năng chính
- **702 câu hỏi / 13 thẻ chuyên đề:**
  - **Đề Thi Mẫu `SEME431744` (HK1 2022–2023):** đúng 50 câu / 75 phút (`17 LT Đo lường + 8 LT Cảm biến + 25 Tính toán chùm`), đã kiểm chứng toàn bộ bằng Python (quy ước `2,22` bán kỳ / `1,11` toàn kỳ).
  - **12 chuyên đề riêng biệt (`C1`–`C12`):** 652 câu hỏi bao phủ phần Đo lường (`C1–6`) và Cảm biến (`C7–12`), **đã gộp thêm 17 câu tính toán + chùm 3 câu Cầu Schering từ `Đề Thi Giữa Kỳ 24–25 (MESE431744, Đề 357)`**, kèm 130 công thức SVG UTF-8 sạch và 9 hình sơ đồ PNG.
- **Đặc thù môn Đo lường & Cảm biến:**
  - **14 sơ đồ SVG** tương thích Light/Dark mode (Shunt Ayrton bán kỳ, Vôn kế AC cầu có `R₀`, VOM đa năng, sai số nội trở vôn kế, Ôm kế nối tiếp & đơn giản, V–A mắc trước, cầu chia dòng, Wheatstone không cân bằng, Maxwell cân bằng, **Schering cân bằng**, 2 Watt kế 3 pha, màn hình Dao động ký **Lissajous X–Y**, cầu Wheatstone RTD).
  - **Gom nhóm bài toán chùm** và **giữ liền chùm** khi xáo câu hỏi.
  - **Chấm điểm tách bạch** 3 mảng (`LT Đo lường`, `LT Cảm biến`, `Tính toán / Chùm`).
  - **Ngăn kéo Công thức C1–12 & 10 Bẫy hay mất điểm** (tự khóa khi bật chế độ *Thi nghiêm túc không tài liệu*).
  - **Mẹo nhớ không tài liệu** + **Cảnh báo hiệu đính câu lỗi nguồn** (có nút *Xem bản đề gốc* trong `⚙ Tùy chỉnh`).
  - **Chế độ Ôn lại câu từng làm sai** lưu trong `localStorage`, phím tắt bàn phím (`A–D`/`1–4`, `←/→`, `F`).

## Đưa lên GitHub Pages trong 1 phút
```bash
git init
git add .
git commit -m "Initial DLCB HCMUTE quiz web app"
git branch -M main
git remote add origin https://github.com/tranvantuantu7726-hue/do-luong-cam-bien-quiz.git
git push -u origin main
```
Sau đó vào **Settings → Pages → Build and deployment → Source: `Deploy from a branch` → Branch: `main` / `(root)` → Save**.
