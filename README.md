# DevFit Quest (FitQuest)

**Game nhập vai trên web giúp sinh viên IT vận động 5–10 phút ngay tại bàn học.** Webcam và AI nhận diện tư thế (Google MediaPipe Pose) xác nhận từng động tác. Mỗi rep đúng là một đòn đánh vào quái vật đại diện cho "nỗi đau" của dân IT: *Đau Mỏi Vai Gáy, Cơn Buồn Ngủ, Thoái Hóa Cột Sống, Trì Trệ Lười Biếng, Bug Bất Tử* và boss *Deadline Đồ Án*.

> Đây là **bản prototype** của đồ án môn Design Thinking. Game chạy hoàn toàn trên trình duyệt, không có backend và không lưu dữ liệu.

<!-- Thêm ảnh chụp màn hình vào docs/screenshots/ rồi bỏ comment các dòng dưới
![Trang chủ](docs/screenshots/home.png)
![Đang chiến đấu](docs/screenshots/play.png)
![Bảng xếp hạng](docs/screenshots/leaderboard.png)
-->

## Chạy thử

Yêu cầu: **Node.js 20.9 trở lên**, máy có webcam, trình duyệt Chrome hoặc Edge.

```bash
npm install
npm run dev
```

Mở <http://localhost:3000> và cho phép trình duyệt truy cập camera. Camera chỉ hoạt động trên `localhost` hoặc HTTPS.

Lệnh khác:

| Lệnh | Tác dụng |
|---|---|
| `npm test` | Chạy bộ test Vitest (engine đếm rep, chống gian lận, dungeon, bảng xếp hạng, chế độ ngồi) |
| `npm run build` | Build bản production |

Model AI (`public/models/`) và WASM (`public/wasm/`) đã có sẵn trong repo, nên game chạy được cả khi không có mạng.

## Tính năng

**Lối chơi "Dungeon Run" (5–10 phút)**
- Mỗi lượt gặp 3–5 quái, quái cuối là boss với số rep gấp đôi.
- Trước khi chơi, game kiểm tra khung hình: đủ sáng, đứng đủ xa, thấy đủ phần thân cần thiết.
- Có **chế độ ngồi**, chỉ dùng các động tác làm được khi ngồi tại bàn, và **chế độ luyện tập tự do**.

**5 động tác (micro-workout)**

| Động tác | Quái | Cách tính rep |
|---|---|---|
| Nghiêng cổ | Đau Mỏi Vai Gáy | Giữ 2 giây |
| Vươn vai qua đầu | Cơn Buồn Ngủ | Giữ 2 giây |
| Nghiêng người | Thoái Hóa Cột Sống | Giữ 1,5 giây |
| Squat | Trì Trệ Lười Biếng | Xuống đủ sâu rồi đứng lên |
| Nâng gối | Bug Bất Tử | Nâng gối đủ cao |

**Lớp RPG**
- Sát thương = 30 × chất lượng động tác × thưởng combo (tối đa +50%). Rep có chất lượng ≥ 0,9 là **đòn chí mạng** (×1,5).
- XP, cấp độ, chỉ số STR/AGI/VIT/WIS tính từ số rep đã xác thực. Có mục tiêu phụ, kỹ năng mở theo cấp và trang bị trang trí.
- Giới hạn 600 XP mỗi lần mở trang để khuyến khích tập vừa sức.

**Bảng xếp hạng demo**
- 20 người chơi giả lập (được ghi rõ là dữ liệu demo). Điểm tuần tính từ XP đã xác thực.
- Nút **"Mô phỏng cuối tuần"** trao phần thưởng trang trí theo hạng.

## Chống gian lận

Không thể tấn công bằng cách bấm chuột: đòn đánh chỉ kích hoạt khi camera xác nhận động tác.

| Lớp | Kiểm tra |
|---|---|
| 0. Khung hình | Các khớp cần thiết phải rõ (độ tin cậy ≥ 0,6), nằm trong khung và đủ gần. Không đạt thì tạm dừng và huỷ rep đang làm dở |
| 1. Biên độ động tác | Phải đi đủ từ tư thế nghỉ tới tư thế đích. Động tác giữ phải giữ đủ thời gian. Sai tư thế thì bị trừ chất lượng |
| 2. Chuyển động hợp lý | Giới hạn thời gian mỗi rep, chặn chuyển động "dịch chuyển tức thời" và rung giật. Chất lượng phải ≥ 0,6 |
| 3. Phân tích cả lượt | Phát hiện video phát lặp, nhịp đều bất thường, người đứng yên, FPS quá thấp |
| 3b. Thử thách sống | 0–2 lần ngẫu nhiên mỗi lượt yêu cầu "Giơ tay trái/phải" trong 5 giây |
| 4. Kiểm tra cuối lượt | Xác thực lại mọi rep, tính lại XP. Kết quả là *verified*, *review* hoặc *rejected* |

## Quyền riêng tư

- Video xử lý ngay trong trình duyệt, **không gửi qua mạng**, không ghi hình.
- Không dùng localStorage, cookie hay cơ sở dữ liệu. Tải lại trang là xoá sạch dữ liệu.

## Giới hạn của prototype

- Vì chạy hoàn toàn phía client, game **không thể chống gian lận tuyệt đối**: người am hiểu vẫn có thể sửa bộ nhớ bằng DevTools. Mục tiêu là làm cho việc gian lận tốn công hơn việc tập thật. Sản phẩm thực tế cần máy chủ xác thực và lưu kết quả.
- Bảng xếp hạng dùng dữ liệu giả lập. Tiến trình không được lưu giữa các lần mở trang.
- Ngưỡng nhận diện mới được hiệu chỉnh trên số ít người thử.

## Công nghệ

Next.js (App Router) · React · TypeScript · Tailwind CSS · Zustand · `@mediapipe/tasks-vision` · Vitest

## Cấu trúc thư mục

```
app/            Trang: / (trang chủ), /play, /leaderboard, /calibrate (công cụ hiệu chỉnh, mặc định ẩn)
components/     Camera, khung xương, giao diện game, bảng xếp hạng
lib/pose-engine.ts   Luật động tác, đếm rep, chống gian lận, XP
lib/pose/       Nạp model, vòng lặp nhận diện, đếm rep, thử thách sống
lib/game/       Dungeon, store, bảng xếp hạng, trang bị, hiệu chỉnh
lib/i18n.ts     Toàn bộ chuỗi tiếng Việt
```

Công cụ hiệu chỉnh: đặt `CALIBRATION_MODE = true` trong `lib/game/calibration.ts` rồi mở `/calibrate`.
