# Ví dụ: montage tiên hiệp 77,5 s — bài học điều phối nhiều AI

Dự án chạy tay (chưa qua `aiprod`), chốt 2026-11-28. Ghi lại để lần sau dựng bằng `aiprod` không lặp lỗi.
Kết quả: 16:9, 24 fps, 77,5 s, 30 màn, không chữ, kết bằng chữ ký. Khoảng 66 clip Grok, ảnh Midjourney, dựng bằng Python + ffmpeg, nhạc ghép sau.

## Ai làm gì

| Worker | Việc | Ghi chú |
|---|---|---|
| mj (người chạy) | Ảnh gốc | Kho lớn nhưng lẫn hai chủ đề văn hoá |
| claude | Shotlist, prompt I2V, code dựng, QA, dựng r7 → r17 | 17 vòng, chủ yếu sửa lỗi lẻ |
| grok (bot của người dùng) | I2V, 4 đợt + một đoạn khung đầu / khung cuối | Đợt 3 hỏng vì prompt ép tĩnh |
| codex | Ảnh plate mở đầu (dự kiến) | Cuối cùng thay bằng plate thuỷ mặc thật |
| agy (agent khác) | Lọc, sắp, dựng lại từ đúng kho clip → agy_r1 → agy_r4 (chốt) | 0 credit thêm |

## Mindset rút ra

1. **Tách chủ đề trước khi làm gì khác.** Kho trộn hai thế giới văn hoá cho ra phim "lộn xộn". Một phim một thế giới.
2. **Bước rẻ duyệt xong mới chạy bước đắt.** Chạy thử 1–2 clip, đo flow (optical flow), soi khung, rồi mới chạy cả đợt. Đợt 3 chạy 17 clip trước khi kiểm, cả đợt gần như ảnh tĩnh.
3. **Người viết prompt phải nhìn ảnh.** Tả theo tên file hay trí nhớ thì model vẽ thêm vật không có (ô ở ảnh 081, hỏng hai đợt).
4. **Luật của worker phụ thuộc loại phim.** "Camera đứng yên" đúng cho phim có nhân vật và phòng liên tục, sai cho montage cần thấy động. Ghi rõ luật áp dụng cho loại phim nào trong `tools/<worker>.md`.
5. **Lỗi gốc thường là dựng, không phải thiếu nguyên liệu.** Sau nhiều vòng sửa lẻ mà vẫn bị chê nhịp vụn, giao một agent khác dựng lại bằng mắt mới. Brief chỉ cần: luật cứng của người dùng, bảng kho clip (đoạn dùng được + lỗi từng clip), công cụ dựng, bản cũ để so, và "không sinh thêm".
6. **QA so với ảnh gốc.** Mỗi shot một hàng: ảnh gốc | khung đầu | giữa | cuối. Lỗi đổi mặt chỉ lộ khi đặt cạnh ảnh gốc.
7. **Đọc đúng ý yêu cầu.** "Đưa prompt cho agent khác QC và làm lại" mà kho đã đủ clip, nghĩa là lọc và dựng lại, không phải sinh mới. Việc có thể tốn credit thì hỏi lại ý trước.
8. **Ghi gu người dùng thành luật.** Mỗi câu chê ngắn ("nhìn như slide", "thô thiển") là một nguyên tắc: video thật hơn hiệu ứng giả, mặt người không được hỏng, khoảnh khắc chớm hơn hành động trọn, mở và kết đồng chất liệu.
9. **Không ghi đè phiên bản.** Mỗi vòng một tag mới cho shotlist, code dựng, video, ảnh QA.
10. **Chọn nhạc sớm.** Dựng xong mới tìm đoạn nhạc khớp thì phải dò điểm bắt đầu; khoá BPM theo nhạc thật từ đầu sẽ đỡ một vòng.

Luật cụ thể cho từng worker đã ghi vào `aiprod/templates/tools/grok.md`, `claude.md`, `mj.md`. Case chi tiết (bảng lỗi theo tầng, luật đã kiểm) nằm ở repo skill phim: `code-motion-video-skill/skills/t1to9-film/references/case-montage-tien-hiep-77s.md`.
