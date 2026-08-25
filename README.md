# Track1_Day23_MHV_HoVaTen

- **Họ tên:** Hồ Thanh Bình
- **MHV:** 2A202601832
- **Dự án chọn làm:** AI Travel Planner (persona: solo traveler tự lên lịch trình)
- **Metrics Pack:** [metrics-pack.md](./metrics-pack.md)
- **AI Support Log:** [ai-support-log.md](./ai-support-log.md)

## Điều tôi mang về áp dụng cho dự án thật

Core action rõ ràng nhất không phải "hỏi AI gợi ý" mà là **hành vi user lưu lại một lịch trình đủ chi tiết** — đó mới là bằng chứng họ tin dùng sản phẩm để thay thế việc tự gom thông tin thủ công. Cadence của sản phẩm này là theo chuyến đi (project-based), nên mọi retention/NSM phải đo theo quý chứ không thể áp DAU/WAU như các app khác — nếu dùng nhịp sai, mọi quyết định phía sau (khi nào nhắc lại user, ngưỡng "healthy" là bao nhiêu) đều sẽ sai theo. North Star cũng không thể chỉ đếm số lịch trình được tạo — phải có ngưỡng chất lượng (không bị xóa trong 14 ngày) để tránh đo nhầm những lịch trình bị lưu tạm rồi bỏ.
