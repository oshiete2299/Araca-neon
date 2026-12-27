# Arcane Neon · Lịch trình phát triển

Cập nhật ngày 28/12/2026. Triển khai theo thứ tự dưới đây. Ô đã đánh dấu là phần đã chạy thử trong game. Mỗi lần cập nhật ghi kết quả và việc kế tiếp ở cuối tệp.

**Đã hoàn thành và kiểm tra giai đoạn 02, 03, 04 và 05. Tiếp theo là giai đoạn 06.**

Theo yêu cầu cập nhật của chủ dự án, dựng toàn bộ môi trường bằng Canvas, không nạp hình AI. Nhân vật và hiệu ứng chiến đấu giữ sprite gốc. Kiểm tra ở tỉ lệ chơi thật, cả khi di chuyển, đổi bản đồ và bật giảm hiệu ứng.

- [x] Gỡ ảnh AI khỏi dự án. Kiểm tra đường dẫn nạp và thư mục tài nguyên.

## 01 · Bản đồ và môi trường
- [x] Dùng chung mặt đất giữa sảnh và trận ở Đồng Cỏ, Sa Mạc. Kiểm tra sàn thép Căn Cứ Đêm.
- [x] Biến đổi cảnh quan theo vùng, có mốc nhận biết khi đi xa và khi quay lại.
- [x] Đồng Cỏ · cụm cây, cỏ ven đường và tiền đồn.
- [x] Đồng Cỏ · suối, cầu và phản ứng khi đi qua.
- [x] Sa Mạc · công trình cổ, phế tích và cảnh quan quanh các cồn cát.
- [x] Sa Mạc · kim tự tháp, đài đá, bụi cát và vân cồn cát.
- [x] Căn Cứ Đêm · máy phát, ăng ten vệ tinh, sàn thép và đèn tín hiệu.
- [x] Kiểm tra độ che nhân vật, lối đi và hình ảnh khi cuộn xa trên ba bản đồ ban đầu.
- [x] Núi Lửa · khe dung nham, cột bazan, tàn lửa bay và miệng núi lửa ở xa.
- [x] Bắc Cực · băng nứt, cụm băng phản chiếu, cực quang và tuyết nhẹ.
- [x] Lọc vật thể ngoài camera, kiểm tra bóng và thứ tự lớp vẽ. Đo FPS trong bản ZIP đã giải nén trên Chrome.

### Ý tưởng mở rộng sau đợt này
- [ ] Sa Mạc · bão cát và bộ xương lớn.
- [ ] Căn Cứ Đêm · đường ống, cửa tự động và hơi nước.
- [ ] Núi Lửa · đá rơi và cơ chế phun trào.
- [ ] Bắc Cực · băng trơn, hồ băng và căn cứ tuyết.

## 02 · Chuyển động và hiệu ứng
- [x] Đồng bộ nhịp bước theo quãng đường.
- [x] Tăng giảm tốc, đổi hướng và dừng chân ở tám hướng điều khiển.
- [x] Đối chiếu từng bộ frame theo hướng, độ giật vũ khí và động tác chờ, mừng thắng.
- [x] Kiểm tra hiệu ứng chân theo mặt đất, cát và nước.

## 03 · Auto và radar
- [x] Dự báo đạn, đòn lao, né nhiều boss và hiển thị đường đi.
- [x] Chọn chiến thuật Tấn công, Phòng thủ, Cân bằng, Chiến thuật hoặc Thu thập.
- [x] Lưu lựa chọn, chỉ rõ mục tiêu và kiểm tra đường né trên màn hình nhỏ.
- [x] So sánh các chiến thuật cùng đội hình, độ khó và chuỗi ngẫu nhiên.

## 04 · Boss phối hợp
- [x] Một boss chính cùng 2–3 boss phụ, thanh máu riêng, thưởng sau khi hạ hết.
- [x] Liên kết bảo vệ, phản ứng khi mất đồng đội và đòn phối hợp có cửa né.
- [x] Chuyển pha ở 50% và 20%, kiểm tra biến hình, hoạt cảnh vào trận và kết liễu.
- [x] Trùm cuối nhiều bộ phận phá hủy được.

## 05 · Thử thách ngày
- [x] Xoay vòng từ thứ Hai đến Chủ nhật theo lịch quái đông, một vũ khí, chuỗi boss, bóng tối, tăng tốc, bốn boss, vô hạn.
- [x] Kỷ lục theo ngày, thưởng cố định một lần, kiểm tra đổi ngày và tải lại.

Trong sảnh, chọn Tự động rồi chọn chiến thuật. Bật Hiển thị đường đi Auto trong cài đặt hoặc lúc tạm dừng để xem mục tiêu và đường né. Trong Thử thách ngày, bấm dòng Map hôm nay để xem lịch và kỷ lục.

Thứ Hai đến thứ Bảy có ba đợt. Chủ nhật vô hạn. Qua đợt đầu được 150 vàng một lần mỗi ngày. Trận qua nửa đêm giữ ngày bắt đầu. Kỷ lục ưu tiên số đợt đã qua, sau đó đến số địch hạ trong lượt đó. Lưu tối đa 60 ngày đã chơi trên trình duyệt.

## 06 · Kết hợp thẻ và tiến hóa
- [ ] Thử Lửa + Gió, Điện + Nước, Băng + Bom, Laser + Phân thân, Drone + Tên lửa.
- [ ] Hiển thị điều kiện, kiểm tra tương tác với cộng hưởng, sát thương và hiệu năng.

## 07 · Chiến dịch và chế độ mới
- [ ] Chiến dịch chọn tuyến đường, lưu tiến độ và tiếp tục hành trình.
- [ ] Phòng thủ căn cứ, hai người cùng máy, phòng tập.
- [ ] Trang phục, xem lại trận đấu, thống kê kỹ năng và căn cứ có thể đi lại.

## Nhật ký kiểm tra
- Bản đầu kỳ · Đã kiểm tra ba sân, đội boss, radar và 54 lượt mô phỏng ở bản trước.
- Bước 03 · Ba sân đã qua kiểm tra va chạm, quay về điểm đầu, thứ tự lan can và mép khuất công trình. Không có lỗi hoặc cảnh báo console trong lượt kiểm tra này.
- 28/12/2026 · Trên mỗi sân, nhân vật đi gần 5.000 px rồi quay về. Kiểm tra thêm hai vị trí xa, thứ tự lan can cầu, mép công trình, va chạm và khung hình dọc. Cảnh vật trở lại đúng vị trí trong các ca thử.
- 28/12/2026 · Đã khôi phục biểu tượng Trụ đá gốc cho Bách Khoa. Cả ba bộ kiểm tra bản đồ, môi trường và đồ họa đều đạt sau khi sửa.
- 28/12/2026 · Giải nén bản phát hành, chạy bảy lượt Đấu Boss với Auto, về sảnh và tải lại. Chrome ghi nhận trung bình 78,9–90 FPS tùy lượt, không có lỗi hay cảnh báo console. Hai lượt dọc dùng khung nhìn giả lập. Chưa đo trên điện thoại thật.
- Giai đoạn 02 · Đã kiểm tra 8 hướng, dừng chân, tư thế 6 nhân vật và bề mặt cầu, nước, cỏ, cát. Dùng dáng chờ gốc kết hợp nhịp bật mừng ngắn sau mỗi đợt.
- Giai đoạn 03 · Đã so sánh 5 chiến thuật trên cùng hạt giống 41, Abigail, độ khó Trung bình. Kiểm tra lưu, bật tắt Auto và vùng chạm ở 390×844, 844×390, 1024×600.
- Giai đoạn 04 · Đã kiểm tra liên kết giảm sát thương, cảnh báo tia 1,1 giây, phản kích, hai mốc chuyển pha và phá 3 bộ phận Sol Dae Rokker. Đấu Boss qua hai đợt đầu ở độ khó Trung bình và Khó.
- Giai đoạn 05 · Thử 7 ngày, 21 đợt, đổi ngày giữa trận, qua năm mới, chơi lại và tải lại. Trả 150 vàng một lần khi qua đợt đầu, kỷ lục theo ngày. Chủ nhật đã kiểm tra tới khi vào đợt 4.
- Kiểm tra bổ sung · Đã sửa tính giáp khi trúng bộ phận và chạy lại bài thử thẻ. Mô phỏng 6 nhân vật × 3 chế độ × 3 hạt giống qua đợt đầu 54/54. Riêng thử thách ngày trong lượt mô phỏng này dùng luật Quái đông.
- Kiểm tra bản ZIP · Chọn và lưu chiến thuật, mở lịch tuần, vào trận và bật tắt Auto ở 1024×600, 390×844 và 844×390 trên Chrome. Khung dọc và ngang di động là giả lập.
- Kế tiếp · Giai đoạn 06, kiểm tra từng cặp thẻ và điều kiện tiến hóa.
