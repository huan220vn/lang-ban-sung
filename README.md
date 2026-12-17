# Làng Bắn Súng 🎯

Game bắn súng 3D chạy trên trình duyệt, bối cảnh làng Việt: sân đình, mái cong, cây đa, ao sen. Chơi online cùng bạn bè, không cần server riêng.

## Cách chơi
- Một người bấm **Tạo phòng mới**, rồi bấm **Copy link mời** và gửi link cho bạn bè.
- Bạn bè mở link, nhập tên rồi bấm **Vào phòng**.
- Phím: `W A S D` để đi · chuột để ngắm · click để bắn · `R` nạp đạn · `Q`/`E` xoay góc nhìn · lăn chuột để zoom · `Enter` chat · `1`–`5` thả biểu cảm.
- Trên điện thoại: cần trái để đi, cần phải để ngắm (kéo mạnh là bắn).

## Đưa lên GitHub Pages
1. Tạo repo mới trên github.com, ví dụ `lang-ban-sung`, để chế độ **Public**.
2. Tải file `index.html` (và README này) lên repo, bằng nút **Add file → Upload files** hoặc bằng git:
   ```
   git init
   git add index.html README.md
   git commit -m "Lang Ban Sung"
   git branch -M main
   git remote add origin https://github.com/<ten-ban>/lang-ban-sung.git
   git push -u origin main
   ```
3. Vào repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch `main`, thư mục `/ (root)` → **Save**.
4. Khoảng 1 phút sau, game có ở `https://<ten-ban>.github.io/lang-ban-sung/`.

## Lưu ý
- Kết nối dùng WebRTC qua máy chủ PeerJS miễn phí: người tạo phòng làm “chủ phòng”, mọi người nối vào máy chủ phòng.
- **Chủ phòng tắt tab thì phòng đóng.** Chủ phòng nên để tab game ở trước, vì tab chạy nền bị trình duyệt làm chậm (bot đứng im).
- Một số mạng công ty hoặc trường học chặn P2P. Nếu không vào được phòng, thử mạng khác (4G).
- Phù hợp nhất cho khoảng 2–8 người một phòng.
