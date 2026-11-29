# Griductive Solver

![Python](https://img.shields.io/badge/Python-3.11%2B%20(tested%203.12)-blue)
![Pygame](https://img.shields.io/badge/Pygame-2.6.1-green)
![Solver](https://img.shields.io/badge/SAT%20Solver-Custom%20DPLL-orange)


**Griductive Solver** là ứng dụng trò chơi suy luận logic trên lưới N x N (N ∈ {3, 4, 5}), kết hợp tác tử suy diễn mệnh đề (Propositional Logic Agent) tự cài đặt thuật toán **DPLL SAT Solver** từ đầu bằng Python (không sử dụng thư viện SAT ngoài).

---

## 1. Giới thiệu

Trong mỗi màn chơi Griductive, mỗi ô trên lưới chứa một nhân vật có trạng thái ẩn là **Criminal** (Tội phạm) hoặc **Innocent** (Vô tội) kèm một manh mối có cấu trúc. Ban đầu chỉ có một số thẻ được lật mở tạo thành cơ sở tri thức công khai. Mọi manh mối đã mở đều **luôn đúng** bất kể chủ sở hữu thẻ là Criminal hay Innocent.

Người chơi (hoặc AI agent) chỉ được phép kết luận trạng thái của một ô khi phán quyết đó **được kéo theo logic (logical entailment)** từ tập tri thức công khai hiện tại. Khi phán quyết hợp lệ, thẻ sẽ được lật để mở thêm manh mối mới cho các bước suy luận tiếp theo cho tới khi giải trọn vẹn cả bảng.

---

## 2. Đặc điểm nổi bật

- **Tách biệt thông tin công khai và dữ liệu ẩn:** `GameEngine` quản lý toàn bộ đáp án và manh mối ẩn; `LogicAgent`, `CNFEncoder`, `DPLLSolver` và GUI chỉ nhận `PublicState` bất biến (`frozen dataclass` + `tuple`). Phán quyết thiếu căn cứ bị từ chối theo `NOT_PROVABLE` hoặc `CONTRADICTED` mà không làm lộ thẻ ẩn.
- **CNF & DPLL SAT Solver:** Hỗ trợ 6 mẫu manh mối cơ bản (`FACT`, `SAME`, `DIFFERENT`, `EXACTLY`, `AT_LEAST`, `AT_MOST`) + 2 mẫu mở rộng (`PARITY`, `COUNT_COMPARE` với `EQ`/`LT`/`GT`) trên 4 loại vùng (`ROW`, `COLUMN`, `NEIGHBORS`, `EXPLICIT`); dùng Unit Propagation, Backtracking, kiểm chứng kéo theo bằng phản chứng và kiểm tra nghiệm duy nhất (`check_uniqueness`).
- **Giao diện Pygame trực quan:** Gồm 4 màn hình (`Menu`, `Case Select`, `Tutorial`, `Game`) với 24 màn chơi sẵn + mở `.json` ngoài; hỗ trợ `Hint` không lộ đáp án, `Next Step`, `Auto Solve`, highlight vùng tham chiếu, chạy solver trên tiến trình nền (`multiprocessing`), cùng `Export Trace (JSON/CSV)` và `Export CNF (DIMACS)`.

---

## 3. Kiến trúc thư mục

```text
griductive-solver/
├── algorithms/                  # Thuật toán tìm kiếm thỏa mãn mệnh đề (SAT)
│   └── dpll.py                  # DPLLSolver (Unit Propagation, Backtracking, Uniqueness)
├── assets/                      # Tài nguyên giao diện (fonts/, sounds/, sprites/)
├── contracts/                   # Hợp đồng dữ liệu bất biến & giao diện cổng giữa các mô-đun
│   ├── models.py
│   └── ports.py
├── core/                        # Tầng luật chơi & quản lý dữ liệu ẩn
│   ├── game_engine.py           # Kiểm duyệt phán quyết, lật thẻ, quản lý ẩn/hiện
│   ├── puzzle_loader.py
│   └── regions.py
├── docs/                        # Tài liệu thiết kế (API.md, DATA_FORMAT.md, EXTENSIONS.md, QA.md...)
├── experiments/                 # Mô-đun chạy benchmark, gom chỉ số & xuất CSV/JSON
│   └── runner.py
├── game/                        # Lớp phiên chơi, lắp ráp thành phần & chạy nền bất đồng bộ
│   ├── factory.py
│   ├── session.py
│   └── worker.py                # Chạy phân tích SAT trên tiến trình nền (multiprocessing)
├── logic/                       # Tầng suy luận mệnh đề (chỉ thấy PublicState)
│   ├── agent.py                 # Kiểm tra entailment, sinh Hint và giải từng bước
│   └── encoder.py               # Mã hóa PublicState -> CNF (6 mẫu cơ bản + 2 mở rộng)
├── outputs/                     # Thư mục mặc định lưu kết quả thực nghiệm khi chạy
├── puzzles/                     # Bộ dữ liệu màn chơi JSON
│   ├── benchmark/               # 22 màn chơi thực nghiệm (10 bài 3x3, 8 bài 4x4, 4 bài 5x5)
│   ├── examples/                # 2 màn chơi ví dụ khởi động
│   └── README.md
├── report/                      # Báo cáo & bằng chứng thực nghiệm lưu trữ
│   └── evidence/                # Biểu đồ (charts/) và kết quả benchmark (experiments/)
├── scenes/                      # Các màn hình của ứng dụng Pygame
│   ├── base_scene.py
│   ├── case_select_scene.py
│   ├── game_scene.py
│   ├── menu_scene.py
│   └── tutorial_scene.py
├── tests/                       # Bộ 110 kiểm thử tự động (unittest)
├── ui/                          # Thành phần giao diện đồ họa (Pygame)
│   ├── animations.py
│   ├── app.py
│   ├── board_view.py
│   ├── clue_text.py
│   ├── evidence_panel.py
│   ├── file_dialogs.py
│   ├── inspector_panel.py
│   ├── theme.py
│   └── trace_panel.py
├── validation/                  # Thẩm định ngữ nghĩa độc lập & kiểm định bộ đề
│   ├── puzzles.py
│   └── semantics.py
├── app_controller.py            # Điều phối phiên chơi, hộp thoại tệp, export & worker nền
├── main.py                      # Điểm khởi chạy GUI & cờ kiểm tra --check
├── README.md                    # Tài liệu giới thiệu và hướng dẫn dự án
├── requirements.txt             # Thư viện phụ thuộc (pygame==2.6.1)
└── run_experiments.py           # CLI chạy thực nghiệm benchmark
```

---

## 4. Hướng dẫn cài đặt và khởi chạy

### Yêu cầu môi trường
- **Python 3.11 trở lên** (nhóm kiểm thử chuẩn trên **Python 3.12**).
- Thư viện `pygame==2.6.1` được khai báo trong `requirements.txt`.

### Các lệnh cài đặt 

Clone repository (nếu chưa tải về) và mở terminal tại thư mục gốc chứa `main.py`, sau đó thực hiện các lệnh sau:

```bash
# 1. Cài đặt thư viện phụ thuộc
python -m pip install -r requirements.txt

# 2. Kiểm tra import và hợp đồng API
python main.py --check

# 3. Khởi chạy giao diện đồ họa (GUI)
python main.py
```

---

## 5. Cách điều khiển

### Thao tác bằng chuột
- **Chọn thẻ & highlight:** Nhấp thẻ úp để chọn và bấm **`Criminal`** / **`Innocent`**; nhấp manh mối ở `Public Evidence` (hoặc thẻ đã mở) để highlight vùng tham chiếu; dùng con lăn chuột để cuộn các danh sách.
- **Thanh công cụ trên cùng (`Toolbar`):**
  - `Load` / `Restart`: Mở tệp puzzle `.json` từ máy / chơi lại màn hiện tại.
  - `Hint` / `Next Step`: Gợi ý bước chứng minh kế tiếp (không lộ đáp án) / để AI giải 1 bước.
  - `Auto Solve / Pause` & `Speed (0.5x / 1x / 2x)`: Tự động giải liên tục, tạm dừng và chỉnh tốc độ.
  - `Sound` / `Tutorial` / `Menu`: Bật-tắt âm thanh, xem hướng dẫn hoặc quay về màn hình chính.
- **Nút đáy `TracePanel`:** `Export Trace` (`JSON`/`CSV`) và `Export CNF` (`DIMACS`).

### Phím tắt trong màn hình chơi chính

| Phím tắt | Chức năng |
| :---: | :--- |
| **`H`** | **Hint** — Gợi ý manh mối / nhân vật chứng minh được tiếp theo |
| **`N`** | **Next Step** — Cho AI thực hiện 1 bước suy luận |
| **`Space`** | **Auto Solve / Pause** — Bật hoặc tạm dừng chế độ tự động giải |
| **`R`** | **Restart** — Chơi lại màn hiện tại |
| **`C`** | Gửi phán quyết **Criminal** cho ô đang chọn |
| **`I`** | Gửi phán quyết **Innocent** cho ô đang chọn |
| **`Esc`** | Quay lại màn hình **Menu** |

---

## 6. Kiểm thử và chạy thực nghiệm

### Lệnh chạy kiểm thử tự động (110 tests)
```bash
python -m unittest discover -s tests -v
```

### Lệnh chạy thực nghiệm

```bash
# Chạy đầy đủ bộ benchmark mặc định (22 bài × 3 lượt lặp = 66 lượt)
python run_experiments.py
```
- Kết quả sinh ra sau khi chạy (`results.csv`, `summary.json`, `manifest.json`) sẽ được lưu tại thư mục `outputs/experiments/`.
- Dữ liệu và biểu đồ thực nghiệm nằm trong thư mục [`report/evidence/`](report/evidence/).
