# LAB 21 · Báo cáo (1 trang)

Nhóm: xem `TEAM.md` · Máy: Google Colab Tesla T4 (CUDA, fp16) · Adapter: live do nhóm train
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L34-Track3-DAY21-2MEMS-LoRA-SFT-Lab-Student` · Thành viên và đóng góp: xem `TEAM.md`
Adapter: `adapters/n21-lora` (không commit weights) · Công cụ AI đã dùng: Codex (hỗ trợ viết và rà soát báo cáo)

## 1 · Mask audit
Mask `decision` chỉ tính loss trên quyết định cuối của assistant; prompt và tool observations là ngữ cảnh. Ở ví dụ audit, 37/1194 token (3.1%) được giám sát; tool result không mang loss và prompt inference khớp prefix training. Không tính loss lên tool result giúp model học quyết định của mình thay vì bắt chước nội dung do môi trường cung cấp.

## 2 · Train
Config: LoRA r=16, α=32, dropout=0.05, all-linear, lr=2e-4, 1 epoch, effective batch=8, max length=1536, seed=21, mask=last · rows: 1040 decision rows · thời gian: 11.4 phút (685.3 giây).
Lọc dữ liệu: 1058 trajectory đọc, 782 qua verdict filter, 727 sau dedup; tạo 1040 dòng quyết định. Tổng 1,118,648 token, trong đó 34,400 token được giám sát (3.08%). Trainable params: 10,092,544/606,142,464. Training chạy 130 bước trên Tesla T4 với fp16; adapter và tokenizer/template được lưu ở `adapters/n21-lora`, metadata tại `adapters/n21-lora/train_meta.json`.
Loss log kết thúc ở 0.0055 tại bước 130. Loss phản ánh mục tiêu token-level trên dữ liệu train, không cho biết model hoàn thành task dev đúng hay không; cần CP3 đánh giá riêng.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | Người 2 điền | — | — |
| adapted | zero | — | — |
| regression: contract còn lại | base → adapted | — | — |

Kết luận CP3: Người 2 bổ sung sau khi chạy evaluation.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | — |
| Người 2 bổ sung | — | — |

Kết luận CP4: Người 2 bổ sung sau round-trip evaluation.

## 5 · Điều chúng tôi chưa chắc
Giới hạn: ví dụ mask audit là một trajectory; CP3/CP4 chưa được thực hiện trong phần bàn giao này. Chất lượng task chưa thể kết luận từ training loss; cần so sánh trên cùng dev IDs và báo cáo regression sau export.
