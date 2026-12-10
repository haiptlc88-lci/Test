# Sticky note lịch hằng ngày

Một tờ giấy ghi nhớ màu vàng hiển thị lịch trong ngày. Mở lên là thấy ngay việc đang diễn ra.

## Tính năng

- Tự nhận biết hôm nay là thứ mấy (Chủ nhật dùng lịch riêng).
- Việc đang diễn ra được tô nổi bật và trang tự cuộn đến đúng dòng đó. Việc đã qua mờ đi.
- Hiển thị bài tập của ngày.
- Chạm vào dòng để đánh dấu đã xong. Dấu tick lưu trong trình duyệt của bạn và tự reset mỗi ngày.
- Chạy offline, không cần máy chủ, không thu thập dữ liệu.

## Cách dùng

Mở link GitHub Pages của repository này trên điện thoại hoặc máy tính. Trên điện thoại, thêm vào màn hình chính để mở nhanh.

## Tự sửa lịch của bạn

Mở `index.html`, tìm phần `<script>` ở cuối file và sửa các mảng:

- `WD`: lịch thứ 2 – thứ 7. Mỗi dòng là `["giờ bắt đầu", "giờ kết thúc", "việc", "k"]`, thêm `"k"` nếu muốn in đậm.
- `SD`: lịch Chủ nhật, cùng định dạng.
- `WK`: bài tập của từng ngày, từ thứ 2 đến Chủ nhật.

Với việc qua nửa đêm, dùng giờ lớn hơn 24 (ví dụ `29:45` là 5:45 sáng hôm sau).

## Nhắc giờ trên điện thoại

Trang web không tự đặt được báo thức. File `Lich_nhac_nho.ics` là lịch mẫu có thông báo đúng giờ, bạn nhập vào Google Calendar hoặc Lịch iPhone. Đây là lịch cá nhân mẫu, nên hãy sửa giờ cho phù hợp với bạn.

## Lưu ý

- Dấu tick lưu riêng trên từng trình duyệt và thiết bị, không đồng bộ giữa các máy.
- Phông chữ viết tay cần mạng để tải lần đầu, nếu không sẽ dùng phông dự phòng.

## Giấy phép

MIT, xem file `LICENSE`.
