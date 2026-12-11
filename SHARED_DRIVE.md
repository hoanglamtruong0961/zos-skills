# 📁 SHARED_DRIVE.md — Quy Chuẩn Lưu Output Chung (`ZOS-Outputs/`) & Output-Link Gate

> Mọi sản phẩm tạo ra khi chạy các Skill trong `zos-skills` (trên **Antigravity Local**, **Antigravity Cloud**, hoặc xuất tay từ **Gemini Chat**) đều quy về **Kho Google Drive Chung `ZOS-Outputs/`** để đồng bộ hiển thị lên Dashboard **ZangxSpace**.

---

## 1. Cấu Trúc Kho `ZOS-Outputs/`

Đường dẫn gốc trên Google Drive Workspace: `ZOS-Outputs/`

- `ZOS-Outputs/thaoluan/` — Kết quả phân tích chiến lược, phản biện Hội đồng 4 CEO, mổ xẻ Link-by-Link.
- `ZOS-Outputs/media/` — Hình ảnh, bản vẽ cắt kỹ thuật, poster, video.
- `ZOS-Outputs/saas/` — Tài liệu thiết kế SaaS, release notes, build/deploy notes.
- `ZOS-Outputs/reports/` — Báo cáo tổng hợp, nghiệm thu, audit.

---

## 2. Quy Chuẩn Đặt Tên File

```text
YYYYMMDD-[slug].md
```

- `YYYYMMDD`: Ngày tạo theo định dạng 8 chữ số (ví dụ `20261211`).
- `[slug]`: Tiếng Việt không dấu hoặc tiếng Anh, viết thường, ngăn cách bằng dấu `-` (ví dụ: `20261211-phan-tich-thi-truong-decor.md`).
- Không dùng khoảng trắng, dấu tiếng Việt hoặc ký tự đặc biệt trong tên file.

---

## 3. Output-Link Gate & Đồng Bộ Lên ZangxSpace

1. **Lưu file:** Ghi nội dung hoàn chỉnh vào đúng nhánh con trong `ZOS-Outputs/`.
2. **Lấy `output_link`:** Dùng link Google Drive của file vừa tạo (hoặc link GitHub commit/PR/Web app nếu là sản phẩm SaaS/Code).
3. **Trả kết quả khi DONE:** Mọi Task/Todolist/Job khi báo cáo `DONE` phải đính kèm cả:
   - `output_link`: Đường dẫn mở trực tiếp sản phẩm (`Mở sản phẩm ↗` trên ZangxSpace).
   - `result_summary`: Tóm tắt ngắn gọn kết quả đạt được.
4. **Quy tắc riêng cho chế độ Thảo luận:** Bài thảo luận chỉ dùng để **xem xét & đề xuất tối ưu** — **chỉ đồng bộ thành Task thực thi khi Leader chốt A&R**.
