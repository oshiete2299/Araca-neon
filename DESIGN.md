# DESIGN.md — Khung Thiết Kế Chuẩn (**Arcane Neon × Metal Slug Attack**)

Đây là tài liệu gốc duy nhất cho toàn bộ nhân vật, thẻ bài, cổ vật, quái và boss (để thêm hàng chục unit từ kho `_splits` mà không phá cân bằng hay phải sửa lại code cũ).

## 1. Kiến trúc 3 tầng sức mạnh
1. **Tướng gốc (`src/data/heroes.js`)**: nền tảng cố định — 1 nhân vật = 1 bộ sprite thật + 1 nhánh Khí Tài chính + 1 chiêu đặc trưng + 1 tuyệt chiêu.
2. **Thẻ Khí Tài trong trận (`src/data/cards.js`, reset mỗi trận)**: chiếm **~65–75%** sức mạnh. Chia 4 nhánh màu cố định, đủ **2/3** kích hoạt buff nhẹ toàn đội, đủ **3/3** kích hoạt **Tiến hóa** (tối đa **2 nhánh `3/3` / trận**).
3. **Sảnh & Cổ Vật (`src/data/constants.js`, giữ mãi)**: chiếm **~25–35%** sức mạnh, 2 ô Cổ Vật + Cây nâng cấp.

## 2. Công thức sát thương & Trần cứng (Hard Caps)
- Công thức cộng dồn duy nhất: `ST thực = ST gốc × (1 + tổng % ST) × Chí mạng`
- `Game.CardSystem.clampPlayerStats()` trong `src/systems/cards.js` áp dụng `HARD_CAPS`. Tốc chạy, tốc xạ và xác suất chí mạng được kiểm tra lại sau khi tính hiệu ứng tạm thời.
  - `hasteMult` ≤ **1.80** (`+80%` tốc đánh / hồi chiêu)
  - `critChance` ≤ **0.75** (`75%`)
  - `critMult` ≤ **2.50** (`2.5×`)
  - `speedMult` ≤ **1.45** (`+45%` tốc chạy)
  - Số nhánh Khí Tài tiến hóa `3/3` / trận ≤ **2**

## 3. Hệ Khí Tài 4 nhánh *Metal Slug* & Tỷ lệ độ hiếm
- **Quy ước khung thẻ**: **Viền ngoài + nhãn trên cùng** = **Độ hiếm** (`Thường` xám, `Hiếm` xanh dương, `Sử Thi` tím, `Thần Thoại` đỏ hồng, `Huyền Thoại` vàng). **Khung thoi giữa + 3 ô kim cương `◆◇◇`** = **Nhánh Khí Tài**.
- **Tỷ lệ độ hiếm theo Đợt** (`RARITY_BY_WAVE`):
  - **Đợt 1–2**: Thường `70%` · Hiếm `23%` · Sử Thi `6%` · Thần Thoại `1%` · Huyền Thoại `0%`
  - **Đợt 3–4**: Thường `52%` · Hiếm `30%` · Sử Thi `13%` · Thần Thoại `4%` · Huyền Thoại `1%`
  - **Đợt 5+ / Vô tận**: Thường `36%` · Hiếm `32%` · Sử Thi `20%` · Thần Thoại `8%` · Huyền Thoại `4%`
  - **Giao Ước Quỷ**: khóa ở Đợt 1, mở từ Đợt 2+ (`12%`). **Thẻ Độc quyền tướng**: mở từ Đợt 2+ / cấp 3+ (`15%`).

| Nhánh | Màu | Bộ 2 ô (`◆◆◇`) | Bộ 3 ô (`◆◆◆`, Tiến hóa) |
| --- | --- | --- | --- |
| `laser` (Laser) | `#22d3ee` | `+18%` ST & `+10%` tầm | **Siêu Laser:** tia rộng & xuyên mạnh hơn |
| `bomb` (Bom / Hỏa lực) | `#fb923c` | `+18%` tầm nổ, thả bom mỗi 5 giây | **Mưa Pháo** gây nổ sau mỗi 6 mạng |
| `haste` (Tốc xạ) | `#facc15` | `+12%` tốc đánh & `+8%` crit | **Overclock:** dồn nhịp bắn + đẩy lùi nhẹ |
| `support` (Hỗ trợ) | `#34d399` | `+25` máu tối đa & `+10%` chạy | **Tiếp tế:** tăng rơi `heal` & `+25% Xu` |

### Rút và chọn thẻ

- Kho có 32 thẻ Khí Tài, 8 thẻ mỗi nhánh. Mỗi thẻ Khí Tài chỉ nhận một lần trong trận. Mỗi lần chọn thẻ thuộc nhánh hoặc nâng chiêu đặc trưng bằng thẻ được tính một điểm. Nâng chiêu trực tiếp từ rương hay cửa hàng chỉ tăng cấp chiêu.
- Mỗi lượt rút ba lá khác nhau. Trọng số mỗi lá tăng gấp đôi khi nhánh đã có 1/3 và gấp ba khi nhánh có 2/3 và còn chỗ tiến hóa. Khi đã có hai nhánh tiến hóa, các nhánh còn lại vẫn nhận thưởng 2/3.
- Bảy Giao Ước Quỷ dùng chung một lần xét xác suất cho mỗi lượt rút. Ba giao ước mới gồm Kính Rạn, Cuồng Nộ và Thuốc Nổ Đen. Mỗi giao ước mới chỉ nhận một lần. Bốn giao ước cũ vẫn cộng dồn theo trần chỉ số.
- `1`, `2`, `3` chọn theo thứ tự hiển thị. `R` dùng cùng quy tắc với nút đổi thẻ. Lượt miễn phí được dùng trước, sau đó nút hiển thị giá Xu. Khi còn dưới ba lựa chọn trong kho, vật phẩm tiếp tế bổ sung vào nhóm rút.

### Cộng Hưởng Kép

Khi nhánh thứ hai tiến hóa, cặp dưới đây tự kích hoạt, bất kể thứ tự chọn. Chip trên HUD hiển thị tên và hai biểu tượng nhánh. Một loạt gồm cả bốn tia vệ tinh. Thẻ Phát Thứ Năm đếm từng tia chính, kể cả khi một tia xuyên nhiều mục tiêu.

| Hai nhánh | Chip | Hiệu ứng |
| --- | --- | --- |
| Laser + Bom | Tia Kích Nổ | Mỗi loạt trúng đích gây thêm 54 sát thương lan quanh mục tiêu đầu tiên. |
| Laser + Tốc xạ | Song Quang | Mỗi hai loạt bắn thêm hai tia, mỗi tia gây 80% sát thương. |
| Laser + Hỗ trợ | Quang Hồi | Hồi 3 máu mỗi loạt trúng đích. |
| Bom + Tốc xạ | Pháo Đôi | Mỗi hai loạt gọi hai đợt pháo, mỗi đợt gây 40 sát thương. |
| Bom + Hỗ trợ | Giáp Phản Lực | Bom trúng địch cấp khiên chặn một đòn. Hồi sau 8 giây, không cộng dồn khiên. |
| Tốc xạ + Hỗ trợ | Tiếp Sức | Mỗi 5 giây hút toàn bộ ngọc, Xu và nhận 12 Nộ. |

`src/data/cards.js` định nghĩa thẻ, sprite và hệ số. `src/systems/cards.js` quản lý lượt rút, tiến hóa và trạng thái trận. `src/systems/card-effects.js` xử lý sự kiện chiến đấu và tính thời gian theo đồng hồ trận. Hiệu ứng đang chờ kết thúc khi chuyển đợt. Chạy `node tests/cards.cjs` để kiểm tra kho thẻ và hiệu ứng. Dùng `node tests/bossrush.cjs build paced-cards` để đo tải khi có Pháo Đôi.

## 4. Luật Tỷ Lệ Gốc *Metal Slug Attack* (1:1 Pixel-Scale Law)
- Chuẩn gốc: `Abigail` (`31×42 px`) vẽ ở `scale = 1.32×`.
- Quái thường (`Mars People` `1.35×`, `Mini-UFO` `1.32×`) và **Boss khổng lồ** (`Dai-Manji` `1.32×`, `Invader King` `1.18×`) PHẢI giữ đúng tỷ lệ pixel gốc so với `Abigail` (`1.15×–1.35×`, **tuyệt đối không thu nhỏ Boss xuống `0.6×`**).
- **Công trình vs Thùng phuy:** Thùng phuy vẽ ở `0.76×` (`~26×36 px`), công trình/pháo đài/tháp/cổng lớn gấp **2.1×–5.3×** thùng phuy (`77–192 px`) và phải **100% đồng bộ chủ đề map**.
- **Luật chọn sprite Boss**: KHÔNG chọn Boss bị cắt phẳng mép trên/dưới kiểu dính trần/sàn (như `Fake Rootmars`) cho đấu trường mở top-down.

## 5. Mốc cân bằng chuẩn (đo bằng `arena.cjs`, cấp 1 chưa nâng cấp, mức *Trung bình*)
- **Mars People:** hạ trong `1–2` phát laser.
- **Mini-UFO:** hạ trong `2–3` phát laser.
- **Dai-Manji / Invader King (Boss):** hạ trong **`18–35` giây** (cả 2 đều có **5 Spellcard Touhou** riêng biệt).
- **Nhịp đợt:** Máu quái tăng `×1.32/đợt`, sát thương quái tăng `+14%/đợt`.

## 6. Quy trình thêm Tướng / Quái / Boss mới từ `_splits`
1. Copy bộ sprite + CSV gốc vào `assets/heroes/<id>/` hoặc `assets/enemies/<id>/`.
2. Khai báo đường dẫn & origin trong `src/assets.js`.
3. Thêm 1 entry vào `src/data/heroes.js` hoặc `src/data/enemies.js` (theo đúng tỷ lệ 1:1 ở mục 4 & KPI ở mục 5).
4. Thêm ô ảnh vào lưới Bách khoa & kiểm thử bằng Playwright (`arena.cjs` + screenshot).

## 7. Luật cứng hiệu ứng, bộ 3 đòn & hướng gốc sprite
Xem [ENGINE.md](./ENGINE.md) — nghiêm cấm hiệu ứng chiến đấu vẽ bằng code (`arc`/`ellipse`/`lineTo`/`fillRect`/hố gradient). Mọi nhân vật phải tuân thủ **Luật Cứng #4 (Bộ 3 Đòn Nguyên Tác MSA: Cận chiến / Tầm xa / Chiêu Đặc Biệt)**. Toàn bộ 5 biến thể lướt, 8 chi viện, 3 tối thượng, đạn, nổ và dấu vết mặt đất bắt buộc dùng PNG sprite thật từ kho MSA với `flipX` khớp bảng hướng gốc đã kiểm chứng.
