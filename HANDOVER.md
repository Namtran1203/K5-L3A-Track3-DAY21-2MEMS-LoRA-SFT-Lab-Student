# Bàn giao CP1–CP2 cho Người 2

- **Branch:** `feature/evaluation-export` (nhánh hiện tại; chưa commit).
- **Base model:** `Qwen/Qwen3-0.6B`.
- **Adapter:** `adapters/n21-lora/`, tự train live trên Google Colab Tesla T4, CUDA fp16. Không commit model weights; chia sẻ thư mục riêng khi cần.
- **LoRA:** r=16, alpha=32, dropout=0.05, all-linear; PEFT 0.22.0.
- **Train:** LogiX tool contract, mask `last`, lr=2e-4, 1 epoch, effective batch=8, max length=1536, warmup=10, seed=21; 130 steps, 10,092,544 trainable params, 685.3 giây.
- **Dữ liệu:** 1058 trajectories đọc, 782 sau verdict filter, 727 sau dedupe, 1040 decision rows; 1,118,648 token, 34,400 supervised (3.08%). LogiX task file có 360 tool train/60 tool dev và 360 SQL train/60 SQL dev; kiểm tra task ID trajectory với dev trước đó không có overlap.
- **Artifacts:** `adapters/n21-lora/train_meta.json` ghi config, device, dataset counts và loss log; `adapter_config.json`, `adapter_model.safetensors`, tokenizer và `chat_template.jinja` nằm cùng thư mục. `results/mask_audit.json` và `submission/mask_audit.md` chứa audit CP1.
- **Kết quả train:** loss log cuối 0.0055 ở bước 130. Đây không phải metric chất lượng task.
- **Chat template:** dùng template/tokenizer lưu trong adapter; `chat_template.jinja` có trong artifact. Base mặc định là Qwen3-0.6B.
- **Load:** `HFBackend(adapter="adapters/n21-lora")` trong `labkit.generate`, hoặc `PeftModel.from_pretrained(base_model, "adapters/n21-lora")`.
- **Dependencies:** dùng `requirements.txt`; adapter được tạo với transformers 5.26.0, peft 0.22.0 và torch trong Colab.
- **Giới hạn:** chưa thực hiện CP3 evaluation/regression hay CP4 merge/export/round-trip. Người 2 cần chạy `steps/3_compare.py --adapter adapters/n21-lora`, sau đó CP4 theo README. Không suy luận chất lượng model từ train loss.

## Việc cần Người 2 xác nhận

1. Adapter artifacts đầy đủ và load được cùng base model.
2. Dùng cùng dev task IDs, template và scoring khi so sánh base/adapted.
3. Ghi kết quả CP3/CP4 vào `results/` và hoàn thiện phần tương ứng trong `submission/REPORT.md`.
