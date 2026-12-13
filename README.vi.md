# Nhận dạng lá cây

[English](README.md) | **Tiếng Việt**

Phân loại loài cây qua ảnh lá bằng đặc trưng thủ công (hình dạng, màu sắc, vân bề mặt, gân lá), PCA và mạng nơ-ron xác suất (PNN). Gồm hai đồ án môn học tại Trường ĐH Khoa học Tự nhiên, ĐHQG-HCM.

## Quy trình
Ảnh lá → tách nền → trích xuất đặc trưng → chuẩn hóa → PCA → PNN → loài cây

## Hai phiên bản
| | Ver1 (Khai thác dữ liệu) | Ver2 (Phân tích và xử lý ảnh) |
|---|---|---|
| Kích thước ảnh | 800×600 | 400×300 |
| Tách nền | Otsu + hình thái học | Ngưỡng thích nghi + hình thái học |
| Mô tả hình dạng | Generic Fourier Descriptor | Tỷ lệ hình học + Hu moments |
| Số đặc trưng | 53 | 43 |
| Cài đặt | PNN bằng NumPy | PNN vector hóa bằng PyTorch (GPU tùy chọn), trích xuất song song |
| Độ chính xác trên Foliage (PNN + PCA) | 88.42% | 93.17% |

## Kết quả trên bộ Foliage
Khoảng 6.000 ảnh, 60 loài, chia train/test 80/20 theo tỷ lệ lớp.

| Phương pháp | Độ chính xác |
|---|---|
| KNN + HOG (Ver1) | 85.83% |
| KNN, k=1 (Ver1) | 87.75% |
| PNN + PCA (Ver1) | 88.42% |
| PNN không PCA (Ver1) | 88.92% |
| SVM + HOG (Ver1) | 89.25% |
| **PNN + PCA (Ver2)** | **93.17%** |

**Lưu ý:** số chiều PCA và sigma được chọn trên tập test (Ver2 còn fit scaler và PCA trên toàn bộ dữ liệu), nên các con số này có thể cao hơn thực tế.

## Cấu trúc thư mục
- `Ver1(NDM)/`: notebook, báo cáo, slide
- `Ver2(PTXLA)/`: notebook, báo cáo, slide

## Cách chạy
```bash
pip install -r requirements.txt
```
- **Ver1:** đặt bộ Foliage theo cấu trúc `Dataset/<tên loài>/*.tif` cạnh notebook.
- **Ver2:** viết cho Kaggle. Thêm dataset và chỉnh `DATASET_PATH` (mặc định `/kaggle/input/dataset/Dataset`).

## Tác giả
- Trần Minh Trí
- Đinh Võ Công Danh

## Tham khảo
- A. Kadir, L. E. Nugroho, A. Susanto, P. I. Santosa. "Leaf Classification Using Shape, Color, and Texture Features." *International Journal of Computer Trends and Technology*, pp. 225-230, 2011.
- Le Thi Ngoc Trang. [Leaf Classification Project](https://github.com/Le-Thi-Ngoc-Trang-1209/Leaf_classification). GitHub, 2024.
- M.-K. Hu. "Visual Pattern Recognition by Moment Invariants." *IRE Transactions on Information Theory*, 8(2), pp. 179-187, 1962.

Danh sách tài liệu tham khảo đầy đủ nằm trong báo cáo có sẵn trong repo: [Ver1](Ver1%28NDM%29/Nhom18_BaoCaoCuoiKy_NDM.pdf), [Ver2](Ver2%28PTXLA%29/Nhom17_BaoCaoCuoiKy_Report_PT%26XLA.pdf).
