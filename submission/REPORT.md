# LAB 21 · Báo cáo

Người làm: DoNhatAnh · MSSV: 2A202603701 · Lớp: L3A · Repo: K5-L3A-Track3-Day21-DoNhatAnh-2A202603701-LoRASFT
Máy: Windows, RTX 3050 Ti Laptop GPU 4 GB · Model: Qwen/Qwen3-0.6B · Đường: LogiX

Adapter: `adapters/n21-lora` · GGUF: `out/n21-f16.gguf`, `out/n21-Q8_0.gguf`, `out/n21-Q4_K_M.gguf` · Công cụ AI đã dùng: Copilot

## 1 · Mask audit

CP1 chạy trên task A-0002, decision 3/4. Mode `decision` tính loss trên 37/1194 token (3.1%), chỉ gồm tool call cuối và token kết thúc; tool result không mang loss. Prompt alignment của decision được audit là đúng; render trajectory cho thấy 1/4 lượt có prefix chính xác. Nhận xét chi tiết ở `submission/mask_audit.md`.

## 2 · Train

Nguồn là trajectory LogiX-VN synthetic của pool N19. Config: LoRA r=16, alpha=32, all-linear, lr=2e-4, 1 epoch, batch 1, BF16. Pipeline lọc pool 1058 → 782 PASS → 727 sau dedupe, tạo 1040 decision rows (1,118,648 token; 34,400 token mang loss); split theo `task_id` có 0 task overlap train/dev. Smoke 32 row hoàn tất trong 67.85 giây để xác nhận pipeline. Full train đủ 130 bước trên RTX 3050 Ti trong 32.1 phút; train loss cuối 0.06411, không dùng để kết luận hiệu năng. Batch 1 do VRAM 4 GB.

## 3 · Base vs adapted và regression

Live trên cùng 20 dev task/contract, k=3; mỗi task tool có 3 episode. Base được so prompt zero/few và lấy few-shot tốt hơn; few-shot dùng ví dụ train.

| | prompt | pass^k | tokens / solved |
|---|---|---:|---:|
| base (prompt tốt nhất) | few | 0.35 | 10989 |
| adapted | zero | 1.00 | 3052 |
| regression · SQL | few · base → adapted | 0.15 → 0.40 | — |

Trên slice dev này, adapted vượt base few-shot ở tool contract và dùng ít token hơn cho mỗi episode PASS. Regression SQL tăng trên slice đo được; không khẳng định kết quả này đại diện cho toàn bộ dev vì mỗi contract chỉ lấy 20 task.

## 4 · Export

Round-trip live trên cùng 20 task tool, k=3; cùng task IDs trước và sau export.

| file | MB | pass^k |
|---|---:|---:|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

GGUF có chat template. F16 và Q8_0 giữ pass^k trên slice này; Q4_K_M giảm từ 1.00 xuống 0.80.

## 5 · Giới hạn

Đánh giá dùng 20 dev task đầu mỗi contract, k=3 và một lần train; không khẳng định đại diện cho toàn bộ dev. Tool scorer kiểm tra state cuối và một số luật/claim văn bản, nên không đánh giá đầy đủ chất lượng diễn đạt; SQL scorer so kết quả truy vấn với đáp án nên có thể từ chối câu SQL tương đương nếu kết quả khác theo quy tắc so sánh. Train loss không phải thước đo hiệu năng. Adapter và GGUF hiện ở local workspace; chưa có link tải/chia sẻ ngoài repo.
