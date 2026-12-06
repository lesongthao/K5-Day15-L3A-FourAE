# FourAE — Trợ Lý AI Lập Lịch Trình Gia Đình Tại VinWonders (Track C1)

Trợ lý AI lập lịch trình một ngày tại khu vui chơi (**VinWonders Nha Trang**) dành cho gia đình có trẻ nhỏ — dự án Hackathon **AI20K Khóa 5 · Lớp L3A · Track C1** (Đội trưởng: **Lê Sông Thao**). Hệ thống kết hợp bộ kiểm tra ràng buộc và tính giá vé thuần Python với vòng lặp lập kế hoạch LLM, nâng tỷ lệ đạt trên `25` ca benchmark từ **`64%` (`16/25`) lên `92%` (`23/25`)** với `0` câu regression, giảm **`28.7%` lượng token** (`110.635 → 78.884`) và đạt chi phí vận hành thực tế **`$0.0046` (~`120 đ`) / task thành công** (tương đương `$0.0082 ~ 213 đ/người/tháng`).

- **Pitch Deck (4 slide):** [demo-slides.pdf](demo-slides.pdf)
- **Video Demo Dự Phòng:** [CP4-FourAE-L3A-C1-Demo-Du-Phong.mp4](https://drive.google.com/file/d/1FqTLo2_fclHBul4JAZ9gRIrUnrYxEX6C/view?usp=sharing)

![Bản đồ phân khu VinWonders trong giao diện FourAE](codebase/assets/hero_vinwonders.jpg)

---

## 1. Kiến Trúc Hệ Thống

Thay vì để LLM tự cộng tiền vé hay ước lượng thời gian đi bộ giữa các phân khu, kiến trúc tách cứng phần tính toán tất định (giá vé theo chiều cao/độ tuổi, phụ thu dịch vụ lẻ, ma trận thời gian di chuyển + đệm `20` phút rời công viên nước, tình trạng bảo trì/mưa) trong `codebase/tools.py` và đưa căn cứ trực tiếp vào ngữ cảnh của vòng lặp sinh – sửa lịch (`Repair Loop`).

```mermaid
flowchart LR
    Req["Yêu cầu Gia đình (Tuổi/Cao, Ngân sách, Thời tiết)"] --> Par["request_parser.py (Trích xuất tham số)"]
    Par --> Pre["tools.py (Tính vé & Pre-check ngân sách thuần Python)"]
    Data[("data/park/*.json (Giá vé thật + Lịch show)")] --> Pre
    Pre --> Ctx["agent.py (_build_context: Giá + Ma trận di chuyển)"]
    Ctx --> LLM["ai.py (LLM Planner cx/gpt-5.6-luna)"]
    LLM --> Val["kiem_lich_trinh (Kiểm ràng buộc & Repair Loop)"]
    Val -- "Chưa hợp lệ" --> LLM
    Val -- "Hợp lệ" --> Out["Web UI (127.0.0.1:8765) / CLI & Trace JSONL"]

    classDef in fill:#eff6ff,stroke:#2563eb,color:#1e3a8a,stroke-width:1.5px;
    classDef det fill:#ecfdf5,stroke:#059669,color:#064e3b,stroke-width:1.5px;
    classDef llm fill:#f5f3ff,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px;
    class Req,Data in;
    class Par,Pre,Val,Out det;
    class Ctx,LLM llm;
```

---

## 2. Kết Quả Đánh Giá & Kinh Tế Học Vận Hành

### 2.1. Bằng chứng vấn đề & Kết quả Eval (`25` câu, cùng model `cx/gpt-5.6-luna`)

Bộ benchmark xây dựng từ **5 phỏng vấn phụ huynh ngoài nhóm (`P1–P5`)** và **50 đánh giá Google Maps ẩn danh** (`15/25` câu trích trực tiếp từ nguồn thật). Sau một vòng cải tiến trọng điểm (truyền `chi_phi_code_da_tinh`, ma trận `travel_times`, sửa pre-check phụ thu và cấm bỏ sót mục khách chỉ định trong `codebase/agent.py`, `tools.py`), toàn bộ `16/16` câu đạt ở Lượt 1 được bảo toàn (`0` regression):

| Lượt đánh giá | Đạt / Tổng | Tỷ lệ | `thuong` (`9` câu) | `kho` (`12` câu) | `tu_choi` (`4` câu) | Tổng Token | Thời gian chạy |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lượt 1 (`run-1`) | 16 / 25 | 64.0% | 4/9 (44.4%) | 8/12 (66.7%) | 4/4 (100.0%) | 110,635 | 480.9 s |
| **Lượt 2 (`run-2`)** | **23 / 25** | **92.0%** | **9/9 (100.0%)** | **10/12 (83.3%)** | **4/4 (100.0%)** | **78,884 (-28.7%)** | **367.5 s (-23.6%)** |

Chi tiết phân tích từng nhóm lỗi và trace: [eval/report.md](eval/report.md) · [eval/run-2.csv](eval/run-2.csv)

### 2.2. Mô phỏng chi phí khi dùng thật (`50` phiên, `0/50` lỗi, tỷ lệ đạt `92%`)

Đo token thật trên `simulate-2` (`50` phiên, 3 persona: `lap_lich_nhanh` `50%`, `len_lich_ky` `35%`, `xep_lai_dot_xuat` `15%`) và quy đổi theo biểu giá API chính thức ([cost/cost-estimate.md](cost/cost-estimate.md)):

| Model (`$/1M` vào · ra) | Chi phí / phiên | Chi phí / task thành công | `/ tháng` — Cơ sở (`5.620` GĐ) | `/ người / tháng` | Tỷ lệ so với Impact (`100–200k đ`) |
|---|---:|---:|---:|---:|---:|
| **`cx/gpt-5.6-luna` (`0.20 · 1.20`) — Đang dùng** | **$0.0043** | **$0.0046 (~120 đ)** | **$46.25** | **$0.0082 (~213 đ)** | **~0.1–0.2% (Go)** |
| `gpt-6-luna` (`0.10 · 0.50`) | $0.0019 | $0.0021 (~55 đ) | $20.62 | $0.0037 (~96 đ) | < 0.1% |
| `gpt-5.6-terra` (`2.00 · 12.00`) | $0.0426 | $0.0463 (~1.204 đ) | $462.51 | $0.0823 (~2.140 đ) | < 3% |

### 2.3. Đội ngũ & Phân công ([TEAMS.md](TEAMS.md))

| Thành viên | Mã học viên | Vai trò | Phạm vi phụ trách chính |
|---|---|---|---|
| **Lê Sông Thao** | `2A202603534` | **Đội trưởng** | Điều phối nhóm, thiết kế kiến trúc & code `agent.py`/`tools.py`/Web UI, tổng hợp demo |
| Nguyễn Tuấn Dũng | `2A202603559` | Thành viên | Phỏng vấn người dùng (`P1–P5`), phân tích impact, tài liệu đặc tả `spec.md` |
| Nguyễn Huy Giang | `2A202603543` | Thành viên | Khai phá 50 review Google Maps, bộ câu thử `eval/benchmark.csv` & `metric_spec.yaml` |
| Trần Quốc Tuấn | `2A202603561` | Thành viên | Dữ liệu khu vui chơi `data/park/`, nối model thật & mô phỏng chi phí `cost/` |

---

## 3. Cấu Trúc Thư Mục

```text
.
├── codebase/
│   ├── agent.py              # Vòng lặp lập lịch, _build_context & Repair Loop
│   ├── tools.py              # Tính giá vé, kiểm ràng buộc thời gian/ngân sách tất định
│   ├── request_parser.py     # Trích xuất thành viên, chiều cao, ngân sách, kịch bản mưa
│   ├── ai.py & tracing.py    # Giao tiếp endpoint OpenAI-compatible & ghi trace JSONL
│   ├── app.py & web_ui.html  # Máy chủ Web UI cục bộ (http://127.0.0.1:8765) và chế độ CLI
│   └── assets/               # Hình ảnh minh họa phân khu VinWonders
├── data/                     # Dữ liệu khu vui chơi (giá vé thật + lịch show) & DATA_CARD.md
├── evidence/                 # 5 biên bản phỏng vấn, 50 review ẩn danh & summary.md
├── eval/                     # benchmark.csv (25 câu), metric_spec.yaml, run-1/2 & report.md
├── cost/                     # personas.yaml, simulate-2.csv & cost-estimate.md
├── tests/                    # Bộ unit test kiểm chứng parser và ràng buộc lịch trình
├── demo-slides.pdf           # Pitch deck 4 slide trình bày Hackathon
├── run.py                    # Điểm vào duy nhất: app, check, eval, score, simulate
└── spec.md & TEAMS.md        # Đặc tả sản phẩm & thông tin đội thi
```

---

## 4. Khởi Chạy Nhanh (3 Bước)

Không cần `pip install` — chạy trực tiếp bằng **Python 3.10+** chuẩn (tự động dùng chế độ giả lập đầy đủ luồng nếu chưa cấu hình `.env`):

```powershell
# Bước 1: Khởi chạy giao diện Web UI tại http://127.0.0.1:8765 (chế độ dòng lệnh: python codebase/app.py --cli)
python run.py

# Bước 2: Kiểm tra tính hợp lệ của bộ benchmark, metric spec và TEAMS.md
python run.py check

# Bước 3: (Tùy chọn nối model thật) Sao chép .env.example thành .env, điền khóa API rồi chạy eval & simulate
copy .env.example .env
python run.py eval --try
python run.py simulate --rate-from eval/run-2.csv
```

---

## 5. Kiểm Chứng & Tài Liệu Chi Tiết

- Chạy kiểm thử tự động: `python -m unittest discover -s tests -v` và kiểm định khung `python run.py check`.
- Tài liệu gốc: [spec.md](spec.md) · [canvas.md](canvas.md) · [data/DATA_CARD.md](data/DATA_CARD.md) · [evidence/summary.md](evidence/summary.md) · [eval/report.md](eval/report.md) · [cost/cost-estimate.md](cost/cost-estimate.md) · [docs/ai-usage.md](docs/ai-usage.md)

---

## 6. Giới Hạn & Rủi Ro Còn Lại

> [!IMPORTANT]
> Ở lượt `run-2`, còn `2/25` ca `kho` chưa đạt: `B06` (`request_parser.py` chỉ nhân bản 1 trẻ khi input ghi `"2 bé 8 tuổi cao 125cm"`, làm hụt `800.000 đ` tiền vé) và `B22` (kịch bản mưa tối `EVENING_RAIN` khiến model dừng ở `khong_xep_duoc=true` thay vì gợi ý lịch trong nhà). Ngoài ra, phần tên khu/giờ mở/giá vé là dữ liệu thật từ `vinwonders.com`, còn lịch show và thời gian đi bộ là dữ liệu `synthetic` ([data/DATA_CARD.md](data/DATA_CARD.md)) cần đồng bộ nguồn sống khi triển khai thực tế.

---

<details>
<summary>Tài liệu khung Hackathon AI20K (Bảng lệnh, phân ranh giới thật/giả & 7 hạng mục nộp bài gốc)</summary>

### Bảng lệnh khung `run.py`

| Lệnh | Chức năng |
|---|---|
| `python run.py` | Khởi chạy bản chạy thử Web UI tại `http://127.0.0.1:8765` (dòng lệnh thuần: `python codebase/app.py --cli`) |
| `python run.py check` | Kiểm `eval/benchmark.csv`, `eval/metric_spec.yaml` và `TEAMS.md` theo đúng định dạng BTC |
| `python run.py eval --try` | Chạy thử 3 câu đầu xác nhận kết nối model thật (`eval/run-try.csv`) |
| `python run.py eval` | Chạy đủ 25 câu qua `codebase/agent.py`, sinh `eval/run-N.csv` và `traces/run-N.jsonl` |
| `python run.py score eval/run-2.csv` | Tính % đạt tổng và theo loại (`thuong`, `kho`, `tu_choi`) |
| `python run.py simulate --rate-from eval/run-2.csv` | Mô phỏng chi phí 50 phiên theo `cost/personas.yaml` |

### Ranh giới thành phần thật và giả

| Thành phần | Thật / Giả | Ghi chú |
|---|---|---|
| Lời gọi AI ở quyết định trung tâm | **Thật** | Model `cx/gpt-5.6-luna` qua endpoint OpenAI-compatible (`codebase/ai.py`, đo token từ `usage`) |
| Kiểm tra ràng buộc & tính tổng chi phí | **Thật** | Code Python thuần trong `codebase/tools.py` (`kiem_lich_trinh`) |
| Bằng chứng pain & bộ câu thử | **Thật** | 5 phỏng vấn `P1–P5` + 50 review Google Maps ẩn danh (`evidence/reviews_anon.csv`), 15/25 câu từ nguồn thật |
| Dữ liệu khu vui chơi (`data/park/*.json`) | **Lai** | Tên khu, giờ mở, giá vé `A01–A07` từ `vinwonders.com`; lịch show, đi bộ, thời tiết, `A12–A18` là `synthetic` |

### Bảy hạng mục bắt buộc của Hackathon

| STT | Hạng mục | Tệp trong repo |
|---:|---|---|
| 1 | Bằng chứng pain | `evidence/summary.md` |
| 2 | Impact có số | `spec.md` §2 |
| 3 | Thiết kế giải pháp | `spec.md` §4 |
| 4 | Bản chạy thử làm trọn lát cắt | `codebase/` |
| 5 | Định nghĩa "tốt" + bộ câu thử | `data/DATA_CARD.md` · `eval/` |
| 6 | Mô phỏng chi phí khi dùng thật | `cost/cost-estimate.md` |
| 7 | Slide + demo + video dự phòng | `demo-slides.pdf` · link Google Drive ở đầu trang |
| + | Bonus người dùng thử | `validation/log.md` |

</details>
