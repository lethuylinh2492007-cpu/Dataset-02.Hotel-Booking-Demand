
# DATASET 02 – HOTEL BOOKING DEMAND

**Nhóm 5 – Lập trình khoa học dữ liệu**

**Hướng B: Phân tích tính mùa vụ và giá phòng khách sạn**

## 1. Giới thiệu đề tài

Đề tài tập trung phân tích tính mùa vụ của nhu cầu đặt phòng và sự biến động giá phòng tại hai loại khách sạn: City Hotel và Resort Hotel.

Thông qua quá trình làm sạch, thống kê và trực quan hóa dữ liệu, nhóm hướng đến các mục tiêu:

- Phân tích nhu cầu đặt phòng theo tháng, mùa và năm.
- Phân tích giá phòng ADR theo mùa.
- So sánh City Hotel và Resort Hotel.
- Đánh giá mối liên hệ giữa nhu cầu đặt phòng và giá phòng.
- Phân tích biến động giá và tỷ lệ hủy phòng.
- Đề xuất giải pháp quản lý khách sạn theo mùa.

## 2. Thành viên và phân công công việc

| STT | Mã sinh viên | Họ và tên | Công việc |
| --- | --- | --- | --- |
| 1 | A55144 | Vũ Thành Tráng | Khám phá, làm sạch, tạo thuộc tính mới và phân tích đặc điểm giá phòng, lưu trú |
| 2 | A54792 | Lê Thị Thuỳ Linh | Phân tích nhu cầu đặt phòng theo thời gian, mùa vụ và so sánh ADR theo mùa |
| 3 | A54289 | Nguyễn Thị Thuỷ | Phân tích mối tương quan giữa nhu cầu và giá phòng, tỷ lệ hủy theo mùa và mức độ biến động giá |

## 3. Giới thiệu bộ dữ liệu

- Tên bộ dữ liệu: Hotel Booking Demand.
- Nguồn: [Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand).
- Thời gian quan sát: 07/2015 – 08/2017.
- Đối tượng: City Hotel và Resort Hotel.
- Định dạng: CSV.

### Kết quả trước và sau khi làm sạch

| Chỉ tiêu | Trước xử lý | Sau xử lý |
| --- | ---: | ---: |
| Số bản ghi | 119.390 | 87.229 |
| Số thuộc tính | 32 | 43 |
| Số ô thiếu dữ liệu | 129.425 | 0 |
| Số dòng trùng lặp | 31.994 | 0 |
| Tỷ lệ hủy phòng | 37,04% | 27,52% |
| ADR trung bình (EUR) | 101,83 | 106,52 |
| Số ngày đặt trước trung bình | 104,01 | 79,97 |

## 4. Công cụ sử dụng

- Python: Xử lý và phân tích dữ liệu.
- Pandas, NumPy: Làm sạch và thống kê dữ liệu.
- Matplotlib, Seaborn: Trực quan hóa dữ liệu.
- Jupyter Notebook: Xây dựng và thực thi chương trình.
- Power BI: Xây dựng Dashboard tương tác.
- GitHub: Quản lý mã nguồn và phối hợp giữa các thành viên.

## 5. Quy trình thực hiện

```mermaid
flowchart LR
    A[CSV gốc] --> B[Notebook 01: Làm sạch và tạo thuộc tính]
    B --> C[CSV đã làm sạch]
    C --> D[Notebook 02: Nhu cầu và ADR]
    C --> E[Notebook 03: So sánh khách sạn]
    C --> F[Power BI: Dashboard]
```

### 5.1. Notebook 01 – Khám phá và làm sạch dữ liệu

File: `01_data_cleaning.ipynb`

Nội dung thực hiện:

- Khám phá kích thước, kiểu dữ liệu và giá trị thiếu.
- Xử lý giá trị thiếu và dữ liệu trùng lặp.
- Loại bỏ các bản ghi không có khách và có ADR âm.
- Giữ lại các bản ghi có ADR bằng 0 và số đêm lưu trú bằng 0 vì chưa đủ cơ sở xác định là dữ liệu sai.
- Phát hiện và đánh dấu ngoại lệ bằng phương pháp IQR.
- Tạo thêm 11 thuộc tính phục vụ phân tích.
- Xuất file `hotel_bookings_cleaned.csv`.

Các câu hỏi phân tích bổ sung:

1. Giá phòng khác nhau như thế nào giữa các phân khúc khách hàng?
2. Khách đến cuối tuần có ADR khác khách đến ngày thường không?
3. City Hotel và Resort Hotel khác nhau như thế nào về thời gian lưu trú và giá phòng?

### 5.2. Notebook 02 – Phân tích nhu cầu đặt phòng và giá phòng theo mùa

File: `02_data_analysis.ipynb`

Các câu hỏi phân tích:

1. Nhu cầu đặt phòng thay đổi như thế nào theo tháng?
2. Nhu cầu đặt phòng thay đổi như thế nào theo mùa?
3. Nhu cầu đặt phòng thay đổi như thế nào qua các năm?
4. ADR trung vị giữa City Hotel và Resort Hotel chênh lệch như thế nào theo mùa?
5. ADR trung bình và trung vị thay đổi như thế nào theo mùa?
6. Nhu cầu đặt phòng theo mùa giữa hai khách sạn trong năm 2016 khác nhau như thế nào?

Nhóm phân tích bổ sung năm 2016 vì đây là năm duy nhất có đủ 12 tháng dữ liệu. Việc so sánh giữa các năm được thực hiện theo cùng kỳ tháng 7–8 để hạn chế ảnh hưởng của thời gian quan sát không đồng đều.

### 5.3. Notebook 03 – So sánh City Hotel và Resort Hotel

File: `03_data_comparison.ipynb`

Các câu hỏi tương ứng câu 7–10 trong báo cáo:

7. Nhu cầu đặt phòng và giá phòng trung vị có cùng biến động theo tháng không?
8. Tỷ lệ hủy phòng thay đổi như thế nào theo mùa giữa hai khách sạn?
9. Giá phòng biến động mạnh nhất vào những tháng nào?
10. Mức độ dao động giá phòng khác nhau như thế nào giữa hai khách sạn?

Phương pháp sử dụng:

- Hệ số tương quan Pearson.
- Tính tỷ lệ hủy phòng theo mùa.
- Tính phần trăm thay đổi ADR trung vị.
- Biểu đồ hộp (Boxplot).
- Khoảng tứ phân vị (IQR).

### 5.4. Phương pháp phân tích thống nhất

- Nhu cầu đặt phòng được tính theo tháng đến, bao gồm cả lượt đặt bị hủy.
- ADR được phân tích trên các lượt có trạng thái Check-Out.
- Sử dụng ADR trung vị để hạn chế ảnh hưởng của giá trị bất thường.
- Phân chia mùa theo tháng đến:

| Mùa | Tháng |
| --- | --- |
| Xuân | 3, 4, 5 |
| Hè | 6, 7, 8 |
| Thu | 9, 10, 11 |
| Đông | 12, 1, 2 |

## 6. Kết quả phân tích chính

- Trong giai đoạn 2015–2017, tháng 5 có nhu cầu đặt phòng trung bình cao nhất với 4.172 lượt.
- Riêng năm 2016, tháng 8 có nhu cầu cao nhất với 4.415 lượt.
- Mùa đông có nhu cầu đặt phòng thấp nhất trong cả hai phạm vi phân tích.
- ADR trung vị cao nhất vào mùa hè với 126 EUR/đêm và thấp nhất vào mùa đông với 70,48 EUR/đêm.
- City Hotel có ADR trung vị cao hơn Resort Hotel vào mùa xuân, thu và đông. Riêng mùa hè, Resort Hotel cao hơn 32,50 EUR/đêm.
- Nhu cầu đặt phòng và giá phòng có tương quan dương, với hệ số Pearson lần lượt là 0,74 và 0,69.
- Resort Hotel có giá phòng biến động mạnh hơn theo mùa.
- Thời gian lưu trú trung bình của Resort Hotel là 4,20 đêm, cao hơn City Hotel với 2,98 đêm.
- Tỷ lệ hủy phòng chung là 27,52%.
- Mùa hè có tỷ lệ hủy phòng cao nhất ở cả hai khách sạn.

## 7. Trực quan hóa dữ liệu bằng Power BI

File: `hotel_dashboard.pbix`

Dashboard gồm 3 trang:

### Trang 1 – Tổng quan

- Tổng số lượt đặt phòng.
- Số lượt lưu trú.
- Tỷ lệ hủy phòng.
- ADR trung vị.
- Số đêm lưu trú trung bình.
- Nhu cầu đặt phòng theo tháng và mùa.

### Trang 2 – Giá phòng

- ADR trung vị theo tháng và mùa.
- ADR theo phân khúc khách hàng.
- ADR theo loại ngày đến.
- So sánh giá phòng giữa hai khách sạn.

### Trang 3 – Hủy phòng

- Tỷ lệ hủy phòng theo mùa.
- Tỷ lệ hủy theo nhóm thời gian đặt trước.
- Tỷ lệ hủy theo phân khúc khách hàng.

Dashboard hỗ trợ bộ lọc theo năm, mùa và loại khách sạn.

## 8. Cấu trúc dự án

```text
data/
├── hotel_bookings.csv
└── hotel_bookings_cleaned.csv

notebooks/
├── 01_data_cleaning.ipynb
├── 02_data_analysis.ipynb
└── 03_data_comparison.ipynb

hotel_dashboard.pbix
README.md
```

## 9. Hướng dẫn chạy chương trình

### Bước 1: Cài đặt thư viện

```bash
pip install pandas numpy matplotlib seaborn notebook
```

### Bước 2: Mở Jupyter Notebook

```bash
jupyter notebook
```

### Bước 3: Chạy các Notebook theo thứ tự

1. `01_data_cleaning.ipynb`
2. `02_data_analysis.ipynb`
3. `03_data_comparison.ipynb`

Notebook 01 tạo file dữ liệu đã làm sạch. Notebook 02 và Notebook 03 sử dụng chung file dữ liệu này.

### Bước 4: Mở Dashboard

Mở file `hotel_dashboard.pbix` bằng Power BI Desktop để xem kết quả trực quan hóa. Nếu cần làm mới dữ liệu, cập nhật đường dẫn nguồn CSV rồi chọn Refresh.

## 10. Kết luận và đề xuất

### Đề xuất giải pháp

- Bố trí nhân sự và dịch vụ phù hợp với nhu cầu từng mùa.
- Cân nhắc triển khai chương trình khuyến mãi vào mùa đông.
- Xây dựng chính sách giá phù hợp với từng loại khách sạn.
- Theo dõi biến động giá trong giai đoạn chuyển mùa.
- Theo dõi tỷ lệ hủy phòng, đặc biệt vào mùa hè.

### Hạn chế của nghiên cứu

- Dữ liệu chỉ phản ánh hai khách sạn trong giai đoạn quan sát.
- Năm 2015 và 2017 không có đủ 12 tháng dữ liệu.
- Không có mã đặt phòng duy nhất nên việc xóa dữ liệu trùng lặp có thể ảnh hưởng đến kết quả.
- Một số giá trị ADR bằng 0 chưa được xác minh.
- Dữ liệu chưa bao gồm đầy đủ các yếu tố bên ngoài như thời tiết và sự kiện.
- Tương quan không chứng minh mối quan hệ nhân quả.

## 11. Báo cáo nhóm

[Báo cáo Hotel Booking Demand – Nhóm 5](https://docs.google.com/document/d/1aLQeM-17BnucXpxuaRePAA71fsvf2moDCcvbxY0Z2A4/edit)
