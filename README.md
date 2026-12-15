# Tập Thở &amp; Yoga

Trang HTML tập thở và yoga tiếng Việt, tự chứa trong một file `index.html` (không thư viện ngoài, mở offline được; voice dùng giọng đọc của trình duyệt).

Live: https://vinhhsk.io.vn/Tap-Tho/

## Tính năng đếm

- Đếm giây từng pha thở (hít / giữ / thở), số đếm to ở giữa vòng tròn
- Vòng tròn phình–xẹp đồng bộ đúng pha, vòng tiến trình của cả buổi
- Đếm vòng/hiệp, tổng thời gian đã tập và còn lại
- Chọn thời lượng 1/3/5/10 phút hoặc số vòng/hiệp tuỳ bài
- Bắt đầu / tạm dừng / tiếp tục / làm lại (phím Space cũng dùng được)
- Âm báo nhẹ bằng WebAudio, rung khi đổi pha trên điện thoại (tắt/mở được)
- Lịch sử, số buổi hôm nay, ngày liên tiếp (streak) lưu bằng localStorage
- Hỗ trợ `prefers-reduced-motion`

## Bài tập thở

1. Thở đan điền 5–6 (hít 5 giây, thở 6 giây)
2. Thở chậm 6 hơi/phút (5–5)
3. Thở hộp 4–4–4–4
4. Thở 4–7–8
5. Đếm hơi thở 1–10 rồi quay lại
6. Dẫn khí Tiểu chu thiên (8 điểm, đếm giây từng điểm, đếm vòng)
7. Co–thả cơ sàn chậu (co kèm thả lỏng sâu)
8. Thổ nạp thu công 30 hơi

Mỗi bài ghi rõ nguồn theo cách tập dưỡng sinh, khí công truyền thống hoặc bài tập thở hiện đại. Nhịp đếm giây là cách diễn giải của trang này.

## Góc Yoga

- Bài 1: Yoga toàn thân, giãn và khỏe — khoảng 24 phút, 51 bước, đếm ngược từng tư thế, bước trước/bước sau, tạm dừng/tiếp tục, hình minh họa nét đơn giản vẽ mới.
- Lời dẫn voice tiếng Việt bằng giọng đọc của trình duyệt (`vi-VN`), tự chọn giọng tiếng Việt nếu máy có, bật/tắt và chỉnh tốc độ đọc được; máy không có giọng tiếng Việt thì vẫn hiện đầy đủ chữ lời dẫn.
- Bản chuyển thể tiếng Việt theo trình tự của bài “20 Min Full Body Yoga | Daily Stretch &amp; Strength Flow” của kênh Yoga With Tim: https://www.youtube.com/watch?v=KH4wsnPdti0 — lời dẫn được viết lại, không phải bản dịch nguyên văn; thời gian từng bước là ước lượng theo mốc của bài gốc.

## Chạy offline

Tải `index.html` về và mở bằng trình duyệt, hoặc:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```
