# PROJECT: CHESSBFUN

## 1. Giới thiệu dự án

Phát triển một trò chơi fanmade lấy cảm hứng từ cơ chế chiến đấu của Undertale, kết hợp với chủ đề Chess (cờ vua).

Tên dự án:&#x20;

Thể loại: CHESSBFUN

- RPG
- Turn-based Battle
- Chess
- Bullet Chess

Mục tiêu: Tạo một trò chơi có giao diện pixel art, hệ thống chiến đấu riêng và chế độ chơi cờ vua 1 phút.

## 2. Thiết kế giao diện Battle UI

Giao diện chiến đấu gồm thanh HP và 5 nút chức năng.

### HP

- Biểu tượng: Quân Tốt (♟).
- Mỗi quân Tốt đại diện cho một đơn vị máu.
- Có hiệu ứng khi mất HP.
- Hiển thị HP hiện tại và HP tối đa.

### Các nút chức năng

| Nút   | Biểu tượng | Chức năng          |
| ----- | ---------- | ------------------ |
| FIGHT | ♜          | Tấn công           |
| ACT   | ♞          | Tương tác          |
| ITEM  | ♝          | Sử dụng vật phẩm   |
| MERCY | ♛          | Tha thứ            |
| SOLO  | ♚          | Chơi cờ vua 1 phút |

SOLO là nút đặc biệt, cần có thiết kế nổi bật hơn các nút còn lại.

## 3. SOLO MODE – Bullet Chess

Xây dựng chế độ chơi cờ vua với các yêu cầu:

- Bàn cờ 8×8.
- Đầy đủ 32 quân cờ.
- Tuân thủ luật cờ vua tiêu chuẩn.
- Hỗ trợ nhập thành.
- Hỗ trợ bắt tốt qua đường (En Passant).
- Hỗ trợ phong cấp.
- Phát hiện chiếu, chiếu hết và hòa.
- Đồng hồ cờ vua: 1 phút mỗi bên.
- Đồng hồ bắt đầu chạy khi ván đấu bắt đầu.
- Hết giờ sẽ xử lý kết quả theo luật cờ vua.

Có thể sử dụng thư viện chess.js để xử lý luật cờ vua, không tự viết lại toàn bộ luật nếu không cần thiết.

## 4. Phong cách đồ họa

- Pixel Art.
- Giao diện nền đen.
- Viền trắng.
- Màu nhấn đỏ.
- Font chữ pixel.
- Hiệu ứng chuyển động đơn giản.
- Các nút có hiệu ứng khi hover và được chọn.

Tham khảo phong cách UI của Undertale nhưng tự thiết kế hình ảnh, biểu tượng và tài nguyên đồ họa. Không sao chép trực tiếp tài nguyên có bản quyền.

## 5. Kiến trúc hệ thống

Chia dự án thành các module độc lập:

- UI System
- Battle System
- HP System
- Fight System
- ACT System
- Item System
- Mercy System
- Chess Engine
- SOLO Mode
- Sound System
- Save System

Các module phải có cấu trúc rõ ràng, hạn chế phụ thuộc lẫn nhau.

## 6. Yêu cầu kỹ thuật

- Giao diện responsive.
- Hỗ trợ Windows và trình duyệt máy tính.
- Code sạch, dễ bảo trì.
- Tách riêng HTML, CSS và JavaScript nếu sử dụng nền tảng Web.
- Không viết toàn bộ game trong một file.
- Xử lý lỗi và kiểm tra dữ liệu đầu vào.
- Không sử dụng tài nguyên bên ngoài không rõ giấy phép.

## 7. Quy trình phát triển

Thực hiện theo thứ tự:

1. Khởi tạo cấu trúc dự án.
2. Xây dựng giao diện Battle UI.
3. Xây dựng HP System.
4. Lập trình FIGHT, ACT, ITEM, MERCY.
5. Xây dựng Chess Engine.
6. Xây dựng SOLO Mode.
7. Thêm âm thanh và hiệu ứng.
8. Kiểm thử và sửa lỗi.
9. Hoàn thiện game.

## 8. QUY TẮC LÀM VIỆC CHO CLAUDE CODE

- Trước tiên, hãy phân tích yêu cầu và đề xuất kiến trúc.
- Kiểm tra các file hiện có trước khi chỉnh sửa.
- Không tự ý xóa những chức năng đã hoàn thành.
- Không tạo giao diện giả chỉ để minh họa.
- Mọi nút bấm phải có chức năng thực tế.
- Không sử dụng code giả (pseudo-code) thay cho chức năng cần triển khai.
- Sau mỗi giai đoạn, chạy thử và kiểm tra lỗi.
- Nếu gặp lỗi, hãy tìm nguyên nhân và sửa tận gốc.
- Chia công việc thành từng giai đoạn nhỏ.
- Không cố hoàn thành toàn bộ game trong một lần nếu chưa kiểm thử.

**BẮT ĐẦU:** Phân tích dự án, đề xuất cấu trúc thư mục và triển khai giai đoạn đầu tiên. Chưa chuyển sang giai đoạn tiếp theo khi giai đoạn hiện tại chưa hoạt động ổn định.
