# Kế hoạch Người 1

| Hạng mục | Trạng thái |
|---|---|
| Khảo sát yêu cầu, script và môi trường | DONE |
| CP1 mask audit, lưu kết quả và nhận xét | DONE |
| CP2 kiểm tra dữ liệu, split và leakage | DONE |
| CP2 smoke test trên CPU (dừng vì chậm); full LoRA train trên Colab T4 | DONE |
| Báo cáo CP1–CP2 và HANDOVER | DONE |
| Test, verifier và kiểm tra diff | IN_PROGRESS |
| CP3/CP4 | WAITING_FOR_MEMBER_2 |

## Mục tiêu và tiêu chí

- Dùng script LogiX chính thức; giữ nguyên verifier và dữ liệu.
- CP1: `results/mask_audit.json`, `submission/mask_audit.md`; kiểm tra loss mask và prefix.
- CP2: xác nhận schema, lọc/dedup, split task ID không leakage; smoke/full training hoặc nêu rõ giới hạn.
- Hoàn thiện CP1–CP2 trong `submission/REPORT.md`, tạo `HANDOVER.md`.

## Quyết định và blockers

- Git branch hiện tại: `feature/evaluation-export`; giữ nguyên vì checkout đã được thực hiện trước khi đổi phạm vi.
- Thư viện torch/transformers chưa có trong Python hệ thống; llama.cpp có sẵn nhưng ngoài phạm vi Người 1.
- Adapter Colab đã tải về `adapters/n21-lora`; metadata xác nhận Tesla T4 CUDA fp16 và train hoàn thành 130 bước.
- Test suite: 38 passed, 2 skipped; test ban đầu lỗi temp path, đã chạy lại với temp trong workspace.

## Tiếp theo

Kiểm tra diff/artifacts cuối và giữ CP3/CP4 ở trạng thái chờ Người 2.
