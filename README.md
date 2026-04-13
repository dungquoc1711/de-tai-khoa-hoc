# 📚 Skill: Viết đề tài Nghiên cứu Khoa học (NCKH)

Bộ skill hỗ trợ viết thuyết minh đề tài nghiên cứu khoa học ở 3 cấp:

- **Cấp Quốc gia**: Theo quy định Bộ Khoa học và Công nghệ
- **Cấp Bộ**: Theo quy định Bộ chủ quản (Bộ GD&ĐT và các Bộ chuyên ngành)
- **Cấp Trường**: Theo quy chế Đại học Kinh tế Quốc dân (NEU)

## 🎯 Tính năng chính

- Tạo thuyết minh đề tài theo đúng biểu mẫu từng cấp
- Phản biện tự động theo tiêu chí đánh giá chuẩn
- Kiểm tra định dạng, trình bày, trích dẫn APA 7
- Hỗ trợ thiết kế phương pháp nghiên cứu (định lượng, định tính, hỗn hợp)
- Lập dự toán kinh phí theo quy định

## 📁 Cấu trúc thư mục

```
research-proposal-skill/
├── SKILL.md                          # Bộ não trung tâm
├── README.md                         # File này
├── templates/
│   ├── national-level.md             # Mẫu cấp Quốc gia
│   ├── ministry-level.md             # Mẫu cấp Bộ
│   └── university-level.md           # Mẫu cấp ĐH KTQD
├── standards/
│   ├── review-criteria.md            # Tiêu chí phản biện
│   ├── writing-style-guide.md        # Quy chuẩn văn phong
│   ├── formatting-guide.md           # Quy chuẩn trình bày
│   └── methodology-checklist.md      # Checklist phương pháp
├── examples/
│   ├── economics-proposal.md         # Ví dụ đề tài kinh tế
│   └── management-proposal.md        # Ví dụ đề tài quản trị
└── references/
    └── legal-framework.md            # Khung pháp lý
```

## 🚀 Cách sử dụng

### Bước 1: Khởi tạo đề tài
```
/proposal [cấp] [lĩnh_vực]
```
VD: `/proposal quocgia kinh_te_so`

### Bước 2: Xây dựng đề cương
```
/outline [tên_đề_tài]
```

### Bước 3: Viết tổng quan nghiên cứu
```
/literature [chủ_đề] [số_lượng]
```

### Bước 4: Thiết kế phương pháp
```
/methodology [loại]
```

### Bước 5: Lập dự toán kinh phí
```
/budget [cấp]
```

### Bước 6: Kiểm tra và phản biện
```
/check-format     # Kiểm tra trình bày
/check-emdash     # Loại bỏ em dash
/full-review      # Phản biện toàn diện
```

## 📋 Các lệnh (Commands)

| Lệnh | Mô tả |
|-------|--------|
| `/proposal` | Khởi tạo thuyết minh đề tài |
| `/review` | Phản biện một mục cụ thể |
| `/check-format` | Kiểm tra định dạng |
| `/check-emdash` | Quét và loại bỏ em dash |
| `/methodology` | Hướng dẫn phương pháp nghiên cứu |
| `/budget` | Lập dự toán kinh phí |
| `/outline` | Tạo đề cương nghiên cứu |
| `/literature` | Hỗ trợ viết tổng quan |
| `/example` | Hiển thị ví dụ tham khảo |
| `/legal` | Tra cứu khung pháp lý |
| `/full-review` | Phản biện toàn diện |

## ⚠️ Quy tắc quan trọng

- **Hạn chế em dash (—)**: Skill tự động kiểm tra và thay thế ký tự em dash bằng các dấu câu phù hợp
- **APA 7th Edition**: Tất cả trích dẫn tuân thủ chuẩn APA 7
- **Ngôn ngữ học thuật**: Văn phong khoa học, khách quan, phi cá nhân

## 📄 Giấy phép

MIT License

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón. Vui lòng tạo Issue hoặc Pull Request trên GitHub.
