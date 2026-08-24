HSK3 600 – Web app luyện thi HSK 3 Classic
================================================

Cách dùng nhanh
1. Mở file index.html bằng Chrome/Edge.
2. App có sẵn đủ 600 dòng từ vựng tiếng Việt (HSK1 150 + HSK2 150 + HSK3 300).
3. Khi có Internet, app tự tải pinyin + câu ví dụ tiếng Trung từ nguồn LunaCards và lưu cache trên trình duyệt.
4. Nếu mở file trực tiếp mà trình duyệt chặn tải dữ liệu làm giàu, hãy chạy:
      python -m http.server 8080
   tại thư mục hsk3_app, rồi mở http://localhost:8080

Các phần chính
- 600 từ vựng, lọc theo HSK/chủ đề/trạng thái, TTS tiếng Trung.
- Bài luyện 10 câu theo từng chủ đề: Hán tự→nghĩa, nghĩa→Hán tự, nghe, điền từ.
- Ngữ pháp HSK 1–3 với công thức, ví dụ, bài tập.
- Luyện nghe với tốc độ 0.7x / 0.9x / 1.0x.
- Đề thi thử 80 câu: 40 Nghe + 30 Đọc + 10 Viết, đồng hồ 90 phút.
- Sổ lỗi: thống kê từ/câu sai, đề đã làm, tỉ lệ đúng theo chủ đề.
- Tiến độ lưu bằng localStorage trên chính trình duyệt.

Lưu ý
- Đây là phiên bản HSK 3 Classic / HSK 2.0 theo yêu cầu 600 từ.
- HSK mới (HSK 3.0/đề cương mới) có hệ từ vựng khác; không trộn vào bộ 600 từ này.


BỔ SUNG 14 ĐỀ SƯU TẦM + AUDIO
- H31001, H31002, H31003, H31004, H31005, H31006, H31007, H31008, H31327, H31328, H31329, H31330, H31332, H31333.
- Mỗi bộ có PDF đề thi và MP3 nghe gốc, mở trực tiếp trong mục “14 đề + audio”.
- Có đồng hồ 90 phút, lưu điểm tự chấm /300, đánh dấu hoàn thành và thống kê số đề đã làm.
- PDF có phần đề, transcript nghe và đáp án ở cuối tài liệu.
- Để PDF/audio hoạt động ổn định nhất, giải nén toàn bộ ZIP và chạy start_app.py; không di chuyển riêng file index.html khỏi thư mục.

CẬP NHẬT MỚI
- Đã thêm H31006, H31007, H31008 cùng MP3 tương ứng.
- Audio: H31006 ~35:55; H31007 ~36:09; H31008 ~36:13.


CẬP NHẬT H31327–H31330
- Đã thêm 4 đề H31327, H31328, H31329, H31330 cùng MP3 tương ứng.
- Mỗi PDF mới có 16 trang; cấu trúc 40 Nghe + 30 Đọc + 10 Viết.
- Audio: H31327 ~35:50; H31328 ~35:16; H31329 ~35:34; H31330 ~35:34.


CẬP NHẬT H31332–H31333
- Đã thêm H31332 và H31333 cùng MP3 tương ứng.
- H31332: PDF 16 trang, audio ~36:07.
- H31333: PDF 22 trang, audio ~34:56.
- Tổng app hiện có 14 đề HSK 3 và 14 audio MP3.
