# Metrics Pack — Track 1, Day 23
**Họ tên:** Hồ Thanh Bình · **MHV:** 2A202601832
**Dự án:** AI Travel Planner

---

## 00 — Dự án, persona, core job

- **Dự án:** AI Travel Planner — trợ lý AI giúp lên kế hoạch chuyến đi (lịch trình, điểm đến, ngân sách).
- **Persona:** Solo traveler tự lên lịch trình — người tự đi du lịch một mình, tự nghiên cứu điểm đến, lịch trình, ngân sách.
- **Core job:** *"Tôi mất quá nhiều thời gian mở nhiều tab (vé, khách sạn, review, bản đồ) để tự gom và ghép thành một lịch trình đi được, mà vẫn không chắc nó có hợp lý hay bị sót chỗ hay."*

---

## 01 — Core Action Card

| Thành phần | Câu trả lời |
|---|---|
| Target user | Solo traveler tự lên lịch trình |
| Core job | Mất quá nhiều thời gian gom thông tin rời rạc để tự ghép thành lịch trình đi được |
| Core action | **Tạo và lưu một lịch trình chuyến đi** (đủ ngày đi + điểm đến/hoạt động) |
| Object | Lịch trình chuyến đi (itinerary: ngày, điểm đến, hoạt động) |
| Preconditions | User đã nhập điểm đến + khoảng ngày (hoặc để AI gợi ý), có bản nháp lịch trình do AI tạo |
| Completion rule | User bấm lưu một lịch trình có đủ ngày bắt đầu/kết thúc và mỗi ngày có ≥1 hoạt động |
| Core value | Có lịch trình khả thi, dùng được, không phải tự gom từ nhiều nguồn |
| Evidence of value | Lịch trình đã lưu tồn tại và user quay lại xem/sửa nó |
| Candidate event | `itinerary_saved` |

**Ứng viên đã cân nhắc và loại:** "Hoàn thiện lịch trình (finalize)" — gần core value hơn nhưng hiếm và khó quan sát nếu sản phẩm không có bước "finalize" tách biệt rõ ràng khỏi "lưu".

**Tự kiểm 5 tiêu chí:**
1. Gần core value — ✓ lịch trình lưu = value gần như đã đạt (dùng được để đi)
2. Có thể lặp lại — ✓ user tạo nhiều lịch trình cho nhiều chuyến đi khác nhau
3. Có thể quan sát — ✓ biết chính xác thời điểm qua event lưu
4. Có ý nghĩa — ✓ lịch trình lưu tăng nghĩa là user tin tưởng dùng sản phẩm để tự lên kế hoạch, không chỉ thử
5. Có thể tác động — ✓ team có thể cải thiện chất lượng gợi ý AI để tăng tỉ lệ lưu

**Kết quả:** 5/5 → **Qua Gate 1.** Không phải "mở app"/"hỏi AI" vì đòi hỏi một output cụ thể (lịch trình hoàn chỉnh) được giữ lại làm bằng chứng giá trị, không chỉ là thao tác giao diện.

---

## 02 — Action Nature Card + kết luận cadence

| Thành phần | Câu trả lời |
|---|---|
| Actor | User cá nhân (solo traveler), tự thực hiện toàn bộ, không qua team/tổ chức |
| Intent | Muốn có một kế hoạch cụ thể, khả thi cho chuyến đi sắp tới, không phải tự gom thông tin từ nhiều nguồn |
| Trigger | User chủ động — bắt đầu khi họ quyết định đi du lịch (kỳ nghỉ, dịp lễ, kế hoạch cá nhân), không phải do hệ thống/notification kích hoạt |
| Effort | Trung bình — nhập điểm đến, ngày, ngân sách/sở thích, duyệt gợi ý AI, chỉnh sửa vài hoạt động trước khi lưu |
| Value timing | Trễ một phần / tích lũy — "giá trị dự kiến" có ngay khi lưu, giá trị đầy đủ chỉ xác nhận sau khi đi chuyến đó |
| State | Lịch trình (ngày, điểm đến, hoạt động) được lưu trong tài khoản, có thể mở lại, chỉnh sửa, dùng làm tham chiếu cho chuyến sau |
| Dependency | Phụ thuộc vào việc user đã quyết định điểm đến & khoảng thời gian cụ thể; ít phụ thuộc người khác vì là solo traveler |
| Repeat condition | Khi user có một chuyến đi mới cần lên kế hoạch — tần suất phụ thuộc tần suất đi du lịch trong năm của họ, không cố định |

**Dạng hành vi:** Theo dự án (project-based).

**Kết luận cadence:**
> Đối với solo traveler tự lên lịch trình, core action "tạo và lưu lịch trình chuyến đi" thường xuất hiện mỗi khi họ có một chuyến đi mới cần lên kế hoạch (không đều đặn, vài lần/năm) vì nhu cầu gắn với sự kiện cụ thể (có kỳ nghỉ, quyết định đi đâu đó) chứ không phải thói quen lặp lại hàng ngày/tuần. Do đó, nhịp đo phù hợp là **theo chuyến đi/dự án (trip-based)**, ở cấp **user**, tổng hợp theo **quý hoặc năm**.

→ **Qua Gate 2** (kết luận theo đúng template, có "vì" đứng được, nhịp đo không mâu thuẫn với dạng hành vi project-based; không ép daily/weekly theo thói quen dashboard).

---

## 03 — Metric System

**Activation metric**
- Start event: `account_created`
- Activation event: `itinerary_saved` (lần đầu tiên)
- Time window: **7 ngày** kể từ start event (không ép trong 1 phiên vì lập lịch trình cần thời gian suy nghĩ, nhưng không kéo dài vì gắn với deadline chuyến đi thật)

**Engagement metric** (2 góc đo)
- Frequency: số lịch trình được lưu / user / năm
- Depth: mức độ hoàn chỉnh mỗi lịch trình (số ngày có hoạt động / tổng số ngày chuyến đi)

**North Star Metric**
> Số lịch trình chuyến đi đủ chi tiết (mỗi ngày ≥1 hoạt động) được lưu và **không bị xóa trong 14 ngày** sau khi lưu, tính theo quý.

- Unit of value: lịch trình chuyến đi
- Quality threshold: đủ chi tiết + không bị xóa trong 14 ngày (tín hiệu user tin dùng, không phải lưu thử rồi bỏ)
- Frequency: theo quý

**Leading indicators** (tối đa 3)
1. Tỷ lệ hoạt động gợi ý bị user chỉnh sửa/thay thế (`edit_rate`) — vì chỉnh sửa nhiều nghĩa là user đang tương tác nghiêm túc để hoàn thiện lịch trình, dự báo khả năng họ sẽ lưu và quay lại.
2. Số lần user quay lại một bản nháp trong vòng 48h sau khi tạo (`draft_revisit`) — dự báo khả năng họ sẽ hoàn thiện và lưu.
3. Thời gian từ lúc tạo nháp đầu tiên đến khi lưu hoàn chỉnh (`time_to_save`) — ngắn hơn có thể dự báo trải nghiệm tốt, dễ dẫn tới lặp lại ở chuyến đi sau.

**Counter-metric**
- Tỷ lệ lịch trình bị xóa/bỏ trong vòng 7 ngày sau khi lưu (`itinerary_abandon_rate`) — phát hiện trường hợp core action tăng (nhiều lịch trình được lưu) nhưng chất lượng gợi ý kém khiến user lưu tạm rồi bỏ.

---

## 04 — Retention Definition

| Thành phần | Giá trị |
|---|---|
| Unit | User (tài khoản cá nhân) |
| Cohort entry | Lần đầu `itinerary_saved` (activation event) |
| Return event | `itinerary_saved` (cho một chuyến đi khác) |
| Window | Quý (90 ngày) — khớp cadence trip-based, không dùng D7/W1 |
| Threshold | ≥1 lần trong window |
| Segment | User đã activated (có ≥1 lịch trình trước đó); loại tài khoản test/nội bộ |

**Ghi chú:** So retention với ba mốc — natural cycle (tần suất đi du lịch trung bình của segment), cohort đúng segment (solo traveler), benchmark category (sản phẩm travel-planning khác) — không so với con số cứng.

→ **Qua Gate 3** (activation có start/activation event + time window; retention đủ 6 thành phần và khớp cadence; NSM đúng công thức 3 thành phần; có counter-metric).

---

## 05 — Product Loop

```
Natural trigger (user có ý định đi chuyến mới)
  → Core action (tạo và lưu lịch trình)
  → Immediate value (có lịch trình khả thi, đỡ công gom thông tin)
  → Saved state (lịch trình lưu trong tài khoản, dùng làm tham chiếu)
  → Next natural trigger (chuyến đi kế tiếp)
  → Core action tiếp theo (tạo lịch trình mới, quen tay hơn)
  → Repeat value
```

**Loại loop chính:** Project loop.

**Reason to return (không phụ thuộc notification):** Lịch trình đã lưu trở thành một "tài sản" user muốn tái sử dụng/tham khảo cho những chuyến đi sau, và nhu cầu lập kế hoạch tự nhiên tái xuất hiện mỗi khi có chuyến đi mới — không cần notification để tạo ra nhịp quay lại giả.

**Metric hypothesis:**
> Nếu loop này hoạt động, **số lịch trình lưu/user/năm** (engagement frequency) sẽ **tăng** trong **2 quý tới**, vì trải nghiệm tốt ở chuyến đầu (lịch trình khả thi, không bị xóa) khiến user quay lại dùng app cho chuyến đi tiếp theo thay vì tự làm bằng tay.

→ **Qua Gate 4** (loop 2 chu kỳ, hypothesis trỏ về metric ở Phase 3 — engagement frequency).

---

## 06 — Tracking nhanh

| Tên event | Ý nghĩa | Thời điểm ghi nhận | Metric sử dụng |
|---|---|---|---|
| `account_created` | User tạo tài khoản, bắt đầu hành trình sử dụng sản phẩm | Khi tài khoản được tạo thành công | Activation (start event) |
| `itinerary_draft_created` | AI tạo bản gợi ý lịch trình đầu tiên cho một chuyến đi | Khi user submit input (điểm đến/ngày) và nhận gợi ý đầu tiên | Leading indicator (`time_to_save` — mốc bắt đầu) |
| `itinerary_activity_edited` | User chỉnh sửa/thay thế một hoạt động trong gợi ý | Khi user lưu thay đổi trên 1 hoạt động cụ thể | Leading indicator (`edit_rate`) |
| `itinerary_saved` | Lịch trình chuyển từ nháp sang trạng thái đã lưu, đủ ngày + mỗi ngày ≥1 hoạt động | Khi user bấm lưu và điều kiện đủ dữ liệu được thoả | Activation (event), Engagement (frequency/depth), Retention (return event), NSM (tử số) |
| `itinerary_reopened` | User mở lại một bản nháp/lịch trình trong vòng 48h kể từ lần chỉnh sửa gần nhất | Khi user mở lại itinerary chưa lưu hoặc vừa lưu | Leading indicator (`draft_revisit`) |
| `itinerary_deleted` | User chủ động xóa một lịch trình đã lưu | Khi user xác nhận xóa | Counter-metric (`itinerary_abandon_rate`), NSM (điều kiện loại trừ) |

**Acceptance criteria (≥2):**

1. Với mỗi cặp `user_id` + `itinerary_id`, hệ thống chỉ ghi `itinerary_saved` đúng một lần cho mỗi lần chuyển trạng thái từ "chưa đủ dữ liệu" sang "đủ ngày bắt đầu-kết thúc và mỗi ngày ≥1 hoạt động". Tải lại trang hoặc autosave định kỳ không tạo thêm `itinerary_saved` cho cùng lần chuyển trạng thái đó.
2. `itinerary_deleted` chỉ được ghi khi user chủ động bấm xóa một itinerary đã ở trạng thái "đã lưu" — không tính xóa bản nháp chưa từng save, không tính do lỗi hệ thống hoặc data cleanup nội bộ.

→ **Qua Gate 4/5** (4–8 events, mọi event map về ít nhất một metric; mọi metric ở Phase 3/4 đều có event để tính; ≥2 acceptance criteria).

---

## Tự soi lỗi (Phase 5)

| Câu hỏi | Kết quả |
|---|---|
| Core action không phải thao tác giao diện hay output hệ thống? | ✓ — là hành vi lưu lịch trình có completion rule rõ, không phải "hỏi AI" |
| Activation không phải "xem hết hướng dẫn" hay "đăng nhập"? | ✓ — activation = `itinerary_saved` lần đầu |
| Frequency không cao hơn nhu cầu thật? | ✓ — đo theo quý/năm, không ép daily |
| Loop có reason to return ngoài notification? | ✓ — lịch trình đã lưu là "tài sản" tham chiếu, không dựa notification |
| Retention không dùng chung một window cho mọi cadence? | ✓ — dùng quý (90 ngày) riêng cho cadence trip-based này |
| Mọi event đều map về một metric? | ✓ — xem bảng mục 06 |
| Metric nào cũng có event để tính nó? | ✓ — activation/engagement/retention/NSM/leading/counter đều có event tương ứng |

Không có thay đổi lớn nào cần ghi vào mục 07 — Revision.
