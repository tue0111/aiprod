# grok (Grok Imagine)
Loại: video, edit       Điều khiển: web runbook (grok.com/imagine) hoặc bot (adapter bot_file)
Giỏi: image-to-video ngắn giữ đúng ảnh gốc, chuyển động vi mô (tóc, rèm, thở), sửa ảnh nhỏ (Edit)
Dở: camera di chuyển, đổi tư thế lớn, đoạn cuối clip hay cho nhân vật quay mặt ra camera
Đầu vào: ảnh đã duyệt + prompt chuyển động       Đầu ra: MP4 6s, 1080p (1920×1088, 24fps)       Chi phí / tốc độ: 40–50s/clip

Luật dùng:
- Phim có nhân vật / bối cảnh liên tục: camera đứng yên, "Static locked-off camera, no zoom, no pan". Orbit/zoom làm phòng trôi, lộ mặt, đổi chân tay.
- Montage (clip chỉ chiếu 1,5–3s, cần thấy động): KHÔNG ép "locked static, subtle, calm" — cả đợt 17 clip ra gần như ảnh tĩnh (optical flow 0,15–0,8). Cho một kiểu máy chậm (dolly-in, trôi ngang, crane), môi trường động mạnh (gió, nước, mây, khói), một hành động nhỏ; flow đạt 1,2–5,3.
- Mở đúng ảnh đầu vào rồi mới tả. Tả sai một vật (ô không có trong ảnh) thì Grok vẽ thêm vật đó.
- Không dùng ẩn dụ thành vật được ("silk like wings" → mọc cánh thật). Không ghi hành động phá vai trò shot ("blinks" ở shot nhìn thẳng, "lifts cup to her lips" khi chỉ muốn khoảnh khắc trước khi uống).
- Chuyển tư thế liền mạch: hai clip nối, khung cuối clip 1 = khung đầu clip 2 (start + end frame). Giữ mặt tốt (SSIM khung cuối ≈ 0,97).
- Clip 4s là đủ cho montage. Chạy thử 1–2 clip, đo flow + soi khung, rồi mới chạy cả đợt.
- Mỗi clip một hành động nhỏ. Không đổi tư thế lớn (đứng → ngồi lên đùi): tư thế cuối phải là một ảnh gốc riêng.
- Shot kết: "giữ nguyên tư thế, chỉ thở, tóc lay, rèm lay" là sạch nhất.
- Clip 6s nhưng shot chỉ dùng 1,7–3s: chọn `cut.start_frame` tránh đoạn cuối.
- Chọn tỉ lệ 16:9 TRƯỚC khi upload ảnh (upload trước ra 2:3).

Runbook:
1. Trang mới: tìm `file input` trong form prompt (ref đổi 180–182), upload ảnh, bấm biểu tượng Video, bấm vào ô prompt.
2. Lần gõ đầu sau khi chuyển chế độ hay bị mất: gõ, chụp màn hình kiểm, mất thì gõ lại ở lượt sau.
3. Nút gửi dịch theo số dòng prompt (≈ y=428 khi 4 dòng, y=448–450 khi 5 dòng).
4. Tải video bằng `currentSrc` ĐẦY ĐỦ query của thẻ `<video>` có id trùng id trong URL trang (bỏ query → 404). Không lấy nhầm video cũ cùng trang.
5. Đặt tên `<id>_video_<tag>_t<n>.mp4`, rồi `aiprod ingest`. Windows: chuyển file bằng PowerShell `Move-Item` sau khi tải xong.

Lỗi hay gặp → cách xử lý:
- Viền đen trên/dưới → `aiprod qa` tự tính crop 16:9 (bội 4, căn giữa).
- "Bàn mọc ra", vật xuất hiện → lỗi ở ảnh gốc: quay về tầng image thêm vật, không viết lại prompt video.
- Lộ mặt ở cuối clip → lùi `cut.start_frame` hoặc rút ngắn shot.
- Mặt đổi sang người khác sau ~1,5s, bố cục trôi sau ~3s → chỉ dùng đoạn đầu; soi strip mốc 0,5s, đôi khi đoạn tốt nằm giữa clip.
- Lửa / nắng lan làm ám màu cả khung về cuối → thêm "keep exposure and color grade constant", cắt trước giây ám.
- Đuôi clip hãm tốc, đầu clip sau khởi động chậm → khi nối hai clip, cắt bỏ cả hai đoạn đó.
- Vật thừa phá logic (thuyền tự chèo, pháo hoa góc khung) ở shot lắng → dùng ảnh tĩnh gốc thay video.
