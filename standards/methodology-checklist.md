# CHECKLIST PHƯƠNG PHÁP NGHIÊN CỨU

> Hướng dẫn thiết kế phương pháp nghiên cứu cho đề tài NCKH lĩnh vực kinh tế, quản trị

---

## 1. Nghiên cứu định lượng (Quantitative Research)

### 1.1. Thiết kế nghiên cứu

- [ ] Xác định loại thiết kế: mô tả, tương quan, nhân quả, thực nghiệm
- [ ] Xác định biến số: độc lập, phụ thuộc, trung gian, điều tiết, kiểm soát
- [ ] Xây dựng mô hình nghiên cứu (research model)
- [ ] Phát triển giả thuyết nghiên cứu có cơ sở lý thuyết

### 1.2. Chọn mẫu

#### Phương pháp chọn mẫu

| Phương pháp | Mô tả | Ưu điểm | Hạn chế |
|-------------|-------|---------|---------|
| Ngẫu nhiên đơn giản | Mỗi phần tử có xác suất bằng nhau | Đại diện cao | Cần danh sách tổng thể |
| Phân tầng | Chia tổng thể thành các nhóm, chọn mẫu từ mỗi nhóm | Đảm bảo đại diện từng nhóm | Phức tạp |
| Chùm (Cluster) | Chọn ngẫu nhiên một số cụm, khảo sát toàn bộ | Tiết kiệm | Sai số cao hơn |
| Thuận tiện | Chọn đối tượng dễ tiếp cận | Dễ thực hiện | Đại diện thấp |
| Hạn ngạch (Quota) | Phi xác suất, đảm bảo tỷ lệ nhóm | Kiểm soát cấu trúc | Thiên kiến chọn mẫu |

#### Tính cỡ mẫu

| Phương pháp phân tích | Quy tắc cỡ mẫu | Nguồn |
|----------------------|-----------------|-------|
| EFA | n >= 5 x (số biến quan sát), tối thiểu 100 | Hair et al. (2019) |
| CFA | n >= 200, hoặc 5:1 đến 10:1 | Kline (2023) |
| CB-SEM (AMOS) | n >= 200, tối ưu 200–400 | Hair et al. (2019) |
| PLS-SEM | 10 x (số đường dẫn lớn nhất vào construct) | Hair et al. (2022) |
| Hồi quy đa biến | n >= 50 + 8m (m = số biến độc lập) | Tabachnick & Fidell (2019) |
| G*Power | Tính chính xác dựa trên power analysis | Faul et al. (2009) |

- [ ] Xác định phương pháp chọn mẫu phù hợp
- [ ] Tính cỡ mẫu theo công thức
- [ ] Dự phòng tỷ lệ không phản hồi (thường 10–20%)

### 1.3. Thang đo

#### Quy trình phát triển thang đo

1. **Thu thập thang đo**: Từ các nghiên cứu trước (adapted scales)
2. **Dịch thuật**: Dịch sang tiếng Việt, dịch ngược (back-translation)
3. **Đánh giá chuyên gia**: 3–5 chuyên gia đánh giá nội dung
4. **Khảo sát thử (Pilot test)**: 30–50 mẫu
5. **Điều chỉnh**: Dựa trên kết quả pilot

#### Thang Likert

| Loại | Mô tả | Khi nào sử dụng |
|------|-------|-----------------|
| 5 điểm | 1-Hoàn toàn không đồng ý đến 5-Hoàn toàn đồng ý | Phổ biến nhất, đơn giản |
| 7 điểm | 1-Rất không đồng ý đến 7-Rất đồng ý | Phân biệt tốt hơn, nên dùng cho PLS-SEM |

- [ ] Xác định nguồn gốc từng thang đo (trích dẫn)
- [ ] Thực hiện dịch thuật và dịch ngược
- [ ] Đánh giá nội dung bởi chuyên gia
- [ ] Pilot test (30–50 mẫu)
- [ ] Điều chỉnh thang đo dựa trên pilot

### 1.4. Thu thập dữ liệu

- [ ] Thiết kế bảng hỏi (rõ ràng, không dẫn dắt)
- [ ] Chọn hình thức: trực tiếp, online (Google Forms, SurveyMonkey), kết hợp
- [ ] Lên kế hoạch thời gian thu thập
- [ ] Chuẩn bị thư ngỏ, cam kết bảo mật
- [ ] Kiểm tra tỷ lệ phản hồi

### 1.5. Phân tích dữ liệu

#### Quy trình phân tích (CB-SEM)

```
Bước 1: Làm sạch dữ liệu
    ↓
Bước 2: Thống kê mô tả
    ↓
Bước 3: Cronbach's Alpha (α >= 0.7)
    ↓
Bước 4: EFA (KMO >= 0.5, factor loading >= 0.5)
    ↓
Bước 5: CFA (Model fit: CFI >= 0.9, RMSEA <= 0.08)
    ↓
Bước 6: SEM (Kiểm định giả thuyết, p-value < 0.05)
```

#### Quy trình phân tích (PLS-SEM)

```
Bước 1: Làm sạch dữ liệu
    ↓
Bước 2: Thống kê mô tả
    ↓
Bước 3: Đánh giá Measurement Model (Outer Model)
    - Indicator reliability (Outer loading >= 0.708)
    - Internal consistency (CR >= 0.7, Cronbach's α >= 0.7)
    - Convergent validity (AVE >= 0.5)
    - Discriminant validity (HTMT < 0.85 hoặc 0.90)
    ↓
Bước 4: Đánh giá Structural Model (Inner Model)
    - Collinearity (VIF < 5, tốt nhất < 3)
    - Path coefficients & significance (Bootstrap 5000)
    - R² (0.75 mạnh, 0.50 trung bình, 0.25 yếu)
    - f² (0.35 lớn, 0.15 trung bình, 0.02 nhỏ)
    - Q² (> 0, predictive relevance)
    ↓
Bước 5: Phân tích bổ sung (nếu có)
    - Mediation (indirect effects)
    - Moderation (interaction terms)
    - Multi-Group Analysis (MGA)
```

#### Tiêu chí đánh giá

| Tiêu chí | CB-SEM (AMOS) | PLS-SEM (SmartPLS) |
|----------|---------------|-------------------|
| Độ tin cậy | Cronbach's α >= 0.7 | CR >= 0.7 |
| Hội tụ | AVE >= 0.5 | AVE >= 0.5 |
| Phân biệt | √AVE > Correlation | HTMT < 0.85 |
| Model Fit | CFI >= 0.9, RMSEA <= 0.08, SRMR <= 0.08 | SRMR < 0.08 |
| Giả thuyết | p < 0.05 | p < 0.05 (Bootstrap 5000) |

- [ ] Chọn phương pháp phân tích phù hợp (CB-SEM vs. PLS-SEM)
- [ ] Chuẩn bị phần mềm (SPSS, AMOS, SmartPLS, R)
- [ ] Làm sạch dữ liệu, xử lý missing values
- [ ] Thống kê mô tả
- [ ] Đánh giá mô hình đo lường
- [ ] Đánh giá mô hình cấu trúc
- [ ] Phân tích trung gian, điều tiết (nếu có)
- [ ] Kiểm tra robustness

---

## 2. Nghiên cứu định tính (Qualitative Research)

### 2.1. Thiết kế nghiên cứu

| Phương pháp | Mô tả | Phù hợp khi |
|-------------|-------|-------------|
| Phỏng vấn sâu (In-depth Interview) | Phỏng vấn cá nhân theo hướng dẫn bán cấu trúc | Cần hiểu sâu quan điểm, trải nghiệm |
| Thảo luận nhóm (Focus Group) | Thảo luận 6–10 người theo chủ đề | Cần đa dạng quan điểm |
| Nghiên cứu tình huống (Case Study) | Nghiên cứu sâu 1–5 trường hợp | Cần phân tích hiện tượng phức tạp |
| Phân tích nội dung (Content Analysis) | Phân tích tài liệu, văn bản | Cần phân tích dữ liệu thứ cấp |
| Delphi | Nhiều vòng lấy ý kiến chuyên gia | Cần đồng thuận chuyên gia |

### 2.2. Chọn mẫu định tính

| Phương pháp | Cỡ mẫu tham khảo | Nguyên tắc |
|-------------|-------------------|-----------|
| Phỏng vấn sâu | 15–30 người | Bão hòa thông tin (saturation) |
| Thảo luận nhóm | 2–4 nhóm (6–10 người/nhóm) | Đa dạng đặc điểm |
| Case Study | 1–5 trường hợp | Tiêu biểu, có tính đại diện |
| Delphi | 10–30 chuyên gia | Đa dạng lĩnh vực |

### 2.3. Công cụ thu thập

- [ ] Xây dựng hướng dẫn phỏng vấn (interview guide) bán cấu trúc
- [ ] Câu hỏi mở, không dẫn dắt
- [ ] Pilot test hướng dẫn phỏng vấn (2–3 người)
- [ ] Chuẩn bị thiết bị ghi âm, ghi hình (nếu được phép)
- [ ] Mẫu đồng ý tham gia (informed consent)

### 2.4. Phân tích dữ liệu định tính

| Phương pháp | Mô tả | Phần mềm |
|-------------|-------|----------|
| Phân tích chủ đề (Thematic Analysis) | Xác định, phân tích các chủ đề từ dữ liệu | NVivo, Atlas.ti |
| Phân tích nội dung (Content Analysis) | Mã hóa và phân loại nội dung | NVivo |
| Grounded Theory | Xây dựng lý thuyết từ dữ liệu | NVivo, Atlas.ti |
| Phân tích diễn ngôn | Phân tích ngôn ngữ, bối cảnh | NVivo |

- [ ] Phiên âm (transcribe) đầy đủ
- [ ] Mã hóa dữ liệu (open coding, axial coding, selective coding)
- [ ] Xác định chủ đề (themes)
- [ ] Kiểm tra tính tin cậy (member checking, triangulation)
- [ ] Sử dụng phần mềm hỗ trợ (nếu có)

---

## 3. Nghiên cứu hỗn hợp (Mixed Methods)

### 3.1. Các thiết kế phổ biến

| Thiết kế | Mô tả | Khi nào sử dụng |
|----------|-------|-----------------|
| **Sequential Exploratory** (Định tính trước) | Định tính → Định lượng | Khám phá vấn đề mới, phát triển thang đo |
| **Sequential Explanatory** (Định lượng trước) | Định lượng → Định tính | Giải thích kết quả định lượng |
| **Convergent Parallel** (Song song) | Định tính + Định lượng (đồng thời) | So sánh, đối chiếu kết quả |
| **Embedded** (Lồng ghép) | Một phương pháp chính, một hỗ trợ | Bổ sung chiều sâu |

### 3.2. Checklist nghiên cứu hỗn hợp

- [ ] Justification: lý do chọn mixed methods (không phải chỉ vì "phong phú hơn")
- [ ] Xác định thiết kế cụ thể (Sequential, Convergent, Embedded)
- [ ] Xác định trình tự: giai đoạn nào trước, giai đoạn nào sau
- [ ] Mô tả cách tích hợp (integration) kết quả hai giai đoạn
- [ ] Áp dụng checklist riêng cho từng giai đoạn (định lượng + định tính)

---

## 4. Đạo đức nghiên cứu

### 4.1. Checklist đạo đức

- [ ] Informed Consent: đối tượng khảo sát được thông báo đầy đủ về mục đích nghiên cứu
- [ ] Tự nguyện: đối tượng có quyền từ chối hoặc rút khỏi nghiên cứu bất kỳ lúc nào
- [ ] Bảo mật: thông tin cá nhân được bảo mật, dữ liệu được mã hóa
- [ ] Không gây hại: nghiên cứu không gây tổn hại cho đối tượng
- [ ] Trung thực: không bịa đặt, thao túng dữ liệu
- [ ] Trích dẫn: ghi nhận đầy đủ nguồn tài liệu, không đạo văn

### 4.2. Xin phê duyệt đạo đức (nếu cần)
- Đề tài liên quan đến con người (khảo sát, phỏng vấn): nên có phê duyệt
- Dữ liệu nhạy cảm (tài chính, sức khỏe): bắt buộc
- Liên hệ Hội đồng Đạo đức Nghiên cứu (IRB) của trường

---

## 5. Bảng tổng hợp phương pháp

### 5.1. Ma trận câu hỏi - Phương pháp

| Câu hỏi nghiên cứu | Dữ liệu cần thiết | Phương pháp thu thập | Phương pháp phân tích | Phần mềm |
|--------------------|--------------------|---------------------|----------------------|----------|
| CQ1: [Nội dung] | [Loại dữ liệu] | [Phương pháp] | [Phương pháp] | [Phần mềm] |
| CQ2: [Nội dung] | [Loại dữ liệu] | [Phương pháp] | [Phương pháp] | [Phần mềm] |
| CQ3: [Nội dung] | [Loại dữ liệu] | [Phương pháp] | [Phương pháp] | [Phần mềm] |

### 5.2. Hướng dẫn chọn phương pháp phân tích

```
Mục tiêu nghiên cứu là gì?
├── Mô tả → Thống kê mô tả
├── So sánh → T-test, ANOVA
├── Tương quan → Pearson, Spearman
├── Dự báo
│   ├── 1 biến phụ thuộc → Hồi quy đa biến
│   └── Nhiều biến phụ thuộc → MANOVA
├── Kiểm định mô hình
│   ├── Mô hình đơn giản → Hồi quy
│   ├── Mô hình phức tạp (trung gian, điều tiết)
│   │   ├── Dữ liệu lớn (n>200), phân phối chuẩn → CB-SEM (AMOS)
│   │   └── Dữ liệu nhỏ, khám phá → PLS-SEM (SmartPLS)
│   └── Phân tích nhóm → Multi-Group Analysis
└── Khám phá
    ├── Phỏng vấn → Phân tích chủ đề
    └── Tài liệu → Phân tích nội dung
```

---

## 6. Tài liệu tham khảo phương pháp

### Sách tham khảo chính

1. Hair, J. F., Black, W. C., Babin, B. J., & Anderson, R. E. (2019). *Multivariate data analysis* (8th ed.). Cengage.
2. Hair, J. F., Hult, G. T., Ringle, C. M., & Sarstedt, M. (2022). *A primer on partial least squares structural equation modeling (PLS-SEM)* (3rd ed.). Sage.
3. Creswell, J. W., & Creswell, J. D. (2023). *Research design: Qualitative, quantitative, and mixed methods approaches* (6th ed.). Sage.
4. Kline, R. B. (2023). *Principles and practice of structural equation modeling* (5th ed.). Guilford Press.
5. Tabachnick, B. G., & Fidell, L. S. (2019). *Using multivariate statistics* (7th ed.). Pearson.
