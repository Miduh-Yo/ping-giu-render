# Ping giữ Render thức
Mục đích: GitHub Actions gọi định kỳ hai phần mềm trên Render gói miễn phí để chúng không ngủ (tránh 502 lần mở đầu).
URL: https://ma-hang-tth.onrender.com/api/may-may/ping và https://tth-accounting-quiz.onrender.com/api/health
Lịch: mỗi 10 phút, 06:30–18:30 giờ Việt Nam, thứ Hai–thứ Bảy (GitHub có thể chạy trễ vài phút).
Chạy tay: tab Actions → «Ping giu Render thuc» → Run workflow. Tắt: Actions → ... → Disable workflow. Gỡ: xóa kho.
Kho Public bị GitHub tắt lịch sau 60 ngày không hoạt động: vào tab Actions bật lại hoặc push một commit nhỏ.
