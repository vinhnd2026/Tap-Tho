# Tập Thở

Trang HTML tập thở tiếng Việt, tự chứa trong một file `index.html` (không thư viện ngoài, mở offline được).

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

## Bài tập

1. Thở đan điền 5–6 (hít 5 giây, thở 6 giây)
2. Thở chậm 6 hơi/phút (5–5)
3. Thở hộp 4–4–4–4
4. Thở 4–7–8
5. Đếm hơi thở 1–10 rồi quay lại
6. Dẫn khí Tiểu chu thiên (8 điểm, đếm giây từng điểm, đếm vòng)
7. Co–thả cơ sàn chậu (co kèm thả lỏng sâu)
8. Thổ nạp thu công 30 hơi

Mỗi bài ghi rõ nguồn: phần nào theo sách cổ Trung Hoa (Tố Nữ Kinh, Ngọc Phòng Bí Quyết/Y Tâm Phương, Đạo gia tiểu chu thiên) và phần nào là bài tập hiện đại (thở hộp, 4–7–8, co–thả cơ sàn chậu, thở cơ hoành). Không gán bài hiện đại cho sách cổ.

## Chạy offline

Tải `index.html` về và mở bằng trình duyệt, hoặc:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```
