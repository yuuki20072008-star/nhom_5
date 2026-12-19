# nhom_5
phân tích dữ liệu chất lượng rượu vang 
# Kế hoạch phối hợp Nhóm — Đề 5: Chất lượng rượu vang

## 1. Mục tiêu
- Trả lời 2 câu hỏi dẫn dắt trên dữ liệu UCI Wine Quality (ID: 186):
  1. Chỉ số hoá học nào đi cùng điểm chất lượng cao?
  2. Vang đỏ và vang trắng khác nhau thế nào?
- Đảm bảo đủ 5 vai trò, mỗi thành viên có ít nhất 1 Pull Request đã merge vào `main`.

## 2. Phân công & lộ trình PR
| Thành viên | Vai trò | Nhánh | File chính | Trạng thái PR |
| :--- | :--- | :--- | :--- | :--- |
| [1.NGUYỄN THỊ PHƯƠNG THẢO] | Điều phối | `docs/coordination-plan` | `docs/coordination.md` | [Chờ/Đã merge] |
| [2.NGUYỄN THỊ HẢI YẾN] | Kỹ sư dữ liệu | `feat/data-cleaning` | `data/README.md`, `notebooks/01_clean_wine.ipynb` | [Chờ/Đã merge] |
| [3.NGUYỄN HỒNG DIỆP] | Phân tích viên | `feat/eda-quality` | `notebooks/02_analysis_wine.ipynb` | [Chờ/Đã merge] |
| [4.NGUYỄN THỊ MAI] | Trực quan, kể chuyện | `feat/charts-slides` | `reports/figures/`, `slides/README.md` | [Chờ/Đã merge] |
| [5.NGUYỄN THỊ MAI LAN] | Kiểm định, tài liệu | `docs/readme-ethics` | `README.md`, `ethics_checklist.md` | [Chờ/Đã merge] |

## 3. Lịch trình nhanh
- **Mốc 1:** Người 1 dựng repo; Người 2 tạo xong dữ liệu sạch & mở PR #1.
- **Mốc 2:** Người 5 duyệt PR #1 -> Người 3 chạy phân tích 2 câu hỏi & mở PR #2.
- - **Mốc 3:** Người 4 vẽ biểu đồ, dựng slide & mở PR #3.
- **Mốc 4:** Người 1 & Người 5 hoàn tất tài liệu, rà lỗi toàn bộ trên Colab & chốt nộp.
## 4. Nguồn dữ liệu & Ghi chú
- **Bộ dữ liệu:** UCI Wine Quality (`winequality-red.csv`, `winequality-white.csv`)
- **Nguồn:** UCI Machine Learning Repository (https://archive.ics.uci.edu/dataset/186/wine+quality)
- **Ngày tải:** 19/12/2026
- **Giấy phép:** CC BY 4.0 (tự do sử dụng cho mục đích học tập/nghiên cứu, có ghi nguồn)
- **Ghi chú:** Dữ liệu gốc phân tách bằng dấu chấm phẩy (`;`). Sau bước làm sạch ở `notebooks/01_clean_wine.ipynb`, cả nhóm thống nhất dùng chung file `data/wine_clean.csv` để tránh lệch kết quả.


