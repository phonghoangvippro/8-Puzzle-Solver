# 8-Puzzle Solver using AI Search Algorithms

Hệ thống giải bài toán 8-Puzzle bằng nhiều thuật toán tìm kiếm trong Trí tuệ nhân tạo, kèm giao diện Pygame để trực quan hóa từng bước giải và so sánh hiệu suất.

---

## Mô tả

8-Puzzle là trò chơi giải đố trượt trên lưới 3×3 với một ô trống (biểu diễn bằng `0`). Mục tiêu là sắp xếp các số từ 1 đến 8 về trạng thái đích:

```
1 2 3
4 5 6
7 8 0
```

Dự án cho phép chọn thuật toán, nhập trạng thái ban đầu, xem animation từng bước và so sánh runtime, số node mở rộng, độ sâu tìm kiếm giữa các thuật toán.

---

## Tính năng

- Giao diện Pygame: hiển thị Start, Goal và Step-by-Step
- 22 thuật toán thuộc nhiều nhóm: uninformed, informed, local search, genetic, belief state, CSP, Q-Learning
- Nhập start state trực tiếp trên giao diện (trạng thái đầy đủ hoặc belief state)
- Điều khiển animation: Previous, Next, Play, Stop, Reset
- So sánh thuật toán đã chạy bằng biểu đồ (nút Compare)
- Ghi log kết quả vào `algorithm_results_log.csv`

---

## Cấu trúc dự án

```
Personal_Project_AI/
├── main.py                 # Giao diện Pygame, điều khiển và so sánh kết quả
├── search_algorithms.py    # Cài đặt các thuật toán tìm kiếm
├── algorithm_results_log.csv
└── LICENSE
```

---

## Thuật toán được triển khai

### Uninformed Search

| Nút UI | Thuật toán | Mô tả ngắn |
|--------|------------|------------|
| BFS | Breadth-First Search | Duyệt theo chiều rộng, đảm bảo lời giải ngắn nhất |
| DFS | Depth-First Search | Duyệt theo chiều sâu, tiết kiệm bộ nhớ hơn BFS |
| UCS | Uniform Cost Search | Mở rộng trạng thái có chi phí thấp nhất |
| IDS | Iterative Deepening Search | Kết hợp DFS tiết kiệm bộ nhớ với lời giải tối ưu như BFS |

### Informed Search

| Nút UI | Thuật toán | Heuristic |
|--------|------------|-----------|
| Greedy | Greedy Best-First Search | Manhattan distance |
| A Star | A* Search | f(n) = g(n) + h(n) |
| IDA Star | Iterative Deepening A* | f(n) = g(n) + h(n), tiết kiệm RAM |
| Beam | Beam Search | Giữ lại beam_width trạng thái tốt nhất mỗi bước |

### Local Search

| Nút UI | Thuật toán | Ghi chú |
|--------|------------|---------|
| SHC | Simple Hill Climbing | Chọn neighbor tốt hơn đầu tiên |
| S-AHC | Steepest Ascent Hill Climbing | Chọn neighbor tốt nhất |
| StoHC | Stochastic Hill Climbing | Chọn ngẫu nhiên trong các neighbor tốt hơn |
| SA | Simulated Annealing | Chấp nhận bước xấu với xác suất giảm dần |
| Gen | Genetic Algorithm | Chọn lọc, lai ghép, đột biến trên chuỗi hành động |

### Môi trường phức tạp

| Nút UI | Thuật toán | Ghi chú |
|--------|------------|---------|
| And-Or | And-Or Graph Search | Mô phỏng tìm kiếm trên đồ thị AND-OR |
| B-BFS | Belief BFS | BFS trên các trạng thái sinh từ belief state |
| B-IDS | Belief IDS | IDS trên belief state |
| B-A Star | Belief A* | A* trên belief state |
| B-Greedy | Belief Greedy | Greedy trên belief state |
| B-Beam | Belief Beam | Beam search trên belief state |

### CSP & Reinforcement Learning

| Nút UI | Thuật toán | Ghi chú |
|--------|------------|---------|
| BackTrack | Backtracking | Thử-gán-quay lui theo ràng buộc |
| ForCheck | Forward Checking | Backtracking kèm loại bỏ giá trị không hợp lệ sớm |
| Q-Learn | Q-Learning | Học tăng cường model-free với Q-table |

**Belief state:** nhập các ô chưa biết bằng dấu `-`, ví dụ `123--45--`. Các thuật toán B-* yêu cầu belief input trước khi chạy.

---

## Yêu cầu

- Python 3.x
- Pygame
- Matplotlib
- NumPy

---

## Cài đặt và chạy

```bash
git clone https://github.com/House1904/Personal_Project_AI.git
cd Personal_Project_AI
pip install pygame matplotlib numpy
python main.py
```

---

## Hướng dẫn sử dụng

### Nhập trạng thái ban đầu

Trong ô nhập liệu phía dưới giao diện:

- **Trạng thái đầy đủ:** 9 ký tự `0`–`8`, không trùng lặp. Ví dụ: `265087431`
- **Belief state:** dùng `-` cho ô chưa biết. Ví dụ: `123--45--`

Nhấn `Enter` để áp dụng.

### Chạy thuật toán

Chọn một trong 22 nút thuật toán trên giao diện. Panel **Details** hiển thị:

- Runtime
- Nodes Expanded
- Search Depth
- Steps

### Điều khiển animation

| Nút | Chức năng |
|-----|-----------|
| Previous | Quay về bước trước |
| Next | Tiến tới bước tiếp theo |
| Stop | Dừng animation |
| Play | Tiếp tục animation |
| Reset | Khôi phục trạng thái ban đầu |
| Compare | Vẽ biểu đồ so sánh các thuật toán đã chạy |

### Ghi log

Mỗi lần chạy ghi một dòng vào `algorithm_results_log.csv`:

```
Start State, Algorithm, Runtime, Nodes Expanded, Search Depth
```

---

## So sánh hiệu suất (gợi ý)

| Nhóm | Điểm mạnh | Hạn chế |
|------|-----------|---------|
| Uninformed (BFS, UCS, IDS) | Đảm bảo lời giải tối ưu (nếu có) | Tốn thời gian/bộ nhớ trên không gian lớn |
| Informed (A*, IDA*, Greedy) | Nhanh hơn nhờ heuristic | Greedy/Beam không luôn tối ưu |
| Local search (HC, SA, Gen) | Nhanh, phù hợp không gian lớn | Không đảm bảo lời giải hoặc lời giải tối ưu |
| Belief search | Xử lý trạng thái không đầy đủ | Chi phí cao khi nhiều trạng thái khả dĩ |
| CSP | Phù hợp bài toán ràng buộc | Forward Checking ít lợi ích trên 8-Puzzle |
| Q-Learning | Học từ kinh nghiệm | Phụ thuộc huấn luyện và tham số |

---

## Hướng phát triển

- Sinh bản đồ ngẫu nhiên theo độ khó
- Kéo-thả ô để nhập trạng thái
- Lưu/tải lịch sử giải và Q-table
- Gợi ý thuật toán phù hợp theo tiêu chí (tốc độ, số bước, bộ nhớ)
- Triển khai phiên bản web (Streamlit / Flask)
- Chế độ người chơi tự giải và so sánh với máy

---

## Giấy phép

Dự án được cấp phép theo [MIT License](LICENSE).

---

## Tham khảo

- [8-Puzzle Solver Web App – AbdElRahman Osama](https://8-puzzle.streamlit.app/)
- [eight-puzzle-solver – Elzawawy](https://github.com/Elzawawy/eight-puzzle-solver)
- [8-Puzzle-Solver – yousefkotp](https://github.com/yousefkotp/8-Puzzle-Solver)
- [8-puzzle-solver – dgurkaynak](https://github.com/dgurkaynak/8-puzzle-solver)
- [pynpuzzle – mahdavipanah](https://github.com/mahdavipanah/pynpuzzle)
