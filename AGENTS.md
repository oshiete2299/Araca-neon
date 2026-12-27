# AGENTS.md — Arcane Neon (v1.0 Complete Framework)

Khung gameplay & kiến trúc đã **HOÀN CHỈNH v1.0** với 26 hệ thống cốt lõi (Đội hình chi viện rút lui mờ dần, Thanh Nộ Ultimate + Dash + Né hoàn hảo, Thanh giáp Boss 2 pha, Trạng thái & Phản ứng nguyên tố, Quái có kỹ năng riêng, Tù binh POW, Thùng Tiếp Tế, Trụ Cổ Ngữ, Thương Nhân Bí Ẩn, Đồng đội thất lạc lúc nghỉ Wave, Set Bonus, Giao Ước Quỷ, Khóa thẻ cửa hàng, Pet Drone, Boss Rush, Thử Thách Ngày, Thời tiết 2.5D, Bách Khoa & Kỷ lục Top 5, Thông Thạo nhân vật, Quay Rương bằng Vàng, Cây nâng cấp 3 nhánh hoàn tiền 100%, Radar rìa màn hình, Ngắm sảnh toàn màn hình, Gamepad, Sandbox Dev Toolbar).

## Cấu trúc file (Classic Scripts — KHÔNG dùng ES module)
Thứ tự nạp theo `index.html` (từ trái sang phải, đường dẫn dưới `src/`, thêm đuôi `.js`).

- `data/constants` → `data/heroes` → `data/weapons` → `data/relics` → `data/cards` → `data/enemies` → `config`
- `systems` → `assets` → `data/audio` → `audio` → `save` → `render/backdrop` → `sprites` → `ui`
- `systems/spatial-grid` → `systems/projectiles` → `systems/boss-mechanics` → `systems/boss-ai` → `systems/autopilot`
- `systems/weapons` → `systems/relics` → `systems/cards` → `systems/card-effects` → `systems/ui-fx`
- `systems/vfx` → `ui/mission` → `ui/lobby` → `ui/modals` → `systems/waves` → `render/world` → `game`

`game.js` giữ trạng thái trận, đồng hồ, xử lý đầu vào và ghép các hệ thống. Bốn hàm khởi tạo nhận `session` (đọc/ghi giá trị hiện tại sau khi chơi lại), `services` (DOM, API và hệ thống ổn định). Không giữ tham chiếu mảng cũ sau khi khởi tạo đợt.

- `Game.Lobby` quản lý sảnh, ngăn bên, chọn đội hình, cài đặt và bách khoa.
- `Game.Modals` quản lý tạm dừng, chọn thẻ, giao dịch và tổng kết. `Game.Mission` sở hữu các chữ thông báo.
- `Game.Waves` sinh quái, chuyển đợt và quét vật phẩm.
- `Game.WorldRenderer` sắp xếp lớp vẽ và FX. `Game.Backdrop` tạo bộ đệm phông sảnh riêng khi đổi cảnh hoặc đổi kích thước.
- `Game.AudioMatrix` khai báo tên tệp SFX, thời gian chờ và âm lượng. Chỉ nạp âm thanh khi dùng.

## LUẬT CỨNG
1. **Nghiên cứu nguyên tác (Nhân vật & Boss)** trước khi gắn sprite mới — tuyệt đối không ghép asset bừa bãi.
2. **Tôn trọng gameplay gốc & Hệ thẻ `tags`** — không ép đạn súng cho nhân vật dùng laser/triệu hồi/quạt.
3. **Đồng bộ ánh sáng Sáng/Chiều/Đêm** — mọi bóng đổ đi theo `Game.Sprites.setLighting(cycle)` (đổi mỗi **3 Wave**).
4. **TUÂN THỦ `ENGINE.md` (LUẬT CỨNG — CẤM hiệu ứng chiến đấu bằng code):** Mọi hiệu ứng vũ khí, 5 biến thể lướt, 8 chi viện, 3 tối thượng, vụ nổ, khói, sét, băng, hố/vết mặt đất và tâm ngắm **PHẢI dùng PNG sprite gốc Metal Slug Attack** và tuân thủ đúng bảng hướng gốc sprite (`flipX`) trong [ENGINE.md](./ENGINE.md). Không được dùng `arc`/`ellipse`/`lineTo`/`fillRect` hay gradient làm hiệu ứng chiến đấu.
5. **Bộ 3 Đòn Nguyên Tác MSA & Tỷ Lệ Công Trình 1:1:** Mọi nhân vật phải bám sát đúng bộ đòn nguyên tác (Cận chiến / Tầm xa / Chiêu Đặc Biệt). Công trình phải lớn gấp **2.1×–5.3×** thùng phuy (`0.76×`) và vật cản từng map phải **100% đồng bộ chủ đề**.
6. **Chống icon AI slop** — ưu tiên chữ Tiếng Việt sạch, SVG nét mảnh hoặc PNG thật.
7. **Không popup chặn giữa trận** (lên cấp tích `#pendingCardBtn`, rương tự cộng + toast, hết Wave sóng quét sạch **không rớt đồ mới**, thu thập sạch đồ đã rơi rồi nghỉ tự do).
8. **Auto AI:** không vẽ vòng nét đứt, không kéo về `(0, 0)` trong trận thật, chỉ nhặt rương trong màn hình. Mũi tên HUD chỉ hiện khi bật “Hiển thị đường đi Auto” và Auto đang điều khiển.
9. **Không giới hạn số gói thẻ trong Shop**, giá gốc `80 + 30 × (đợt − 1)` Xu, mỗi gói tiếp theo trong cùng đợt nhân `1.25`, làm tròn khi hiển thị và thanh toán.

## Kiểm thử nhanh

Trong PowerShell, đặt `PLAYWRIGHT_CORE` và `CHROME_PATH` nếu máy dùng vị trí khác. Đặt `RESULTS` vào thư mục lưu ảnh kiểm thử.

```powershell
Get-ChildItem src,tests -Recurse -File -Include *.js,*.cjs | ForEach-Object { node --check $_.FullName; if ($LASTEXITCODE) { throw $_.Name } }
foreach ($name in 'systems','audio','weapons-skills','boss-mechanics','cards-v2','cards','relics','mission','graphics','bossrush','verify-stages','verify-overhaul','verify-sprite-fx','field') {
  node "tests/$name.cjs"
  if ($LASTEXITCODE) { throw $name }
}
node tests/balance-sim.cjs
```
