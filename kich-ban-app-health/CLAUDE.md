# CLAUDE.md — Dự án "Kịch bản app health"

File này tóm tắt nội dung chính của dự án để phát triển các nội dung sáng tạo mới. Chỉ ghi những gì có trong các file kịch bản ở `kich-ban/`. Chỗ nào chưa rõ thì ghi "CHƯA CÓ", không đoán.

## 1. Bối cảnh

- Người làm: tnd, phòng Creator, iKame Global. Công việc: sáng tạo nội dung performance (video quảng cáo) cho dự án app health.
- Sản phẩm: app/web quét mặt bằng camera điện thoại để ra chỉ số sức khỏe. Trong các kịch bản, màn hình demo hiện:
  - Blood Pressure (ví dụ "120/82 mmHg" hoặc "120/80 mmHg") kèm nhãn xanh lá "NORMAL"
  - Pulse: 75 bpm
  - Stress: 20%
- Cách gọi sản phẩm trong file không thống nhất: FaceAura, FaceVital, "facescan". Tên miền đọc trong lời thoại: **faceaura.org**. Tên chính thức: CHƯA CÓ (cần hỏi tnd trước khi viết mới).
- Khung hình chung: video dọc 9:16 (1080x1920). Lời thoại và phụ đề bằng tiếng Anh (thị trường Mỹ). Ghi chú và mô tả cảnh bằng tiếng Việt.
- Kết cấu video mẫu: hook gây sợ hoặc gây tò mò → bác sĩ (authority) → giơ điện thoại → demo app (proof) → kết quả "completely normal!".

## 2. Các file kịch bản (trong `kich-ban/`)

- `5-kich-ban-3d-huyet-ap-cao.md`: 5 hook 3D huyết áp cao (6 s) + bác sĩ demo FaceAura (kịch bản 1–5).
- `5-kich-ban-3d-huyet-ap-cao-dot-2.md`: đợt 2, kịch bản 6–10, cùng cấu trúc.
- `kich-ban-3d-me-bau-huyet-ap-cao.md` và `kich-ban-3d-me-bau-bo-cuc-chuan.md`: hook 3D mẹ bầu huyết áp cao, bản bố cục chuẩn.
- `5-kich-ban-hook-cctv-moi.md`: 5 kịch bản hook CCTV (FaceAura / facescan), mỗi kịch bản 3 cảnh hook, hook 19,9 s.
- `6-kich-ban-hook-cctv-dot-3.md`: 6 kịch bản hook CCTV đợt 3 (FaceVital / faceaura.org), hook 19 s. Phần bác sĩ, voiceover, subtitles, text overlay giữ nguyên bản mẫu, chỉ thay 3 cảnh hook và SFX đoạn lặng 0:03.10–0:04.83.
- `facevital-cctv-heart-attack-0-19s.md` và `...-chi-tiet.md`: bóc tách video gốc "CCTV heart attack" (0:00–0:19), bản chi tiết viết lại để AI sản xuất.
- `kich-ban-bac-si-dong-mach-facescan.md`: kịch bản bác sĩ động mạch, hook 30,3 s, dựa trên video "metabofix_doc".
- `phien-am-metabofix-doc.md`: phiên âm Whisper video "metabofix_doc" (66 s) — "Five signs your arteries are already damaged…".

## 3. Các dạng hook và angle đã dùng

### 3.1. Hook CCTV (camera giám sát "bắt gặp" người lên cơn đau tim)
- Angle: "A heart attack can happen to anyone, at anytime". Mỗi hook gồm 3 clip CCTV 1–2 giây, 3 người khác tuổi và khác bối cảnh, cắt cứng, rồi sang bác sĩ.
- Video gốc (FaceVital): trạm xăng (nam ~40–50 tuổi) → phòng khách (ông cụ 70+) → vỉa hè khu dân cư (phụ nữ ~40 dắt chó beagle).
- Đợt "CCTV mới" (mỗi kịch bản 3 cảnh):
  1. Phòng gym, thang máy, nanny cam ban đêm
  2. Siêu thị, xe buýt, hồ bơi sau nhà
  3. Công trường, bếp nhà hàng, hầm gửi xe
  4. Baby monitor ban đêm, văn phòng, xúc tuyết trước nhà
  5. Quán cà phê, thang cuốn trung tâm thương mại, xe công nghệ ban đêm
- Đợt 3 (6 kịch bản):
  1. Bố gục trên sofa, chó kéo con / ATM / cây xăng
  2. Bodycam cảnh sát / xe buýt trường học / camera mũ bảo hiểm xe đạp
  3. Ông nướng BBQ sân sau / xe nâng trong kho / cửa lên máy bay
  4. Hành lang khách sạn / tiệm giặt / bố đẩy xe nôi qua đường (dashcam)
  5. Quầy drive-thru / sân tennis / camera bẫy ảnh trên đường mòn
  6. Tiệm cắt tóc / cabin máy kéo / boong phà
- Nguyên tắc chân thực của clip CCTV (từ file chi tiết):
  - Camera khóa chết, không pan/zoom/rung; đặt cao, chúc xuống
  - Chất hình thiết bị giám sát: hơi mềm, nén, vỡ khối khi ngã nhanh, vùng sáng cháy trắng
  - Người không nhìn vào camera, ngã theo trọng lượng cơ thể, không diễn
  - Có thể có HUD (timestamp, tên camera như "CAM 03 CARDIO"); video gốc FaceVital thì không có HUD
  - Mặt người thật như ngoài đời (lỗ chân lông, nếp nhăn, mặt hơi bất đối xứng), không da láng, không giống CGI

### 3.2. Hook 3D huyết áp cao (6 s)
- Phong cách: hoạt hình 3D kiểu Pixar, render mềm, không phải ảnh người thật. Học edit từ ref organlens3d: cú máy đẩy lại gần chậm → cắt 1 lần sang góc rộng thấp → đẩy gần lại.
- Angle: huyết áp cao thường không có triệu chứng, đến khi gây đột quỵ.
- Kịch bản 1–5: đàn ông đột quỵ trong bếp; mẹ bầu tiền sản giật ở siêu thị; ông nội chơi với cháu trong vườn; nhân viên văn phòng đau đầu dữ dội; người chạy bộ ngã giữa công viên.
- Kịch bản 6–10 (đợt 2): tài xế xe công nghệ choáng khi dừng đèn đỏ rồi gục xuống vô lăng; bà ngoại bưng giỏ đồ leo cầu thang; cô giáo đang giảng bài đau đầu, máu cam; thợ máy nâng lốp xe; bố thổi nến sinh nhật con bỗng ôm ngực.
- Có thêm kịch bản riêng cho mẹ bầu huyết áp cao (nước ối vỡ, khuỵu xuống; bác sĩ trong phòng mổ).
- Text overlay hook đã dùng (viết hoa, 2 dòng): "HIGH BLOOD PRESSURE / OFTEN HAS NO WARNING", "HIGH BLOOD PRESSURE / IN PREGNANCY IS DANGEROUS", "NEARLY HALF OF US ADULTS / HAVE HIGH BLOOD PRESSURE", "HEADACHE AND BLURRED VISION? / CHECK YOUR BLOOD PRESSURE", "FEEL HEALTHY? / YOU STILL NEED TO CHECK", "HIGH BLOOD PRESSURE / THE SILENT DAMAGE", "A LEADING CAUSE OF / HEART DISEASE AND STROKE", "STRESS. SALT. GENES. / THEY ALL RAISE YOUR BLOOD PRESSURE", "MILLIONS HAVE HIGH BLOOD PRESSURE / AND FEEL NOTHING", "DON'T WAIT FOR A WARNING SIGN / CHECK YOUR BLOOD PRESSURE", "HIGH BLOOD PRESSURE / THE SILENT PREGNANCY RISK".

### 3.3. Hook bác sĩ động mạch (talking head)
- Nguồn: video "metabofix_doc". Bác sĩ ngồi bàn trong văn phòng bệnh viện, kèm clip 3D tia X mạch máu đỏ chèn giữa khung.
- Angle: "5 signs your arteries are already damaged"; động mạch có thể tắc 70% mà vẫn thấy bình thường ("No pain, no symptoms, nothing").
- Text overlay: "5 signs your arteries / are already damaged".
- Năm dấu hiệu trong phiên âm: khó thở khi làm việc từng dễ; đau âm ỉ ở hàm, cổ hoặc vai trái; sưng mắt cá cuối ngày; khó thở ban đêm phải kê thêm gối; mệt mỏi ngủ không hết.

## 4. Nhân vật, bối cảnh, phong cách hay gặp

- Bác sĩ (cố định trong phần sau hook):
  - Nữ bác sĩ da màu ~45–50 tuổi, scrubs cổ V navy, mũ phẫu thuật navy, ống nghe đen quanh cổ, tóc tết gọn — phòng mổ bệnh viện hiện đại, tông lạnh xanh–trắng.
  - Nam bác sĩ da trắng ~50 tuổi, scrubs xanh nhạt, mũ navy — văn phòng bệnh viện.
  - Bác sĩ nhìn thẳng ống kính, giọng nghiêm túc rồi vui khi ra kết quả.
- Hành động chuẩn của bác sĩ: nói mở lời → rút điện thoại → giơ điện thoại → mở tên miền → đặt mặt trước camera → scan → "Look at that" → "completely normal!". Có đoạn quay qua vai bác sĩ nhìn vào màn hình.
- Nạn nhân hook: nhiều độ tuổi (trẻ → cao tuổi), nhiều bối cảnh đời thường, cơn đau đến đột ngột giữa việc bình thường (đổ xăng, nấu ăn, chạy bộ, dắt chó, thổi nến sinh nhật…). Hành động hay gặp: tay ôm ngực, khuỵu gối, ngã xuống.
- Bảng màu và ánh sáng: ghi mã hex cho từng bối cảnh. CCTV: ám xanh lục/xanh lạnh, đèn LED trần, viền tối bo góc. 3D: ánh sáng mềm, tông ấm, contrast thấp, hậu cảnh ít chi tiết nhưng không xóa nền. Phòng bác sĩ: tông lạnh xanh–trắng.
- Giọng voiceover 3D: nữ trung niên ấm, cùng giọng bác sĩ, đọc off-screen.

## 5. Quy tắc format kịch bản

Mỗi kịch bản dùng cấu trúc sau (giữ nguyên khi viết mới):

- Dòng đầu: `Hook: <số> giây` (ví dụ "Hook: 22,8 giây", "Hook: 19,9 giây", dùng dấu phẩy thập phân).
- Mỗi phân cảnh: `[0:00.00–0:02.80] TÊN PHÂN CẢNH VIẾT HOA (ghi chú máy)`. Thời gian theo định dạng phút:giây.phần trăm giây.
- Dưới mỗi phân cảnh, các mục gạch đầu dòng (CCTV): Đặc trưng camera · Chất hình · HUD · Màu (kèm hex) · Bối cảnh · Nhân vật · Chân thực nhân vật · Diễn biến theo mốc giây · Âm thanh · Chuyển cảnh.
- Mỗi phân cảnh (3D): Phong cách hình · Bối cảnh · Ánh sáng và màu (hex) · Nhân vật · Góc máy · Cử chỉ và cảm xúc theo mốc giây · Âm thanh · Video inset · Lời thoại nhân vật · Voiceover · Chuyển cảnh.
- Cuối kịch bản có 3 khối riêng:
  - `Voiceover`: từng câu kèm mốc giây `[0:06.50–0:08.40] "..."`.
  - `Subtitles`: mô tả kiểu chữ (đo trên khung 1080x1920: vị trí theo % chiều cao, kiểu font, màu hex, viền, hiệu ứng từ đang đọc) rồi timeline từng cụm 2–4 từ `[mốc] "cụm chữ"`.
  - `[TEXT OVERLAY HOOK]`: mốc giây, kiểu chữ (hoa/thường), số dòng, căn lề, nội dung, màu hex từng cụm, nền, font, vị trí/tỷ lệ, chuyển động.
- Mẫu kiểu chữ đã dùng:
  - Subtitles CCTV/FaceVital: viết thường, 1 dòng, căn giữa, 2–4 từ/lần, ở ~84–87% chiều cao, chữ trắng #FFFFFF, từ đang đọc đổi xanh lá #22E15D và phóng ~110%, viền đen.
  - Subtitles 3D: viết thường, 1 dòng, 2–3 từ/lần, ở ~75–79% chiều cao, font condensed đậm, từ đang đọc đổi đỏ #D80000, viền đen mỏng.
  - Subtitles bác sĩ động mạch: viết hoa 2 dòng, đỏ #F00044 cho ý cảnh báo, xanh #00F800 cho ý bình thường/tích cực.
  - Text overlay "A HEART ATTACK / CAN HAPPEN TO ANYONE / AT ANYTIME": 3 dòng, "HEART ATTACK" đỏ #EF233C, "ANYONE" và "ANYTIME" vàng #FFD60A, còn lại trắng.
- Phần bác sĩ + voiceover + subtitles + text overlay thường giữ nguyên giữa các kịch bản trong cùng đợt, chỉ đổi phần hook.
- Voiceover phần demo (nhiều file dùng chung): "…just open faceaura.org and put your face in front of the camera. Look at that—120 over 82 mmHg, completely normal!"

### Brief cho AI automation (skill)
- Chỉ kích hoạt khi tin nhắn có đúng cú pháp `$format-video-ai-automation`. Không có cú pháp này thì không tự áp format.
- Chuyển kịch bản thành brief chuẩn 8 mục: 1) Style & ý tưởng · 2) Nhân vật · 3) Bối cảnh & camera · 4) Đạo cụ & điện thoại · 5) Timeline · 6) Chữ hậu kỳ (Subtitles + TEXT OVERLAY HOOK) · 7) Phải thấy · 8) Loại clip nếu / không làm.
- Giữ nguyên nội dung, không lược, không đổi, không thêm. Ô thiếu ghi `[CHƯA CÓ — cần bổ sung]` và liệt kê ngoài brief. Mỗi kịch bản một khối code.

## 6. Quy tắc làm việc

- Trả lời tiếng Việt, ngắn gọn, đi thẳng vào ý chính. Dùng gạch đầu dòng; chỉ dùng bảng khi cần so sánh. Giải thích bằng từ đơn giản.
- Thiếu thông tin quan trọng thì hỏi tnd một câu, không tự đoán.
- Không tự thêm số liệu, ngày tháng hay cam kết mà tnd chưa nói.
- Việc phức tạp thì nêu kế hoạch ngắn trước khi làm.
- Chỉ ghi điều có trong file nguồn, không bịa.
- Lưu file mới vào `kich-ban/` (kịch bản) trong thư mục dự án.

## 7. Lưu ý đã biết

- Video FaceVital ghi tên miền **faceaura.org** (phụ đề và lời thoại), không phải FaceVital. Tên sản phẩm giữa các file chưa thống nhất.
- Video gốc: màn hình app hiện "120/80 mmHg" nhưng lời thoại đọc "120 over 82 mmHg". Chữ trên UI bị méo ("1220/80") nên có dấu hiệu dựng bằng AI.
- Bản bóc tách gốc không nghe được âm thanh nên phần lời 0:00–0:06.50 của video CCTV gốc còn thiếu transcript. Bản chi tiết có các mục đánh dấu (ĐỀ XUẤT) là gợi ý thêm, không có trong video gốc.
- Các file 3D: ref organlens3d chỉ xem được khung hình, không nghe được âm thanh.
- Số liệu trong voiceover 3D ("nearly half of US adults", "many don't know it") lấy theo số liệu công khai của CDC; cần đối chiếu lại nguồn trước khi chạy quảng cáo.
- Phụ đề bác sĩ động mạch ngắt cụm "NOTHING BUT / YOUR BODY IS" lệch so với câu nói, giữ như video gốc.
- Dòng subtitle ở file mẫu bác sĩ khác nhau chút: "Look at that, 120" (một số file) và "Look at that—120" (file FaceVital). Cần chọn một cách khi viết mới.
