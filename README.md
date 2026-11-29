# Ancient Empires II — AI Studio

Dự án Vite, JavaScript, HTML và CSS. Không cần API key hay Gemini.

## Chạy

```sh
npm install
npm run dev
```

Build: `npm run build`. Kết quả ở `dist/`.

## Nội dung

Giữ bản game đã biên dịch từ https://ae2rm.nhiennn.workers.dev/, cùng hình ảnh, font, nhạc MIDI, dữ liệu chiến dịch và đấu tự do. Mã game ở `src/game.js` là mã minify của bản web, không phải mã nguồn phát triển gốc.

Lưu tiến trình trên trình duyệt của từng địa chỉ web; dữ liệu từ trang gốc không tự chuyển sang bản này. Nút P2P mở trang gốc; bản đóng gói không có máy chủ phòng online hoặc đăng nhập Google riêng. Giữ nguyên ghi công tác giả trong game.

## Prompt dùng với AI Studio

Mở dự án Vite có sẵn này và chạy bằng npm run dev. Giữ nguyên gameplay, đồ họa pixel, âm thanh, tiếng Việt và dữ liệu bản đồ. Không tạo game thay thế, không thêm Gemini hay yêu cầu API key. Khi chỉnh sửa, dùng mã hiện có trong src/game.js và tài nguyên public/.
