# LAB 21 · Báo cáo (1 trang)

Nhóm: xem `TEAM.md` · Train: Google Colab Tesla T4 (CUDA, fp16) · Đánh giá: Windows RTX 3060 (CUDA, bf16) · Adapter: live do nhóm train
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L34-Track3-DAY21-2MEMS-LoRA-SFT-Lab-Student` · Thành viên và đóng góp: xem `TEAM.md`
Adapter cục bộ: `adapters/n21-lora` · Công cụ AI đã dùng: Codex (hỗ trợ chạy benchmark, export và viết báo cáo)

## 1 · Mask audit
Mask `decision` chỉ tính loss trên quyết định cuối của assistant; prompt và tool observations là ngữ cảnh. Ở ví dụ audit, 37/1194 token (3.1%) được giám sát; tool result không mang loss và prompt inference khớp prefix training. Không tính loss lên tool result giúp model học quyết định của mình thay vì bắt chước nội dung do môi trường cung cấp.

## 2 · Train
Config: LoRA r=16, α=32, dropout=0.05, all-linear, lr=2e-4, 1 epoch, effective batch=8, max length=1536, seed=21, mask=last · rows: 1040 decision rows · thời gian: 11.4 phút (685.3 giây).
Lọc dữ liệu: 1058 trajectory đọc, 782 qua verdict filter, 727 sau dedup; tạo 1040 dòng quyết định. Tổng 1,118,648 token, trong đó 34,400 token được giám sát (3.08%). Trainable params: 10,092,544/606,142,464. Training chạy 130 bước trên Tesla T4 với fp16; adapter và tokenizer/template được lưu ở `adapters/n21-lora`, metadata tại `adapters/n21-lora/train_meta.json`.
Loss log kết thúc ở 0.0055 tại bước 130. Loss phản ánh mục tiêu token-level trên dữ liệu train, không cho biết model hoàn thành task dev đúng hay không; cần CP3 đánh giá riêng.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs

Đánh giá live bằng Python 3.12 và PyTorch 2.14.1+cu130. Mỗi contract dùng cùng 60 task dev cho base và adapter, 3 lượt mỗi task, temperature 0.7. Pass³ là tỷ lệ task qua cả 3 lượt. Token/lượt PASS tính cả token đã dùng cho các lượt thất bại.

| Contract | Model | Prompt | Pass³ | Token/lượt PASS |
|---|---|---|---:|---:|
| Tool | Base | Zero-shot | 0.07 (4/60) | 16.584 |
| Tool | Base | Few-shot (4 ví dụ) | 0.27 (16/60) | 13.741 |
| Tool | Adapted | Zero-shot | 0.85 (51/60) | 3.543 |
| SQL | Base | Few-shot | 0.13 (8/60) | 1.780 |
| SQL | Adapted | Few-shot | 0.33 (20/60) | 1.242 |

Few-shot là baseline tốt nhất trong hai chế độ đã đo. Trên tool, adapter tăng pass³ 58,33 điểm phần trăm và giảm khoảng 74% token trên mỗi lượt thành công so với baseline. Trên SQL, contract ngoài tập train, pass³ tăng 20 điểm phần trăm khi dùng cùng prompt few-shot. [Kết quả CP3](../results/compare.json) · [Các lượt đo](../results/summary.md)

## 4 · Export

Merge LoRA, chuyển sang GGUF f16 rồi lượng tử hóa Q8_0 và Q4_K_M. Cả ba file chứa chat template khớp với adapter. Đo live bằng `llama-server --jinja` b12977 (Vulkan) trên cùng 30 task tool dev, với prompt zero-shot, 3 lượt mỗi task, temperature 0.7 và `enable_thinking=false`.

| File | MB | Pass³ |
|---|---:|---:|
| Adapted HF trước export | — | 93,33% (28/30) |
| `n21-f16.gguf` | 1.198,2 | 93,33% (28/30) |
| `n21-Q8_0.gguf` | 639,4 | 93,33% (28/30) |
| `n21-Q4_K_M.gguf` | 396,7 | 83,33% (25/30) |

F16 và Q8_0 giữ được pass³ của HF trên tập con. Q4_K_M giảm 10 điểm phần trăm. Q8_0 có cùng pass³ với f16 và giảm khoảng 47% dung lượng. File GGUF nằm trong `out/` cục bộ. Link chia sẻ adapter và GGUF sẽ được bổ sung khi nhóm tải các file lên nơi nộp. [Kết quả CP4](../results/export.json)

## 5 · Điều chúng tôi chưa chắc
Mask audit minh họa một trajectory. Kết quả SQL chỉ đo contract regression của LogiX. CP4 đo trên 30 task tool dev với một backend và cấu hình chat template. Chênh lệch giữa HF và GGUF có thể chịu ảnh hưởng của độ chính xác số, tokenizer/runtime và bộ sinh mẫu.
