# HealthTrack — Luồng hoạt động & Liên kết tính năng

---

## Phần 1: Luồng lần đầu sử dụng (First-time Flow)

### Bước 1 — Màn hình chào & Đăng ký / Đăng nhập

Người dùng mở app lần đầu → thấy màn hình splash → chuyển đến màn hình Auth.

```
[Splash Screen]
      ↓
[Màn hình Auth]
  ├─ Đăng ký bằng email
  ├─ Đăng nhập Google
  └─ Đăng nhập Apple (iOS)
      ↓
[Xác thực thành công]
  → Nhận Access Token + Refresh Token
  → Lưu vào Secure Storage
  → Kiểm tra: đã có profile chưa?
      ├─ Chưa có → đi Onboarding
      └─ Có rồi → vào App chính (Dashboard)
```

---

### Bước 2 — Onboarding (chỉ làm 1 lần duy nhất)

Đây là bước quan trọng nhất — dữ liệu này là nền tảng để **toàn bộ app tính toán** cho người dùng.

```
Bước 1: Thông tin cơ bản
  → Tên, ngày sinh, giới tính

Bước 2: Chỉ số cơ thể hiện tại
  → Chiều cao (cm), Cân nặng hiện tại (kg)
  → Backend tính ngay: BMI, BMR

Bước 3: Mức độ vận động
  → Ít vận động / Nhẹ (1-3 ngày/tuần) /
     Vừa (3-5 ngày) / Nhiều (6-7 ngày) / Rất nhiều
  → Backend tính ngay: TDEE = BMR × hệ số

Bước 4: Mục tiêu
  → Giảm cân / Tăng cơ giảm mỡ / Tăng cân / Duy trì / Sức khỏe tổng quát

Bước 5: Cụ thể hóa mục tiêu (nếu có liên quan cân nặng)
  → Cân nặng mục tiêu (kg)
  → Deadline mong muốn
  → Backend validate: có hợp lý không?
     (Ví dụ: giảm 20kg trong 1 tháng → cảnh báo không an toàn)

Bước 6: Tốc độ thay đổi
  → Chậm (0.25kg/tuần) / Bình thường (0.5kg/tuần) / Nhanh (1kg/tuần)
  → Backend tính calo mục tiêu mỗi ngày dựa trên tốc độ này

  [Kết quả onboarding]
  → Calo mục tiêu mỗi ngày: ví dụ 2.200 kcal
  → Macro mục tiêu: Protein 180g / Carb 220g / Fat 65g
  → Hiển thị tóm tắt cho user xem trước khi xác nhận
```

**Sau Onboarding:** App mở Dashboard lần đầu, hướng dẫn nhanh các tính năng chính (tooltip overlay).

---

## Phần 2: Vòng lặp sử dụng hàng ngày (Daily Loop)

Đây là chuỗi hành động lý tưởng mà app thiết kế để người dùng thực hiện mỗi ngày.

```
🌅 Buổi sáng (6:00 - 9:00)
  → Notification: "Chào buổi sáng! Hãy cân và log cân nặng hôm nay"
  → Người dùng mở app → vào Body Metrics → nhập cân nặng
  → App cập nhật biểu đồ xu hướng cân nặng

  → Người dùng log bữa sáng trong Nutrition
  → App hiển thị: còn lại bao nhiêu calo cho cả ngày

🏋️ Buổi trưa / chiều (11:00 - 17:00)
  → Notification: "Đừng quên log bữa trưa!"
  → Người dùng log bữa trưa
  → Nếu hôm nay có lịch tập → vào Workout → bắt đầu buổi tập
  → Trong lúc tập: log từng set, dùng timer nghỉ
  → Kết thúc tập: app cộng calo đã đốt vào dashboard

🌙 Buổi tối (19:00 - 22:00)
  → Notification 20:00: "Streak sắp gãy! Bạn chưa đủ điều kiện hôm nay" (nếu thiếu)
  → Người dùng log bữa tối, snack
  → Log giờ đi ngủ
  → Xem Dashboard tổng kết ngày

  → Nếu đủ điều kiện streak → streak tăng 1
  → App gửi notification cho bạn bè nếu bị vượt streak
```

---

## Phần 3: Ví dụ cụ thể — Mục tiêu Tăng cơ giảm mỡ (Recomposition)

Đây là mục tiêu phức tạp nhất vì cần **tăng cơ đồng thời giảm mỡ** — hai quá trình ngược chiều. App xử lý như sau:

### 3.1 — Hệ thống tính calo & macro

Người dùng: Nam, 24 tuổi, 75kg, 175cm, tập gym 4 ngày/tuần.

```
BMR  = 88.36 + (13.4 × 75) + (4.8 × 175) - (5.7 × 24)
     = 88.36 + 1005 + 840 - 136.8 = 1.796 kcal

TDEE = BMR × 1.55 (vận động vừa)
     = 1.796 × 1.55 ≈ 2.784 kcal

Mục tiêu Recomposition:
  → Ăn ngang TDEE hoặc thiếu hụt nhẹ (200-300 kcal)
  → Calo mục tiêu: ~2.500 kcal/ngày

Phân bổ Macro tự động (ưu tiên protein cao):
  → Protein: 2g × 75kg = 150g/ngày (600 kcal) — quan trọng nhất để giữ cơ
  → Fat: 25% tổng calo = 625 kcal → 69g/ngày
  → Carb: phần còn lại = 2500 - 600 - 625 = 1275 kcal → 319g/ngày
```

App hiển thị 3 vòng tròn macro mỗi ngày, tự động trừ khi người dùng log bữa ăn.

---

### 3.2 — Dinh dưỡng liên kết với mục tiêu như thế nào

Mỗi khi người dùng log bữa ăn, app không chỉ hiển thị calo mà còn:

**Cảnh báo thông minh theo mục tiêu:**
- Nếu đã ăn đủ protein → badge xanh ✅ "Đủ protein hôm nay"
- Nếu gần hết ngày mà protein thiếu → gợi ý: "Còn thiếu 40g protein, hãy ăn thêm ức gà hoặc trứng"
- Nếu calo vượt quá mục tiêu → cảnh báo đỏ + gợi ý cắt snack tối

**Ngày tập vs ngày nghỉ:**
- Ngày tập → app tự động cho phép ăn thêm 200-300 kcal (carb cycling)
- Ngày nghỉ → calo mục tiêu thấp hơn, giảm carb, giữ protein

---

### 3.3 — Tập luyện liên kết với Body Metrics

Sau mỗi buổi tập, app ghi lại:
- Tổng volume (kg × reps × sets) cho từng nhóm cơ
- Calo ước tính đã đốt → cộng vào "calo có thể ăn thêm" trong ngày

**Liên kết với Body Metrics:**
```
Tuần 1:  Cân nặng 75.0kg, vòng eo 82cm, % mỡ 18%
Tuần 4:  Cân nặng 74.8kg, vòng eo 80cm, % mỡ 17%
Tuần 8:  Cân nặng 75.2kg, vòng eo 78cm, % mỡ 16%
```

Cân nặng gần như không đổi (75kg) nhưng:
- Vòng eo giảm → mỡ bụng giảm
- % mỡ cơ thể giảm → cơ tăng tương đối

App nhận ra pattern này và hiển thị: **"Bạn đang Recomposition thành công — cân không thay đổi nhưng body composition đang cải thiện rõ rệt"**

Đây là insight quan trọng vì nhiều người thấy cân không giảm sẽ nản — app giải thích được tại sao.

---

### 3.4 — Giấc ngủ liên kết với phục hồi cơ bắp

Cơ bắp không tăng lúc tập mà tăng lúc **ngủ**. App theo dõi điều này:

```
Người dùng ngủ < 6 tiếng → App cảnh báo:
"Ngủ ít làm tăng cortisol, phá vỡ cơ bắp và tăng tích mỡ.
Hôm nay không nên tập nặng."

Người dùng ngủ < 6 tiếng 3 ngày liên tiếp →
Gợi ý AI: "Giấc ngủ của bạn đang kém trong 3 ngày qua.
Cân nhắc giảm khối lượng tập và ưu tiên nghỉ ngơi."
```

**Chỉ số Sleep Score tự động:**
- 7-9 tiếng + chất lượng tốt = 100 điểm → "Tối ưu để phục hồi"
- 6-7 tiếng = 70 điểm → "Đủ nhưng chưa tốt nhất"
- < 6 tiếng = dưới 50 điểm → cảnh báo đỏ

Sleep Score ảnh hưởng đến **gợi ý cường độ tập** ngày hôm sau.

---

### 3.5 — Nước uống liên kết với hiệu quả tập luyện

```
Ngày tập → mục tiêu nước tự động tăng:
  Bình thường: 2.000ml/ngày
  Ngày tập:    2.500ml/ngày (app tự điều chỉnh)

Nhắc nhở thông minh:
  → Nếu 10:00 sáng mà chưa uống gì → notification
  → Sau buổi tập → notification: "Uống ít nhất 500ml trong 30 phút tới"
  → Trời nóng (lấy từ weather API) → tăng mục tiêu thêm 300ml

Nếu uống không đủ nước liên tục:
  → Gợi ý AI: "Bạn đang uống thiếu nước 3 ngày liên tiếp.
     Điều này làm giảm hiệu suất tập và làm chậm quá trình đốt mỡ."
```

---

## Phần 4: Tất cả chỉ số hội tụ về Dashboard

Dashboard không chỉ là màn hình tổng kết — nó là **"bức tranh sức khỏe hôm nay"** được tổng hợp từ tất cả module.

```
[Dashboard - Hôm nay]
┌─────────────────────────────────┐
│  🔥 Streak: 14 ngày             │
│                                 │
│  Calo:  1.850 / 2.500 kcal      │  ← Nutrition
│  Còn lại: 650 kcal              │
│                                 │
│  Macro hôm nay:                 │
│  Protein ▓▓▓▓▓░ 120/150g       │  ← Nutrition
│  Carb    ▓▓▓▓░░ 200/319g       │
│  Fat     ▓▓▓░░░ 45/69g         │
│                                 │
│  Buổi tập: Ngực + Vai ✅        │  ← Workout
│  Volume: 8.400kg tổng           │
│                                 │
│  Nước: 1.600 / 2.500ml ⚠️       │  ← Water
│  Giấc ngủ tối qua: 7.5h ✅      │  ← Sleep
│  Cân nặng sáng nay: 74.8kg      │  ← Body Metrics
│                                 │
│  [Xem báo cáo tuần]             │
└─────────────────────────────────┘
```

**Health Score tổng hợp theo ngày:**

App tính 1 điểm sức khỏe tổng thể (0-100) từ tất cả chỉ số:

| Tiêu chí | Điểm tối đa | Cách tính |
|---|---|---|
| Đạt ≥80% calo mục tiêu | 20đ | Không ăn quá ít hoặc quá nhiều |
| Đạt ≥80% protein mục tiêu | 20đ | Quan trọng nhất cho tăng cơ |
| Hoàn thành buổi tập (ngày tập) | 20đ | Theo lịch đã đặt |
| Ngủ ≥7 tiếng | 20đ | Phục hồi cơ bắp |
| Uống ≥80% lượng nước mục tiêu | 20đ | Hydration |

Tổng 100 điểm → ngưỡng tính vào streak là **≥60 điểm**.

---

## Phần 5: Cơ chế Streak — Tính điểm chi tiết

### Streak được tính như thế nào?

Mỗi ngày hệ thống chạy lúc **23:59** để đánh giá ngày hôm đó đạt streak hay không.

**Điều kiện bắt buộc (phải đạt ít nhất 3 trong 5):**

```
✅ Điều kiện 1 — Dinh dưỡng (20đ)
   Đã log ít nhất 2 bữa ăn trong ngày
   VÀ tổng calo đạt 70-120% mục tiêu
   (Không log = 0đ, log nhưng ăn dưới 70% hoặc trên 120% = 10đ)

✅ Điều kiện 2 — Protein (20đ)
   Đạt ≥80% lượng protein mục tiêu trong ngày
   (Chỉ áp dụng nếu mục tiêu là tăng cơ / recomp)
   (Mục tiêu khác: tiêu chí này thay bằng macro balance tổng quát)

✅ Điều kiện 3 — Vận động (20đ)
   Ngày tập: Hoàn thành ít nhất 1 buổi tập có log trong app
   Ngày nghỉ: Đi đủ 5.000 bước (tích hợp pedometer) HOẶC tự đánh dấu "ngày nghỉ"
   → Mỗi tuần được phép đánh dấu tối đa 2 ngày nghỉ không mất điểm vận động

✅ Điều kiện 4 — Giấc ngủ (20đ)
   Log giờ ngủ / thức dậy
   VÀ tổng giờ ngủ ≥6 tiếng
   (Log đủ nhưng ngủ 5-6h = 10đ, không log = 0đ)

✅ Điều kiện 5 — Nước uống (20đ)
   Uống ≥70% lượng nước mục tiêu trong ngày
```

**Ngưỡng đạt streak:**
- Tổng ≥60/100 điểm → **Streak +1** ✅
- Tổng 40-59 điểm → **Ngày trung bình** — không tăng, không mất streak
- Tổng <40 điểm → **Streak reset về 0** ❌ (trừ khi dùng Streak Freeze)

---

### Streak Freeze hoạt động như thế nào?

```
Mỗi tháng: Người dùng được nhận 1 Streak Freeze miễn phí
Điều kiện nhận thêm: Streak đạt 30 ngày → nhận thêm 1 Freeze bonus

Cách dùng:
  → Trước 23:00 hôm đó, người dùng nhấn "Dùng Streak Freeze"
  → Hoặc hệ thống tự dùng vào ngày hôm sau nếu người dùng bật "Tự động bảo vệ"

Giới hạn: Không dùng 2 ngày liên tiếp
```

---

### Huy hiệu Streak (Badges)

| Mốc | Huy hiệu | Phần thưởng |
|---|---|---|
| 3 ngày | 🔥 Khởi đầu | Mở khóa gợi ý AI cơ bản |
| 7 ngày | 🔥🔥 Tuần đầu | +1 Streak Freeze |
| 14 ngày | ⚡ Đang bốc | Mở khóa báo cáo chi tiết |
| 30 ngày | 💎 Tháng vàng | +1 Streak Freeze + huy hiệu profile |
| 60 ngày | 🏆 Chuyên nghiệp | Mở khóa so sánh với cộng đồng |
| 100 ngày | 👑 Huyền thoại | Huy hiệu đặc biệt trên ranking |

---

## Phần 6: Theo dõi tiến trình — Khi nào đạt mục tiêu?

### Hệ thống dự đoán thông minh

Backend chạy thuật toán dự đoán mỗi tuần, dựa trên dữ liệu thực tế của người dùng:

```
[Tuần 1 - Thiết lập baseline]
  → Thu thập: cân nặng, % mỡ, macro thực tế ăn, volume tập
  → Chưa dự đoán vì chưa đủ data

[Tuần 2-3 - Bắt đầu nhận ra pattern]
  → Tính: calo thiếu hụt thực tế trung bình mỗi ngày
  → Tính: tốc độ thay đổi cân nặng thực tế
  → So sánh với kế hoạch ban đầu

[Tuần 4+ - Dự đoán chính xác]
  → Nếu đang đúng lộ trình:
     "Với tốc độ hiện tại, bạn sẽ đạt 70kg vào 15/07/2026"
  → Nếu chậm hơn kế hoạch:
     "Bạn đang chậm hơn 2 tuần so với mục tiêu. Cần giảm thêm ~150 kcal/ngày"
  → Nếu nhanh hơn:
     "Bạn đang tiến nhanh hơn dự kiến. Hãy đảm bảo không giảm quá nhanh để tránh mất cơ"
```

---

### Báo cáo tuần (Weekly Report)

Mỗi Chủ nhật, app gửi notification → người dùng mở báo cáo tuần:

```
📊 Báo cáo tuần 15 (07/04 - 13/04/2026)

Cân nặng:    75.0 → 74.6kg (-0.4kg) ✅ Đúng lộ trình
% mỡ cơ thể: 18.0 → 17.7% (-0.3%) ✅
Vòng eo:     82 → 81.5cm (-0.5cm) ✅

Dinh dưỡng trung bình:
  Calo:    2.380/2.500 kcal (95%) ✅
  Protein: 142/150g (95%) ✅
  Carb:    290/319g (91%) ✅

Tập luyện: 4/4 buổi hoàn thành ✅
Tổng volume tuần: 34.200kg (+8% so với tuần trước) 📈

Giấc ngủ trung bình: 7.2 tiếng ✅
Nước uống trung bình: 2.100/2.500ml (84%) ⚠️ Cần uống thêm

Streak hiện tại: 18 ngày 🔥🔥

💡 Nhận xét AI:
"Tuần tốt! Điểm yếu nhất là nước uống — hãy đặt nhắc nhở mỗi 2 tiếng.
Volume tập đang tăng tốt, cơ thể đang phục hồi tốt dựa trên giấc ngủ của bạn."

Dự kiến đạt mục tiêu: 28/08/2026 (còn 16 tuần)
```

---

### Milestone tự động — Mốc đáng nhớ

App tự động phát hiện và chúc mừng các mốc quan trọng:

```
"🎉 Bạn vừa giảm được 2kg đầu tiên!"
"💪 Chest press của bạn tăng 10kg so với tháng trước!"
"😴 Bạn ngủ đủ 7 tiếng suốt 2 tuần liên tiếp!"
"🥗 Tuần này bạn đạt protein mục tiêu mỗi ngày!"
```

Những milestone này cũng **chia sẻ được lên Moment** để bạn bè biết và react.

---

## Phần 7: Sơ đồ liên kết tổng thể

```
                    [MỤC TIÊU]
                  (Tăng cơ giảm mỡ)
                        │
          ┌─────────────┼─────────────┐
          ↓             ↓             ↓
    [DINH DƯỠNG]  [TẬP LUYỆN]  [NGHỈ NGƠI]
    Calo mục tiêu  Lịch tập     Giấc ngủ
    Macro target   Volume log   Sleep score
          │             │             │
          └─────────────┼─────────────┘
                        ↓
                 [DASHBOARD]
              Health Score hôm nay
                        │
                        ↓
              [BODY METRICS]
         Cân nặng / % mỡ / Vòng đo
                        │
                        ↓
              [BÁO CÁO TUẦN]
          So sánh thực tế vs kế hoạch
                        │
                        ↓
              [DỰ ĐOÁN MỤC TIÊU]
          Bao giờ đạt? Cần điều chỉnh gì?
                        │
          ┌─────────────┼─────────────┐
          ↓             ↓             ↓
       [STREAK]    [RANKING]     [MOMENT]
     Duy trì đà  So với bạn bè  Chia sẻ thành tích
```

---

## Phần 8: Luồng thay đổi khi Mục tiêu thay đổi

Người dùng đạt mục tiêu hoặc muốn đổi mục tiêu:

```
Người dùng vào Goals → nhấn "Cập nhật mục tiêu"
  → Chọn mục tiêu mới (ví dụ: từ Recomposition → Tăng sức mạnh)

Backend tự động:
  1. Tính lại calo mục tiêu mới (có thể tăng lên để hỗ trợ tăng sức mạnh)
  2. Tính lại phân bổ macro (protein vẫn cao, tăng carb hơn)
  3. Gợi ý điều chỉnh lịch tập (tăng volume, giảm cardio)
  4. Reset dự đoán timeline

Dashboard cập nhật ngay lập tức với mục tiêu mới.
Lịch sử dữ liệu cũ được giữ nguyên để so sánh.
```

---

## Tóm tắt — Vì sao app này hoạt động hiệu quả?

| Nguyên lý | Cách app thực hiện |
|---|---|
| **Data-driven** | Mọi gợi ý dựa trên dữ liệu thực tế của người dùng, không phải công thức chung chung |
| **Liên kết chéo** | Ngủ ít → cảnh báo tập luyện; Uống thiếu nước → điều chỉnh mục tiêu ngày tập |
| **Kỳ vọng thực tế** | Không hứa hẹn kết quả nhanh, dự đoán dựa trên tốc độ thực tế của từng người |
| **Gamification** | Streak + Ranking + Badges giữ chân người dùng dù ngày đó không muốn làm gì |
| **Nhắc nhở thông minh** | Không spam — chỉ nhắc khi thực sự cần thiết dựa trên dữ liệu ngày đó |
| **Celebration** | Tự động phát hiện mốc quan trọng, tạo cảm giác chiến thắng nhỏ mỗi tuần |
