---
name: agent-workflow
description: Orchestrates handoffs between the planner, changelog, dev, and qa subagents. Use when the user submits a raw new feature, a raw bug fix or change request, a doc/feature/<featurename> file, or asks to run the full plan → changelog → dev → qa pipeline or a regression test.
disable-model-invocation: true
---

# Agent Workflow

Điều phối luồng làm việc giữa 4 subagent: `planner`, `changelog`, `dev`, `qa` (định nghĩa tại `.cursor/agents/`). Bạn là orchestrator: bạn gọi từng subagent bằng Task tool (`subagent_type` = tên subagent), chuyển output của bước trước sang bước sau, và báo cáo cho người dùng.

Subagent chạy cô lập và không thấy ngữ cảnh của nhau, nên mỗi lần gọi phải truyền đủ thông tin trong prompt (nội dung raw, entry changelog, kết quả bước trước).

## Quy tắc đầu vào

| Đầu vào | Đi tới | Ghi chú |
|---|---|---|
| Feature **mới** (raw từ người dùng) | `planner` | |
| Đường dẫn `doc/feature/<featurename>` | `planner` | Đọc file/thư mục này làm đầu vào feature |
| Bug fix / thay đổi feature **đã có** (raw từ người dùng) | `changelog` | Không qua planner |
| Output của `planner` (raw changelog) | `changelog` | |
| Yêu cầu regression từ người dùng | `qa` (chế độ regression) | Chỉ khi người dùng yêu cầu rõ |

`planner` chỉ nhận feature mới raw từ người dùng hoặc từ `doc/feature/<featurename>`. Không chuyển bug fix hay thay đổi feature cũ cho `planner`.

## Pipeline

```
Task Progress:
- [ ] 1. Phân loại đầu vào
- [ ] 2. planner (nếu là feature mới)
- [ ] 3. changelog: normalize
- [ ] 4. dev: code theo entry
- [ ] 5. qa: E2E theo entry
- [ ] 6. Vòng lặp: qa log BUGS.md → dev fix → qa test lại → lặp đến khi hết bug
- [ ] 7. changelog: chốt entry
- [ ] 8. Báo cáo người dùng
```

### 1. Phân loại
Xác định đầu vào thuộc loại nào trong bảng trên. Nếu không rõ là feature mới hay thay đổi feature cũ, hỏi người dùng.

### 2. Planner (chỉ với feature mới)
Gọi `planner` với nội dung raw hoặc đường dẫn `doc/feature/<featurename>`. Yêu cầu planner kết thúc output bằng mục **Raw changelog**: danh sách các thay đổi dự kiến (mỗi dòng một thay đổi) từ các task trong plan.

### 3. ChangeLog: normalize
Gọi `changelog` ở chế độ **normalize** với raw changelog (từ người dùng hoặc từ planner). Kết quả mong đợi:
- Các entry đã chuẩn hóa trong `CHANGELOG.md`, mục `[Unreleased]`.
- Mỗi entry có ID (`CL-001`, `CL-002`, ...), loại (`Fixed` / `Changed` / `Added`), mô tả hành vi cũ → mới (hoặc hiện tượng bug) và **Acceptance criteria** kiểm chứng được.

Nếu raw changelog mơ hồ, mâu thuẫn hoặc thiếu acceptance criteria, `changelog` trả về câu hỏi; chuyển câu hỏi cho người dùng, không đoán.

### 4. Dev: code
Gọi `dev` với danh sách entry đã chuẩn hóa (ID, mô tả, acceptance criteria). Nhắc `dev` đọc `BUGS.md` trước khi code và tuân thủ các guardrail. Yêu cầu `dev` làm đúng và chỉ những gì entry yêu cầu, và báo lại theo ID: file đã sửa, nguyên nhân (với bug), kết quả kiểm chứng. Với nhiều entry độc lập, có thể gọi nhiều `dev` song song; entry phụ thuộc nhau thì chạy tuần tự.

### 5. QA: E2E
Sau khi `dev` xong, gọi `qa` ở chế độ **E2E theo changelog** với danh sách entry ID và acceptance criteria. Yêu cầu `qa` báo kết quả PASS/FAIL theo từng ID, kèm bằng chứng với mục fail. Mọi lỗi thật `qa` phát hiện phải được ghi vào `BUGS.md` (kèm Guardrail và spec regression).

### 6. Vòng lặp sửa lỗi (lặp đến khi hết bug)
Nếu có entry FAIL, lặp các bước sau cho đến khi `qa` không còn phát hiện bug:

1. **`qa` log bug**: xác nhận mọi lỗi thật đã được ghi vào `BUGS.md` (ID `BUG-xxx`, bước tái hiện, kỳ vọng vs thực tế, bằng chứng, guardrail, spec regression).
2. **Gửi cho `dev`**: chuyển báo cáo lỗi của `qa` (các `BUG-xxx` với bước tái hiện, kỳ vọng vs thực tế, bằng chứng, guardrail) cho `dev`, nhắc đọc `BUGS.md` và tuân thủ guardrail. Yêu cầu `dev` sửa theo từng `BUG-xxx`, báo nguyên nhân gốc và file đã sửa.
3. **`qa` test lại** các entry/bug đó (kèm spec regression của bug). Bug nào PASS thì `qa` đổi sang `Fixed` trong `BUGS.md`. Nếu lỗi còn hoặc phát sinh lỗi mới, `qa` log tiếp vào `BUGS.md` (lỗi cũ còn → tăng "Số lần tái phát") và quay lại bước 2.

Vòng lặp **chỉ dừng khi** `qa` báo toàn bộ entry PASS và không còn bug `Open` trong phạm vi đang test. Không giới hạn số vòng; sau mỗi vòng báo ngắn gọn cho người dùng (vòng thứ mấy, bug còn lại). Nếu một bug lặp lại nhiều vòng liên tiếp mà không tiến triển, vẫn tiếp tục nhưng nêu rõ cho người dùng trong báo cáo vòng đó.

### 7. ChangeLog: chốt entry
Khi vòng lặp kết thúc (hết bug, mọi entry PASS), gọi `changelog` để cập nhật entry với thông tin thực tế từ báo cáo của `dev` (nguyên nhân, file, tác động). Nếu trong vòng lặp có bug phát sinh ngoài entry ban đầu, đưa các `BUG-xxx` đã sửa (nguyên nhân, file) cho `changelog` để ghi thành entry `Fixed`. Không ghi thêm điều chưa được xác minh.

### 8. Báo cáo
Tóm tắt cho người dùng: danh sách entry ID với trạng thái, file đã đổi, kết quả QA, vấn đề còn lại hoặc câu hỏi mở.

## Regression

Chỉ gọi `qa` ở chế độ **regression** khi người dùng yêu cầu rõ. Không tự chạy regression sau pipeline thông thường. Với kết quả regression fail, báo người dùng trước; chỉ chuyển cho `dev` nếu người dùng đồng ý; nếu đồng ý thì chạy vòng lặp sửa lỗi ở bước 6 (`qa` log bug → `dev` fix → `qa` test lại) cho đến khi hết bug.

## Ràng buộc vai trò

- `planner`: chỉ lập plan, không code, không ghi changelog.
- `changelog`: chỉ viết/chuẩn hóa entry, không code.
- `dev`: chỉ code theo entry đã chuẩn hóa hoặc báo cáo lỗi `BUG-xxx` do `qa` gửi, không sửa `CHANGELOG.md` và `BUGS.md`, không nhận việc trực tiếp từ `planner`; phải đọc `BUGS.md` trước khi code.
- `qa`: chỉ test, sửa file test và ghi `BUGS.md`, không sửa code game.
- Không bỏ qua bước: thay đổi code mới phải đi qua `changelog` trước `dev`; mọi thay đổi code (kể cả sửa lỗi do `qa` báo) phải qua `qa` test lại sau `dev`. Lỗi do `qa` báo đi thẳng từ `qa` sang `dev`, không qua `changelog`.
