# 🧠 ZOS Skills — Bộ Skill Chung Cho 3 Môi Trường

> **Repo chính thức:** `hoanglamtruong0961/zos-skills` *(Public)*  
> **Phạm vi sử dụng:** **Antigravity Local** · **Antigravity Cloud** · **Gemini Chat (`@GitHub`)**

---

## 1. Mục Tiêu

Chuẩn hóa toàn bộ kỹ năng vận hành (Skills), quy trình phản biện chiến lược và chuẩn lưu trữ đầu ra dùng chung cho cả **3 môi trường AI** mà không bị phụ thuộc vào hạ tầng cục bộ:

1. **Antigravity Local:** Clone hoặc symlink thư mục `skills/` vào `.agents/skills/` của workspace.
2. **Antigravity Cloud:** Đọc trực tiếp từ GitHub repo `hoanglamtruong0961/zos-skills`.
3. **Gemini Chat (`@GitHub`):** Kết nối trực tiếp repo `hoanglamtruong0961/zos-skills` bằng tính năng `@GitHub` và gọi tên Skill tương ứng (ví dụ: áp dụng `skills/thaoluan/SKILL.md`).

---

## 2. Cấu Trúc Repo

```text
zos-skills/
├── README.md                 # Hướng dẫn dùng chung 3 môi trường & quy chuẩn bảo mật
├── SHARED_DRIVE.md           # Quy chuẩn lưu output về Google Drive chung ZOS-Outputs/ & Output-Link Gate
└── skills/
    └── thaoluan/
        └── SKILL.md          # Skill Thảo luận Chiến lược (4 CEO) & Mổ xẻ Link-by-Link (3 tầng giá trị)
```

---

## 3. Quy Chuẩn Bảo Mật (BẮT BUỘC — ZERO SECRETS)

Repo này để chế độ **Public** để **Gemini Chat `@GitHub`** và các môi trường Cloud đọc được trực tiếp. Mọi đóng góp vào repo bắt buộc tuân thủ:

- **TUYỆT ĐỐI 0% mật khẩu, 0% API key, 0% token** (GitHub PAT, Telegram Bot Token, Google OAuth secret, Chat token...).
- **TUYỆT ĐỐI 0% dữ liệu riêng tư / tài chính nội bộ** (số dư tài khoản, doanh thu/chi phí thật, thông tin cá nhân nhạy cảm, đường dẫn bí mật).
- Chỉ chứa **logic phương pháp luận, prompt khuôn mẫu, quy chuẩn đặt tên và cấu trúc output**.
