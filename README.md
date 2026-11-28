# Thu thập và khai phá dữ liệu tuyển dụng CNTT và Khoa học dữ liệu tại Việt Nam

Bài tập lớn học phần Khai phá dữ liệu (`ITEC3417`), Khoa học Cơ bản, Trường Đại học Mở TP. Hồ Chí Minh, thực hiện tháng 11/2026.

Dự án thực hiện trọn vẹn quy trình thu thập tin tuyển dụng thực tế từ ba nền tảng việc làm tại Việt Nam (CareerViet, TopCV, VietnamWorks), tiền xử lý dữ liệu và trích xuất 73 kỹ năng thành ma trận nhị phân, phân tích khám phá (EDA), gom cụm K-Means, khai phá luật kết hợp FP-Growth và phân lớp dự báo khoảng lương bằng Decision Tree cùng Random Forest.

Báo cáo hoàn chỉnh nằm tại [reports/Nhom08_BaoCao_BaiTapLon_HoanThien.docx](reports/Nhom08_BaoCao_BaiTapLon_HoanThien.docx).

## Thông tin học phần và nhóm thực hiện

- Giảng viên hướng dẫn: ThS. Huỳnh Tấn Phát
- Lớp: `DH24DS01`
- Nhóm thực hiện: Nhóm 08

| STT | Họ và tên | MSSV | Vai trò | Nhiệm vụ phụ trách | Đóng góp |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | Nguyễn Minh Khôi | 2451062020 | Nhóm trưởng | Thu thập dữ liệu TopCV, khai phá luật kết hợp FP-Growth (Bước 2.4), xây dựng mô hình phân lớp Decision Tree và Random Forest (Bước 2.5), rà soát báo cáo | 33,34% |
| 2 | Lê Trung Tín | 2451062039 | Thành viên | Tổ chức dự án, thu thập dữ liệu CareerViet và VietnamWorks, tổng hợp `raw_jobs_data.csv`, làm sạch và chuẩn hóa dữ liệu (Bước 2.1, xuất `clean_data.csv`), hỗ trợ hoàn thiện báo cáo | 33,33% |
| 3 | Đỗ Thành Trực | 2451062043 | Thành viên | Phân tích khám phá và thống kê mô tả (Bước 2.2), gom cụm K-Means (Bước 2.3), biên soạn báo cáo tổng kết và thiết kế slide thuyết trình | 33,33% |

## Cấu trúc thư mục

```text
DataMining-Open/
├── README.md
├── requirements.txt
├── .gitignore
├── config.py                                  # Cấu hình đường dẫn, mã hóa utf-8-sig và tỷ giá USD cố định
├── Giai Đoạn 1/
│   ├── Careerviet/
│   │   ├── base_tin.py                        # Lớp nền BaseCrawler dùng Playwright
│   │   └── careerviet(01).py                  # Crawler trang careerviet.vn (HTML + JSON-LD)
│   ├── Topcv/
│   │   ├── base_scraper.py                    # Chuẩn hóa URL, tạo job_id, kiểm tra schema và ghi CSV
│   │   ├── schema.json                        # Lược đồ JSON Schema cho bản ghi thô
│   │   └── scrape_topcv.py                    # Crawler trang topcv.vn (hỗ trợ checkpoint và --resume)
│   ├── Vietnamwork/
│   │   ├── base_tin.py                        # Lớp nền BaseCrawler dùng Playwright
│   │   └── vietnamworks.py                    # Crawler API tìm kiếm và chi tiết vietnamworks.com
│   └── data/
│       └── raw_jobs_data.csv                  # 1.473 tin thô (17 cột) gộp từ 3 nguồn
├── Giai Đoạn 2/
│   └── Nhom08_MiningPipeline.ipynb            # Notebook tích hợp toàn bộ Bước 2.1 đến 2.5
├── data/
│   ├── reference/
│   │   └── skill_dictionary.csv               # Từ điển 73 kỹ năng thuộc 7 nhóm kèm Regex
│   └── clean/
│       └── clean_data.csv                     # 1.162 tin sạch (93 cột) sau Bước 2.1
├── outputs/
│   ├── figures/
│   │   └── .gitkeep
│   └── tables/
│       ├── cleaning_audit_log.csv             # Nhật ký biến động số dòng qua từng bước làm sạch
│       ├── duplicate_candidates_review.csv    # Đối soát 38 cặp trùng (title, company)
│       ├── offdomain_review_sample.csv        # Danh sách 198 tin lạc ngành bị loại
│       ├── salary_regex_audit.csv             # Mẫu đối soát chuẩn hóa Regex mức lương đa sàn
│       ├── salary_unparsed_review.csv         # 2 bản ghi lương giữ chỗ ($ 1-1 /tháng)
│       ├── step21_regression.csv              # 68 ca kiểm thử hồi quy Bước 2.1 (68/68 PASS)
│       └── step21_summary.csv                 # Tóm tắt chỉ số đầu ra Bước 2.1
└── reports/
    └── Nhom08_BaoCao_BaiTapLon_HoanThien.docx # Báo cáo bài tập lớn hoàn chỉnh
```

## Phạm vi dữ liệu và quy trình xử lý

Tập dữ liệu thô được thu thập từ `2026-11-18T22:30:05+07:00` đến `2026-11-19T23:14:56+07:00` bằng 10 từ khóa chung trên cả ba sàn: 5 tên vị trí (`Business Analyst`, `AI Engineer`, `Data Analyst`, `Data Engineer`, `Data Scientist`) và 5 kỹ năng (`SQL`, `Python`, `Power BI`, `Tableau`, `Machine Learning`). Riêng VietnamWorks áp dụng thêm bộ lọc ngành CNTT (`parentId: 5`).

| Bước xử lý | Số dòng vào | Loại bỏ | Còn lại | Tỷ lệ giữ lại | Chi tiết |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 0. Dữ liệu thô (`raw_jobs_data.csv`) | 1.473 | 0 | 1.473 | 100,00% | CareerViet 755, TopCV 414, VietnamWorks 304 (17 cột) |
| 1. Loại lỗi tìm kiếm TopCV (`Tableau`) | 1.473 | 91 | 1.382 | 93,82% | 0/91 tin chứa từ khóa `Tableau` hoặc thuộc 5 vị trí mục tiêu |
| 2. Lọc tin lạc ngành | 1.382 | 198 | 1.184 | 80,38% | Loại tin bán hàng trực tiếp, ngoài ngành và thiếu kỹ năng chuyên môn |
| 3A. Khử trùng khóa kỹ thuật | 1.184 | 0 | 1.184 | 80,38% | Kiểm tra `job_id` và `URL_Goc` |
| 3B. Gộp trùng đa nguồn theo `(title, company)` | 1.184 | 22 | 1.162 | 78,89% | Đầu ra sạch: CareerViet 573, TopCV 310, VietnamWorks 279 |

Tệp `data/clean/clean_data.csv` gồm 1.162 dòng và 93 cột: 19 cột truy vết và chuẩn hóa (`job_id`, `site`, `URL_Goc`, `Timestamp`, `title`, `company`, `salary_raw`, `Luong_Min`, `Luong_Max`, `Luong_Mid`, `salary_status`, `Salary_Bracket`, `Location_Std`, `experience_raw`, `Exp_Min_Years`, `Exp_Group`, `Level`, `text_clean`, `skills_list`), 1 cột tổng số kỹ năng (`skill_count`) và 73 cột nhị phân `skill_*` thuộc 7 nhóm (`lang` 8, `framework` 10, `tool` 12, `cloud` 9, `db` 10, `domain` 16, `soft` 8).

Mọi mức lương USD quy đổi về triệu VNĐ/tháng theo tỷ giá cố định trong `config.py` là `1 USD = 25.646 VNĐ` (tỷ giá trung tâm Ngân hàng Nhà nước Việt Nam ngày 19/11/2026). Chỉ các bản ghi có đủ hai cận lương (`salary_status == "range"`) mới tính `Luong_Mid` và phân nhóm `Salary_Bracket` (`Duoi_15M`, `15M_30M`, `Tren_30M`). Các bản ghi thỏa thuận hoặc một cận giữ giá trị khuyết (`NaN`).

## Cài đặt môi trường

Dự án chạy trên Python 3.13. Từ thư mục gốc `DataMining-Open/`, tạo môi trường ảo và cài thư viện từ `requirements.txt`.

Windows (PowerShell):

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

macOS hoặc Linux:

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Nếu cần chạy lại các trình thu thập dữ liệu bằng Playwright, cài thêm trình duyệt Chromium:

```powershell
.\.venv\Scripts\python.exe -m playwright install chromium
```

Kiểm tra cấu hình đường dẫn và tệp dữ liệu sau khi cài đặt:

```powershell
.\.venv\Scripts\python.exe config.py
```

## Cách chạy mã nguồn

### Chạy notebook khai phá dữ liệu (Bước 2.1 đến 2.5)

Mở `Giai Đoạn 2/Nhom08_MiningPipeline.ipynb` bằng Jupyter Notebook với kernel `.venv` và chọn **Restart & Run All**:

```powershell
.\.venv\Scripts\jupyter.exe notebook "Giai Đoạn 2/Nhom08_MiningPipeline.ipynb"
```

Notebook cũng chạy trực tiếp trên Google Colab. Cell đầu tiên tự kiểm tra `config.py`; nếu chưa có trong môi trường Colab, mã lệnh tự động clone repository `https://github.com/atinasinf/DataMining-Open.git` về `/content/DataMining-Open` để nạp cấu hình và dữ liệu.

### Chạy lại crawler (Giai đoạn 1)

Chạy TopCV từ thư mục gốc `DataMining-Open/`:

```powershell
# Chạy thử nhanh 10 tin trên trang đầu
.\.venv\Scripts\python.exe "Giai Đoạn 1/Topcv/scrape_topcv.py" --pages 1 --max-jobs 10

# Chạy đầy đủ và tiếp tục khi bị ngắt
.\.venv\Scripts\python.exe "Giai Đoạn 1/Topcv/scrape_topcv.py" --pages 40 --out raw_topcv.csv
.\.venv\Scripts\python.exe "Giai Đoạn 1/Topcv/scrape_topcv.py" --resume
```

Crawler CareerViet và VietnamWorks dùng import tương đối từ `base_tin.py` và mặc định xuất CSV về `data/raw/` tại thư mục gốc. Chuyển vào thư mục `Giai Đoạn 1` trước khi gọi bằng cờ `-m`:

```powershell
cd "Giai Đoạn 1"
..\.venv\Scripts\python.exe -m "Careerviet.careerviet(01)" --max-jobs 20 --headed
..\.venv\Scripts\python.exe -m Vietnamwork.vietnamworks --max-jobs 20 --headed
```

Bỏ `--max-jobs 20` để chạy đủ toàn bộ 10 từ khóa mặc định. Các crawler ghi log lỗi chi tiết (nếu có) ra tệp `.failures.jsonl` cùng thư mục đầu ra.

## Tóm tắt kết quả khai phá

### Phân tích khám phá (Bước 2.2)

Trong 1.162 tin sạch, có 806 tin lương thỏa thuận (69,36%), 302 tin đủ hai cận lương (25,99%), 48 tin một cận (4,13%) và 6 tin thiếu (0,52%). Trên 302 tin có `Luong_Mid`, mức lương trung vị là 22,50 triệu VNĐ/tháng (trung bình 24,60 triệu, IQR 12,50 triệu). Trung vị tăng theo cấp bậc: Intern 3,00 triệu (n = 13), Fresher 14,75 triệu (n = 22), Junior 20,00 triệu (n = 119), Middle 25,00 triệu (n = 64), Senior 29,25 triệu (n = 32) và Lead/Manager 30,00 triệu (n = 46).

Theo địa điểm, Hà Nội chiếm 635 tin (54,65%, trung vị 25,00 triệu trên 185 tin có lương), TP.HCM chiếm 365 tin (31,41%, trung vị 22,50 triệu trên 78 tin) và Đà Nẵng có 13 tin (1,12%, 2 tin có lương). Hai kỹ năng đứng đầu toàn tập thuộc nhóm kỹ năng mềm là Tiếng Anh (43,29%) và Giao tiếp (41,48%). Riêng trong 6 nhóm chuyên môn, nhóm dẫn đầu gồm SQL (39,33%), Artificial Intelligence (36,40%), Python (29,17%), Power BI (27,54%), Excel (25,73%) và Testing/UAT (25,65%).

### Gom cụm K-Means (Bước 2.3)

Thuật toán K-Means chạy trên 73 cột kỹ năng nhị phân (`random_state=42`, `n_init=20`) với `K = 4` (WCSS 6.071,61; Silhouette 0,0549). Silhouette ở mức thấp do các kỹ năng nền như SQL, Tiếng Anh, Giao tiếp và AI xuất hiện đan xen ở nhiều vị trí.

| Cụm | Nhãn mô tả | Số tin (%) | Kỹ năng TB/tin | Trung vị lương (n có lương) | Kỹ năng chiếm tỷ lệ cao |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 0 | Phân tích dữ liệu & BI | 310 (26,68%) | 8,04 | 20,51 triệu (n = 64) | Power BI (86,5%), Excel (74,8%), SQL (52,9%) |
| 1 | Nghiệp vụ & phân tích tổng hợp | 277 (23,84%) | 8,00 | 24,25 triệu (n = 56) | Giao tiếp (91,7%), Tiếng Anh (74,7%), SQL (45,5%) |
| 2 | AI, kiểm thử & BA mô tả ngắn | 389 (33,48%) | 4,17 | 24,00 triệu (n = 135) | AI (36,8%), Testing/UAT (36,2%), BA Docs (22,6%) |
| 3 | Kỹ thuật AI/ML & hệ thống | 186 (16,01%) | 13,72 | 28,21 triệu (n = 47) | Python (74,2%), AI (69,9%), API (57,5%), ML (54,3%) |

### Luật kết hợp FP-Growth (Bước 2.4)

Với ngưỡng `min_support = 0,03` (tối thiểu 35 JD) và `max_len = 4`, FP-Growth tìm ra 782 tập phổ biến, sinh 2.509 luật (Confidence >= 0,20) và giữ 1.148 luật đạt Confidence >= 0,40 cùng Lift > 1,20 (trong đó 1.026 luật có hệ quả đơn).

| Nhóm công nghệ | Luật tiêu biểu | Số JD | Support | Confidence | Lift |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Cloud / Container | `{Azure, GCP} -> {AWS}` | 36 | 0,0310 | 0,9730 | 12,70 |
| Cloud / Container | `{Kubernetes} -> {Docker}` | 37 | 0,0318 | 0,7400 | 11,78 |
| Data Engineering | `{Data Lake / Lakehouse} -> {Data Warehouse}` | 41 | 0,0353 | 0,7321 | 7,66 |
| AI / ML / GenAI | `{API, AI, Python} -> {LLM / GenAI / RAG}` | 46 | 0,0396 | 0,7419 | 5,04 |
| BA & BI | `{BPMN / UML} -> {BA Documentation}` | 36 | 0,0310 | 0,8182 | 5,14 |
| BA & BI | `{Excel, Power Query / Platform} -> {Power BI}` | 53 | 0,0456 | 0,8548 | 3,10 |

Kiểm tra bẫy độ tin cậy ở ngưỡng Confidence >= 0,65 và Lift <= 1,0 trả về 0 luật vì kỹ năng phổ biến nhất (Tiếng Anh) có Support 0,4329. Khi hạ xuống Confidence >= 0,40 và Lift <= 1,0 xuất hiện 16 luật nhiễu có vế phải là Tiếng Anh hoặc Giao tiếp, chẳng hạn `{Power BI, SQL} -> {Tiếng Anh}` (Confidence 0,4267; Lift 0,9857).

### Phân lớp khoảng lương (Bước 2.5)

Bài toán phân lớp dự đoán 3 nhãn `Duoi_15M` (47 tin), `15M_30M` (189 tin) và `Tren_30M` (66 tin) trên 302 mẫu công khai đủ khoảng lương, chia 80/20 phân tầng thành 241 mẫu Train và 61 mẫu Test (`random_state=42`). Đầu vào gồm 76 đặc trưng (73 cột kỹ năng, `Exp_Min_Years`, `Exp_Group`, `Location_Std`), loại bỏ toàn bộ cột dẫn xuất từ lương và `skill_count`; bước điền khuyết trung vị và mã hóa One-Hot nằm trong `Pipeline` để tránh rò rỉ dữ liệu.

| Mô hình | Cấu hình chính | Macro F1 (5-Fold CV) | Accuracy (Test, n = 61) | Macro F1 (Test, n = 61) | F1 lớp `Tren_30M` |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Decision Tree (không cắt tỉa) | `min_samples_leaf=1`, `ccp_alpha=0` | - | - | 0,543 | - |
| Decision Tree (cắt tỉa) | `min_samples_leaf=3`, `ccp_alpha=0,000268` | 0,555 | 0,623 | 0,561 | 0,429 |
| Random Forest | 300 cây, `max_depth=None`, `min_samples_leaf=2` | 0,597 | 0,656 | 0,578 | 0,333 |

Số năm kinh nghiệm (`Exp_Min_Years`) là biến phân tách mạnh nhất ở cả hai mô hình. Các trường hợp dự đoán lệch hai bậc (4 ca ở Decision Tree, 3 ca ở Random Forest) chủ yếu xuất phát từ tin BA yêu cầu tiếng Nhật (chưa nằm trong từ điển 73 kỹ năng), tin có khoảng lương gốc quá rộng (15 đến 50 triệu) hoặc tin khuyết số năm kinh nghiệm được điền bằng trung vị tập Train.

## Giới hạn của tập dữ liệu

- Toàn bộ 1.473 tin thô thu thập trong hai ngày 18 và 19/11/2026 nên không phản ánh biến động tuyển dụng theo mùa vụ cả năm và nghiêng về thị trường Hà Nội (54,65%).
- Tỷ lệ tin để lương thỏa thuận đạt 69,36% và hầu hết tin không ghi rõ lương Gross hay Net, khiến tập phân lớp chỉ còn 302 mẫu (61 mẫu kiểm tra).
- Ma trận 73 kỹ năng nhị phân dựa trên bộ từ khóa cố định, chưa đo mức độ thành thạo yêu cầu, chưa tách yêu cầu bắt buộc với ưu tiên và chưa phủ các ngoại ngữ khác ngoài tiếng Anh.
- Khu vực Đà Nẵng chỉ có 13 tin sạch và 2 tin công khai khoảng lương, chưa đủ cỡ mẫu để kết luận về mặt bằng lương miền Trung.
