Gửi nội dung feature mới do người dùng nhập sau lệnh `/feature` cho subagent `planner` (dùng Task tool, `subagent_type` = `planner`).

Quy tắc:
- Truyền nguyên văn nội dung raw của người dùng vào prompt. Nếu người dùng ghi đường dẫn `doc/feature/<featurename>`, truyền đường dẫn đó để planner tự đọc.
- Yêu cầu planner kết thúc output bằng mục **Raw changelog**.
- Sau khi planner trả kết quả, tóm tắt plan cho người dùng và hỏi có muốn chuyển Raw changelog cho `changelog` chuẩn hóa không.
- Không tự code. Không gửi bug fix hay thay đổi feature cũ cho planner; nếu người dùng làm vậy, chuyển sang `/changelog`.
