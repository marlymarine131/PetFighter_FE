Gửi nội dung change do người dùng nhập sau lệnh `/changelog` (bug fix hoặc thay đổi feature đã có) cho subagent `changelog` (dùng Task tool, `subagent_type` = `changelog`) ở chế độ **Normalize**.

Quy tắc:
- Truyền nguyên văn nội dung raw của người dùng vào prompt.
- Yêu cầu changelog trả về các entry đã chuẩn hóa (ID `CL-xxx`, loại, mô tả, acceptance criteria) và đã ghi vào `CHANGELOG.md`.
- Nếu changelog trả về câu hỏi, hỏi lại người dùng trước khi tiếp tục.
- Sau khi có entry đã chuẩn hóa, hỏi người dùng có muốn chuyển cho `dev` code và `qa` test theo pipeline `agent-workflow` không.
- Không tự code. Nếu người dùng gửi feature hoàn toàn mới, chuyển sang `/feature`.
