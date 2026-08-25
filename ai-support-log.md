# AI Support Log — Track 1, Day 23

**AI đã giúp tôi ở đâu?**
Brainstorm 2 ứng viên core action ("tạo & lưu lịch trình" vs "hoàn thiện/finalize lịch trình") kèm lý do ưu-nhược mỗi ứng viên; brainstorm Action Nature Card (actor, trigger, effort, value timing...); gợi ý tên event dạng `object_action` (`itinerary_saved`, `itinerary_deleted`, `itinerary_reopened`...); soạn acceptance criteria mẫu theo đúng hai bẫy phổ biến (event bắn khi chưa hoàn tất, reload ghi trùng).

**AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?**
Bản nháp NSM đầu tiên AI đưa ra chỉ dựa trên "số lịch trình được lưu" — thuần số lượng, không có quality threshold, đúng lỗi kinh điển brief cảnh báo ("NSM là số lượng thuần rất dễ bị game"). Đã tự phản biện lại và bổ sung điều kiện "không bị xóa trong 14 ngày" để NSM phản ánh chất lượng thật.

**Tôi đã tự sửa hoặc quyết định lại điều gì?**
Tự chọn core action A (tạo & lưu lịch trình) thay vì B (finalize) vì dễ quan sát hơn trong sản phẩm thực tế. Tự chọn dạng hành vi "theo dự án" cho cadence thay vì để mặc định daily/weekly. Tự viết và chọn metric hypothesis H1 (tăng engagement frequency) thay vì H2 — vì đây là bước loop tôi muốn kiểm chứng trước, retention là bước sau khi engagement đã ổn định.
