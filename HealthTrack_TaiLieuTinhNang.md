# HealthTrack — Tài liệu tính năng chi tiết

> **Team:** Thành (Flutter) · Tiến (Backend)  
> **Mục tiêu:** App theo dõi sức khỏe toàn diện, hướng đến tất cả đối tượng người dùng, publish lên Google Play Store & App Store.

---

## Mục lục

1. [Xác thực (Auth)](#1-xác-thực-auth)
2. [Hồ sơ sức khỏe (Profile)](#2-hồ-sơ-sức-khỏe-profile)
3. [Mục tiêu (Goal)](#3-mục-tiêu-goal)
4. [Dinh dưỡng (Nutrition)](#4-dinh-dưỡng-nutrition)
5. [Tập luyện (Workout)](#5-tập-luyện-workout)
6. [Chỉ số cơ thể (Body Metrics)](#6-chỉ-số-cơ-thể-body-metrics)
7. [Giấc ngủ & Nước uống](#7-giấc-ngủ--nước-uống)
8. [Dashboard & Báo cáo](#8-dashboard--báo-cáo)
9. [Thông báo thông minh (Notification)](#9-thông-báo-thông-minh-notification)
10. [Gợi ý AI](#10-gợi-ý-ai)
11. [Kết bạn (Social)](#11-kết-bạn-social)
12. [Chat / Moment (Locket-style)](#12-chat--moment-locket-style)
13. [Streak & Ranking](#13-streak--ranking)

---

## 1. Xác thực (Auth)

### Màn hình & tính năng
- Đăng ký tài khoản bằng email + mật khẩu
- Đăng nhập email / mật khẩu
- Đăng nhập bằng Google (OAuth2)
- Đăng nhập bằng Apple (bắt buộc nếu muốn lên App Store)
- Quên mật khẩu (gửi link reset qua email)
- Tự động đăng nhập lại khi mở app (refresh token)
- Đăng xuất

### Thành — Flutter

**Kiến thức cần có:**
- Flutter Navigation (go_router) để quản lý luồng Auth → App
- Quản lý form validation (GlobalKey, validator)
- Lưu token bảo mật (không dùng SharedPreferences để lưu token)
- Hiểu OAuth2 flow: app mở Google popup → nhận ID Token → gửi lên backend

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `google_sign_in` | Đăng nhập Google (độc lập, không cần Firebase) |
| `sign_in_with_apple` | Đăng nhập Apple (bắt buộc cho iOS) |
| `flutter_secure_storage` | Lưu Access Token + Refresh Token an toàn |
| `dio` | HTTP client, tự động attach token vào header |
| `go_router` | Điều hướng màn hình, redirect nếu chưa đăng nhập |

**Lưu ý quan trọng:** Dùng `Dio Interceptor` để tự động gắn `Authorization: Bearer <token>` vào mỗi request, và tự động gọi refresh token khi nhận lỗi 401.

---

### Tiến — Backend

**Kiến thức cần có:**
- JWT (JSON Web Token): cách tạo, ký, verify
- Phân biệt Access Token (ngắn hạn, 15 phút) và Refresh Token (dài hạn, 30 ngày)
- Xác minh Google ID Token bằng Google API
- Hash mật khẩu (không bao giờ lưu mật khẩu thô)
- Gửi email (SMTP hoặc dịch vụ 3rd party)

**Thư viện (Node.js / Express):**

| Thư viện | Mục đích |
|---|---|
| `jsonwebtoken` | Tạo và verify JWT |
| `bcryptjs` | Hash mật khẩu bằng bcrypt |
| `google-auth-library` | Verify Google ID Token |
| `nodemailer` | Gửi email reset mật khẩu |
| `prisma` | ORM + migration database (thay thế SQLAlchemy + Alembic) |

**API endpoints:**
```
POST /auth/register       → Tạo tài khoản mới
POST /auth/login          → Đăng nhập, trả về access + refresh token
POST /auth/refresh        → Đổi refresh token lấy access token mới
POST /auth/google         → Nhận Google ID Token, tạo/login user
POST /auth/forgot-password → Gửi email reset
POST /auth/reset-password  → Đổi mật khẩu mới
DELETE /auth/logout       → Vô hiệu hoá refresh token
```

---

## 2. Hồ sơ sức khỏe (Profile)

### Màn hình & tính năng
- Onboarding nhập thông tin lần đầu: tuổi, giới tính, chiều cao, cân nặng hiện tại, mức độ vận động
- Màn hình xem/chỉnh sửa profile
- Upload avatar
- Hiển thị các chỉ số tính toán: BMI, BMR, TDEE

### Thành — Flutter

**Kiến thức cần có:**
- Multi-step form (Onboarding gồm nhiều bước)
- Image picker + upload file lên server
- Hiển thị dữ liệu người dùng từ API và cache local

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `image_picker` | Chọn ảnh từ thư viện hoặc camera |
| `cached_network_image` | Hiển thị avatar từ URL, cache offline |
| `riverpod` | Quản lý state profile toàn app |

---

### Tiến — Backend

**Kiến thức cần có:**
- Công thức tính BMI, BMR (Harris-Benedict), TDEE
- Upload file ảnh (multipart/form-data)
- Lưu trữ ảnh (khuyên dùng Cloudinary hoặc AWS S3, không lưu trên server)

**Công thức backend phải implement:**
```
BMI = cân nặng (kg) / chiều cao² (m)
BMR (nam) = 88.36 + (13.4 × kg) + (4.8 × cm) - (5.7 × tuổi)
BMR (nữ) = 447.6 + (9.2 × kg) + (3.1 × cm) - (4.3 × tuổi)
TDEE = BMR × hệ số vận động (1.2 đến 1.9)
```

**API endpoints:**
```
GET  /profile            → Lấy thông tin profile
PUT  /profile            → Cập nhật thông tin
POST /profile/avatar     → Upload ảnh đại diện
GET  /profile/metrics    → Trả về BMI, BMR, TDEE đã tính sẵn
```

---

## 3. Mục tiêu (Goal)

### Màn hình & tính năng
- Chọn loại mục tiêu: Giảm cân / Tăng cơ / Duy trì / Sức khỏe tổng quát
- Đặt cân nặng mục tiêu + deadline
- Hệ thống tự tính lượng calo nên ăn mỗi ngày dựa trên mục tiêu
- Màn hình xem tiến trình: % hoàn thành, còn bao nhiêu ngày, đang đúng lộ trình không

### Thành — Flutter

**Kiến thức cần có:**
- Hiển thị progress bar, percent indicator
- Tính toán ngày còn lại (DateTime arithmetic)

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `percent_indicator` | Vòng tròn / thanh tiến trình mục tiêu |
| `fl_chart` | Biểu đồ đường thể hiện lộ trình |

---

### Tiến — Backend

**Kiến thức cần có:**
- Business logic tính calo mục tiêu mỗi ngày:
  - Giảm 0.5kg/tuần → cần thiếu hụt 500 calo/ngày so với TDEE
  - Tăng 0.5kg/tuần → cần thặng dư 500 calo/ngày
- Validate: deadline có hợp lý không (không quá nhanh, không quá chậm)

**API endpoints:**
```
POST /goals             → Tạo mục tiêu mới
GET  /goals/current     → Lấy mục tiêu hiện tại + calo mục tiêu mỗi ngày
PUT  /goals/:id         → Cập nhật mục tiêu
GET  /goals/:id/progress → Tiến trình: % hoàn thành, dự kiến đạt được không
```

---

## 4. Dinh dưỡng (Nutrition)

### Màn hình & tính năng
- Log bữa ăn theo 4 khung: Sáng / Trưa / Tối / Snack
- Tìm kiếm món ăn theo tên
- Quét mã vạch sản phẩm đóng gói để tự điền thông tin
- Nhập thủ công calo + macro (protein, carb, fat, fiber)
- Tổng calo trong ngày và so sánh với mục tiêu
- Vòng tròn macro hàng ngày
- Lịch sử bữa ăn các ngày trước

### Thành — Flutter

**Kiến thức cần có:**
- Barcode scanner tích hợp camera
- Debounce khi search (tránh gọi API liên tục khi người dùng đang gõ)
- Hiển thị pie chart / donut chart cho macro

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `mobile_scanner` | Quét mã vạch / QR code |
| `fl_chart` | Vòng tròn macro, biểu đồ calo tuần |
| `flutter_typeahead` | Ô tìm kiếm có gợi ý tự động |
| `intl` | Format ngày tháng, số thập phân |

---

### Tiến — Backend

**Kiến thức cần có:**
- Tích hợp Open Food Facts API (miễn phí, có database thực phẩm lớn)
- Hoặc tự xây dựng database thực phẩm Việt Nam
- Full-text search cho tìm kiếm món ăn
- Aggregate tổng calo/macro theo ngày

**Thư viện & dịch vụ:**

| Tool | Mục đích |
|---|---|
| Open Food Facts API | Database thực phẩm đóng gói có mã vạch |
| PostgreSQL Full-text Search | Tìm kiếm tên món ăn |
| `axios` | Gọi Open Food Facts API |

**API endpoints:**
```
GET  /foods/search?q=cơm&limit=10    → Tìm kiếm món ăn
GET  /foods/barcode/:code            → Tra cứu theo mã vạch
POST /meal-logs                      → Log một bữa ăn
GET  /meal-logs/today                → Tổng hợp bữa ăn hôm nay + calo còn lại
GET  /meal-logs?date=2026-04-01     → Lịch sử bữa ăn ngày cụ thể
DELETE /meal-logs/:id               → Xóa một mục đã log
```

---

## 5. Tập luyện (Workout)

### Màn hình & tính năng
- Thư viện bài tập: tên, nhóm cơ, mô tả, ảnh/GIF hướng dẫn
- Lọc bài tập theo nhóm cơ (ngực, lưng, chân, vai, tay...)
- Tạo buổi tập tùy chỉnh: chọn bài → thêm set → nhập số rep + kg
- Timer nghỉ giữa các set (đếm ngược, có âm thanh)
- Bắt đầu buổi tập: log từng set theo thời gian thực
- Kết thúc buổi tập: tổng thời gian, tổng volume (kg × rep × set)
- Lịch sử buổi tập, so sánh volume với lần trước
- Workout plan (lịch tập theo tuần, ví dụ: Thứ 2 ngực, Thứ 4 lưng...)

### Thành — Flutter

**Kiến thức cần có:**
- Timer và Stopwatch trong Dart
- Local notification để báo hết giờ nghỉ
- State management phức tạp (buổi tập đang diễn ra, nhiều set, nhiều bài)
- Lưu workout session cục bộ khi đang tập (tránh mất data nếu app crash)

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `flutter_local_notifications` | Báo hết giờ nghỉ giữa set |
| `audioplayers` | Phát tiếng beep khi hết timer |
| `hive` hoặc `isar` | Lưu session đang tập locally |
| `cached_network_image` | Hiển thị ảnh/GIF bài tập từ server |
| `riverpod` | Quản lý state phức tạp của workout session |

---

### Tiến — Backend

**Kiến thức cần có:**
- Thiết kế database cho bài tập (Exercise) và buổi tập (WorkoutSession, WorkoutSet)
- Tính toán 1RM (one-rep max) tự động từ dữ liệu người dùng nhập
- Công thức Epley: 1RM = weight × (1 + reps/30)

**API endpoints:**
```
GET  /exercises                      → Danh sách bài tập
GET  /exercises?muscle_group=chest   → Lọc theo nhóm cơ
POST /workout-sessions               → Tạo buổi tập mới
PUT  /workout-sessions/:id           → Cập nhật (thêm set trong lúc tập)
POST /workout-sessions/:id/finish    → Kết thúc buổi tập, tính tổng volume
GET  /workout-sessions/history       → Lịch sử các buổi tập
GET  /workout-sessions/:id           → Chi tiết một buổi tập
```

---

## 6. Chỉ số cơ thể (Body Metrics)

### Màn hình & tính năng
- Nhập cân nặng hàng ngày
- Nhập các số đo tùy chọn: vòng eo, vòng ngực, vòng hông, % mỡ cơ thể
- Biểu đồ đường theo dõi xu hướng cân nặng theo tuần / tháng / 3 tháng
- Hiển thị % thay đổi so với tuần trước, tháng trước
- Nhắc nhở cân mỗi sáng

### Thành — Flutter

**Kiến thức cần có:**
- Biểu đồ đường (line chart) với nhiều điểm dữ liệu
- Date range picker để chọn khoảng thời gian xem
- Animation khi biểu đồ load

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `fl_chart` | Line chart theo dõi cân nặng |
| `table_calendar` | Lịch chấm ngày đã cân |

---

### Tiến — Backend

**Kiến thức cần có:**
- Query dữ liệu theo time range (last 7 days, last 30 days...)
- Tính moving average (trung bình động) để làm mượt đường biểu đồ
- Tính % thay đổi so với kỳ trước

**API endpoints:**
```
POST /body-metrics              → Log chỉ số cơ thể mới
GET  /body-metrics?range=30d    → Lấy dữ liệu theo range
GET  /body-metrics/summary      → Tóm tắt: thay đổi tuần, tháng, xu hướng
```

---

## 7. Giấc ngủ & Nước uống

### Màn hình & tính năng

**Nước uống:**
- Widget nhấn nhanh để thêm (200ml / 300ml / 500ml / tùy chỉnh)
- Vòng tròn tiến trình ngày (mục tiêu 2000ml, có thể tùy chỉnh)
- Lịch sử theo giờ trong ngày

**Giấc ngủ:**
- Nhập giờ đi ngủ và giờ thức dậy
- Tính tổng giờ ngủ tự động
- Đánh giá chất lượng ngủ (1-5 sao)
- Biểu đồ giờ ngủ theo tuần

### Thành — Flutter

**Kiến thức cần có:**
- Time picker (chọn giờ ngủ / thức)
- Tính khoảng cách giữa 2 mốc thời gian (Duration)
- Local notification nhắc uống nước mỗi 1-2 tiếng

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `flutter_local_notifications` | Nhắc uống nước định kỳ |
| `fl_chart` | Biểu đồ bar giờ ngủ theo tuần |

---

### Tiến — Backend

Đây là module đơn giản nhất, chủ yếu là CRUD.

**API endpoints:**
```
POST /water-logs         → Log lượng nước
GET  /water-logs/today   → Tổng nước uống hôm nay
POST /sleep-logs         → Log giấc ngủ
GET  /sleep-logs/week    → Dữ liệu giấc ngủ 7 ngày gần nhất
```

---

## 8. Dashboard & Báo cáo

### Màn hình & tính năng

**Dashboard (màn hình Home):**
- Tổng quan ngày: calo còn lại, calo đã ăn, calo đã đốt
- Vòng tròn hoạt động 3 chỉ số: Ăn uống / Tập luyện / Nước uống
- Streak hiện tại
- Thời tiết + gợi ý (nếu trời nóng → nhắc uống nhiều nước hơn)

**Báo cáo tuần/tháng:**
- Tổng hợp calo trung bình mỗi ngày
- Số buổi tập trong tuần
- Thay đổi cân nặng
- Macro trung bình

### Thành — Flutter

**Kiến thức cần có:**
- Thiết kế dashboard layout phức tạp (nhiều widget, nhiều card)
- Pull to refresh
- Shimmer loading khi chờ data

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `fl_chart` | Biểu đồ cột, đường cho báo cáo |
| `shimmer` | Loading skeleton effect |
| `weather` hoặc `open_meteo` | Lấy thời tiết theo vị trí |

---

### Tiến — Backend

**Kiến thức cần có:**
- Aggregate query phức tạp (SUM, AVG, COUNT theo ngày/tuần)
- Caching kết quả báo cáo (tránh query nặng mỗi lần load)

**API endpoints:**
```
GET /dashboard/summary         → Tổng quan ngày hôm nay
GET /reports/weekly            → Báo cáo tuần
GET /reports/monthly           → Báo cáo tháng
```

---

## 9. Thông báo thông minh (Notification)

### Màn hình & tính năng
- Nhắc nhở log bữa ăn (tùy chỉnh giờ sáng/trưa/tối)
- Nhắc uống nước mỗi N tiếng
- Nhắc cân mỗi sáng
- Nhắc tập luyện theo lịch
- Thông báo từ bạn bè (có người vượt streak, gửi moment)
- Thông báo đạt mốc (cân nặng mục tiêu đạt 50%, streak 7 ngày...)

### Thành — Flutter

**Kiến thức cần có:**
- Phân biệt Local Notification (do app tự đặt lịch) và Push Notification (do server gửi)
- Xin quyền notification trên iOS/Android đúng cách
- Background isolate để xử lý notification khi app bị đóng

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `flutter_local_notifications` | Notification cục bộ (nhắc uống nước, cân...) |
| `firebase_messaging` | Push notification từ server (thông báo bạn bè, mốc) |

---

### Tiến — Backend

**Kiến thức cần có:**
- Tích hợp Firebase Cloud Messaging (FCM) để gửi push notification
- Scheduled jobs / Cron jobs (gửi nhắc nhở đúng giờ)
- Lưu FCM device token của từng user

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `firebase-admin` | Gửi push notification qua FCM |
| `node-cron` | Cron jobs gửi nhắc nhở định kỳ |

---

## 10. Gợi ý AI

### Màn hình & tính năng
- Màn hình chat đơn giản với "AI Coach"
- Gợi ý bữa ăn dựa trên calo còn lại trong ngày
- Gợi ý bài tập phù hợp với mục tiêu
- Nhận xét cuối ngày (hôm nay ăn thiếu protein, nghỉ nhiều hơn mức bình thường...)
- Lời khuyên khi streak sắp bị gãy

### Thành — Flutter

**Kiến thức cần có:**
- Xây dựng chat UI (bubble, scroll to bottom, loading indicator khi AI đang trả lời)
- Stream response (hiển thị từng chữ khi AI đang generate, giống ChatGPT)

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `dash_chat_2` | UI chat có sẵn, dễ tùy chỉnh |
| `dio` | Gọi API AI, nhận stream response |

---

### Tiến — Backend

**Kiến thức cần có:**
- Gọi OpenAI API hoặc Google Gemini API
- Xây dựng prompt tốt với context người dùng
- Streaming response về client

**Cách xây dựng prompt có context:**
```
System: Bạn là AI coach sức khỏe. Người dùng có các thông tin sau:
- Mục tiêu: Giảm 5kg trong 3 tháng
- Calo mục tiêu ngày: 1800 kcal
- Đã ăn hôm nay: 1200 kcal (protein: 80g, carb: 150g, fat: 40g)
- Calo còn lại: 600 kcal
- Streak hiện tại: 12 ngày
Hãy đưa ra gợi ý ngắn gọn, thực tế cho người dùng.

User: [câu hỏi của người dùng]
```

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `openai` (Node.js SDK) | Gọi GPT-4o-mini (rẻ nhất, đủ dùng) |
| `@google/generative-ai` | Thay thế nếu dùng Gemini |

---

## 11. Kết bạn (Social)

### Màn hình & tính năng
- Tìm bạn qua username
- Tạo và chia sẻ QR code cá nhân
- Gửi / nhận / chấp nhận lời mời kết bạn
- Danh sách bạn bè
- Xem profile công khai của bạn bè (streak, mục tiêu, số buổi tập tuần này)
- Chặn người dùng

### Thành — Flutter

**Kiến thức cần có:**
- Tạo và scan QR code
- Pull to refresh danh sách
- Badge thông báo lời mời kết bạn mới

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `qr_flutter` | Tạo QR code từ username |
| `mobile_scanner` | Scan QR code của bạn bè |

---

### Tiến — Backend

**Kiến thức cần có:**
- Thiết kế bảng friendship với 3 trạng thái: pending / accepted / blocked
- Bảo mật: chỉ bạn bè mới xem được profile chi tiết của nhau

**API endpoints:**
```
POST /friends/request/:userId     → Gửi lời mời kết bạn
POST /friends/accept/:userId      → Chấp nhận lời mời
DELETE /friends/:userId           → Hủy kết bạn
POST /friends/block/:userId       → Chặn người dùng
GET  /friends                     → Danh sách bạn bè
GET  /friends/requests            → Danh sách lời mời đang chờ
GET  /friends/:userId/profile     → Xem profile công khai của bạn
```

---

## 12. Chat / Moment (Locket-style)

### Màn hình & tính năng
- Gửi ảnh kèm caption ngắn cho một hoặc nhiều bạn
- Feed ảnh của bạn bè theo thời gian thực
- Reaction emoji (❤️ 🔥 💪 😮)
- Ảnh tự hết hạn sau 24 giờ (tùy chọn)
- Xem ai đã xem moment của mình

### Thành — Flutter

**Kiến thức cần có:**
- Realtime data với Firestore (StreamBuilder)
- Upload ảnh lên Cloud Storage
- Compress ảnh trước khi upload (tránh tốn băng thông)

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `cloud_firestore` | Realtime feed moment |
| `firebase_storage` | Upload ảnh moment |
| `image_picker` | Chọn ảnh từ thư viện/camera |
| `flutter_image_compress` | Nén ảnh trước khi upload |

> **Gợi ý kiến trúc:** Phần Moment nên dùng Firestore (realtime, không cần backend riêng). Tiến chỉ cần viết Cloud Functions để xử lý business logic như: tự xóa ảnh sau 24h, tính số lượt xem.

---

### Tiến — Backend (Cloud Functions)

**Kiến thức cần có:**
- Viết Firebase Cloud Functions bằng Node.js
- Scheduled function (chạy mỗi giờ để xóa moment hết hạn)
- Trigger function khi có moment mới (để gửi push notification cho bạn bè)

**Cloud Functions cần viết:**
```javascript
// Xóa moment hết hạn mỗi giờ
exports.cleanupExpiredMoments = functions.pubsub.schedule('every 1 hours')...

// Gửi notification khi bạn gửi moment
exports.onNewMoment = functions.firestore.document('moments/{momentId}').onCreate...

// Gửi notification khi có reaction
exports.onNewReaction = functions.firestore.document('moments/{momentId}/reactions/{reactionId}').onCreate...
```

---

## 13. Streak & Ranking

### Màn hình & tính năng
- Streak = số ngày liên tiếp hoàn thành đủ điều kiện (log đủ bữa ăn + đạt ≥80% calo mục tiêu hoặc tập luyện)
- Hiển thị ngọn lửa 🔥 với số ngày streak
- Bảng ranking bạn bè (sắp xếp theo streak giảm dần)
- Huy hiệu mốc streak: 7 ngày, 30 ngày, 100 ngày
- "Streak freeze": mỗi tháng được bỏ qua 1 ngày mà không mất streak
- Thông báo khi bị vượt qua trên bảng xếp hạng
- Thông báo khi streak sắp gãy (nhắc lúc 8pm nếu chưa log đủ)

### Thành — Flutter

**Kiến thức cần có:**
- Hiển thị leaderboard list với avatar, tên, streak
- Animation ngọn lửa khi streak tăng
- Highlight vị trí của bản thân trong bảng xếp hạng

**Thư viện:**

| Thư viện | Mục đích |
|---|---|
| `lottie` | Animation ngọn lửa streak |
| `firebase_messaging` | Nhận thông báo khi bị vượt |

---

### Tiến — Backend

**Kiến thức cần có:**
- Cron job chạy mỗi đêm lúc 00:00 để tính streak
- Logic phức tạp: check xem hôm qua user có đủ điều kiện không → tăng hoặc reset streak
- Query và sắp xếp danh sách bạn bè theo streak (leaderboard)

**Logic tính streak (chạy mỗi đêm):**
```
Với mỗi user:
  Nếu hôm qua đủ điều kiện:
    streak += 1
    Nếu streak đạt mốc (7, 30, 100):
      Gửi notification chúc mừng
  Nếu hôm qua không đủ điều kiện:
    Nếu còn streak_freeze:
      streak_freeze -= 1 (giữ nguyên streak)
    Không:
      streak = 0
      Gửi notification báo streak đã gãy
```

**API endpoints:**
```
GET /streak/me                  → Streak hiện tại của bản thân
GET /streak/friends/ranking     → Bảng xếp hạng bạn bè theo streak
POST /streak/freeze             → Dùng streak freeze
GET /streak/badges              → Danh sách huy hiệu đã đạt được
```

---

## Tổng hợp thư viện Flutter (Thành)

| Thư viện | Phiên bản khuyến nghị | Dùng cho |
|---|---|---|
| `riverpod` (flutter_riverpod) | latest | State management toàn app |
| `go_router` | latest | Navigation |
| `dio` | latest | HTTP client |
| `flutter_secure_storage` | latest | Lưu token |
| `google_sign_in` | latest | Đăng nhập Google |
| `sign_in_with_apple` | latest | Đăng nhập Apple |
| `image_picker` | latest | Chọn ảnh |
| `flutter_image_compress` | latest | Nén ảnh |
| `cached_network_image` | latest | Cache ảnh từ URL |
| `fl_chart` | latest | Biểu đồ |
| `percent_indicator` | latest | Vòng tròn tiến trình |
| `mobile_scanner` | latest | Scan mã vạch / QR |
| `qr_flutter` | latest | Tạo QR code |
| `flutter_local_notifications` | latest | Thông báo cục bộ |
| `firebase_messaging` | latest | Push notification |
| `cloud_firestore` | latest | Realtime (Moment) |
| `firebase_storage` | latest | Upload ảnh Moment |
| `hive` hoặc `isar` | latest | Local database |
| `lottie` | latest | Animation |
| `shimmer` | latest | Loading skeleton |
| `dash_chat_2` | latest | UI chat AI |
| `audioplayers` | latest | Âm thanh timer |
| `table_calendar` | latest | Lịch |
| `intl` | latest | Format ngày, số |

---

## Tổng hợp tech stack Backend (Tiến)

| Thành phần | Lựa chọn khuyến nghị |
|---|---|
| Runtime | Node.js (v20 LTS) |
| Framework | Express.js |
| Database | PostgreSQL |
| ORM | Prisma (schema-first, tự generate migration) |
| Auth | JWT (`jsonwebtoken`) + bcrypt (`bcryptjs`) |
| Cron jobs | `node-cron` (thay Celery + Redis) |
| Push notification | `firebase-admin` (FCM) |
| AI | `openai` Node.js SDK (GPT-4o-mini) |
| File storage | Cloudinary (ảnh avatar) |
| Realtime (Moment) | Firebase Firestore + Cloud Functions (Node.js) |
| HTTP client | `axios` (gọi API bên thứ 3) |
| Validation | `zod` (validate request body) |
| Email | `nodemailer` (reset mật khẩu) |
| Deployment | Railway.app hoặc Render.com (miễn phí để test) |

---

## Thứ tự làm theo phase

### Phase 1 — Core (3-4 tháng)
Module 1 Auth → 2 Profile → 3 Goal → 4 Nutrition → 5 Workout → 6 Body Metrics → 8 Dashboard

### Phase 2 — Lifestyle (1-2 tháng)
Module 7 Sleep & Water → 9 Notification → 10 AI

### Phase 3 — Social (2-3 tháng)
Module 11 Kết bạn → 13 Streak & Ranking → 12 Moment

> **Lý do thứ tự này:** Ra store với Phase 1 + 2 trước, nhận feedback người dùng thật, sau đó mới đầu tư vào Social vì đây là phần phức tạp nhất và cần có user base trước thì mới có ý nghĩa.
