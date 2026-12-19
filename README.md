# Tập Thở &amp; Yoga

Trang HTML tập thở và yoga tiếng Việt, tự chứa trong một file `index.html` (không thư viện ngoài, mở offline được; lời dẫn Yoga và luân xa là file mp3 giọng nam tiếng Việt trong assets/voice/, đếm ngược các bài thở khác dùng giọng đọc của trình duyệt).

Live: https://vinhhsk.io.vn/Tap-Tho/

## Tính năng đếm

- Đếm ngược giây từng pha thở (hít / giữ / thở), số đếm to ở giữa vòng tròn
- Voice tiếng Việt đọc tên pha và đếm ngược từng giây, có lựa chọn tắt loa/voice; riêng bài Khai mở luân xa (30 giây mỗi luân xa) lời dẫn huấn luyện viên và đếm ngược 5 giây cuối là file mp3 giọng nam tiếng Việt đọc chậm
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
5. Đếm ngược hơi thở 10 → 1 rồi quay lại
6. Dẫn khí Tiểu chu thiên (8 điểm, đếm giây từng điểm, đếm vòng)
7. Co–thả cơ sàn chậu (co kèm thả lỏng sâu)
8. Thổ nạp thu công 30 hơi
9. Khai mở luân xa — 7 luân xa, 20 giây mỗi luân xa, hình người thật với bảy điểm sáng dọc trục cơ thể

Mỗi bài ghi rõ nguồn theo cách tập dưỡng sinh, khí công truyền thống hoặc bài tập thở hiện đại. Nhịp đếm giây là cách diễn giải của trang này.

## Góc Yoga

- Bài 1: Yoga toàn thân, giãn và khỏe — khoảng 25 phút, 45 bước, đếm ngược từng tư thế, bước trước/bước sau, tạm dừng/tiếp tục, hình minh họa giải phẫu thật kiểu 3D trên thảm yoga xanh, sàn gỗ, thấy rõ các thớ cơ đang hoạt động (thư mục assets/, 20 hình theo nhóm tư thế, mỗi hình chỉ một người, không vướng người kề bên), kèm dòng ghi nhóm cơ của từng tư thế.
- Lời dẫn 45 bước là file mp3 giọng nam tiếng Việt (assets/voice/yoga-*.mp3), bật/tắt và chỉnh tốc độ phát được, chữ lời dẫn vẫn hiện đầy đủ.

## Chạy offline

Tải `index.html` về và mở bằng trình duyệt, hoặc:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```
