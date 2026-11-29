# claude
Loại: text, code       Điều khiển: chat (Orchestrator) hoặc CLI (Claude Code)
Giỏi: chia đơn vị, viết spec/prompt, dàn ý, nội dung, QA bằng mắt qua contact sheet, viết code assemble
Dở: không tự tạo ảnh/video; không nên làm việc máy làm được (đặt tên, ghép) bằng tay
Đầu vào: thẻ việc       Đầu ra: file .md/.txt đặt tên theo thẻ việc       Chi phí / tốc độ: nhanh

Luật dùng:
- Viết đầu ra thành file đúng tên trong thẻ việc rồi `aiprod ingest`, không chỉ trả lời trong chat.
- Văn bản cho slide: tiêu đề ≤ 8 từ, thân ≤ 40 từ.
- Viết prompt cho ảnh / video: mở ảnh đầu vào và xem trước khi tả, không tả theo tên file hay trí nhớ.
- Đo chuyển động clip bằng optical flow, không bằng chênh lệch điểm ảnh (hạt film làm sai số).
- QA mỗi shot bằng một hàng: ảnh gốc | khung đầu | giữa | cuối của đoạn dùng, trước khi gửi người duyệt.
- Dựng nhiều vòng mà vẫn chê nhịp vụn: giao một agent khác dựng lại từ cùng kho, kèm brief nguyên liệu + luật cứng, không sinh thêm.
- Yêu cầu có thể hiểu thành việc tốn credit ("QC và làm lại") thì hỏi lại ý trước khi soạn hướng sinh mới.

Runbook:
1. `aiprod task <id> <stage> --print` để đọc thẻ.
2. Viết file vào `assets/<id>/<id>_<stage>_claude_t1.md` (hoặc Downloads rồi `aiprod ingest`).

Lỗi hay gặp → cách xử lý:
- Ép prompt I2V "locked static" cho montage → clip đứng yên, phí cả đợt. Xem `tools/grok.md`.
- Ghép 2–3 dải ngang cắt mất mặt người → dải ghép chỉ cho phong cảnh.
