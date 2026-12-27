# ENGINE.md — Luật Cứng Kiến Trúc & Hiệu Ứng Sprite (**Arcane Neon × Metal Slug Attack**)

Đây là tài liệu luật cứng bắt buộc đối với mọi lập trình viên / AI Agent (Codex, Antigravity, v.v.) khi sửa hoặc thêm hiệu ứng, chiêu thức, chi viện, biến thể lướt, tối thượng và boss trong dự án `neon-survivor`.

---

## 1. LUẬT CỨNG #1: CẤM HIỆU ỨNG CHIẾN ĐẤU BẰNG CODE (ZERO CODE-DRAWN COMBAT FX)

**Tuyệt đối KHÔNG ĐƯỢC dùng hình học code để vẽ bất kỳ hiệu ứng chiến đấu nào**, bao gồm:
- `ctx.arc`, `ctx.ellipse`, `ctx.lineTo`, `ctx.moveTo`, `ctx.fillRect` để vẽ:
  - Tia đạn, que laser, tia sét, vệt chớp lướt (`fxBolts`, `dashBlinkLine`).
  - Vòng tròn nổ, hố bom/hố thiên thạch bằng `createRadialGradient` hoặc vết nứt giả (`stamp()`).
  - Vòng tròn vùng tác dụng (`smokeWells`, `domain`, `groundPools`, `mortars`).
  - Ô vuông màu đánh dấu mục tiêu (`tactical marks`).
  - Hình chữ nhật vàng/đỏ thay thế xe tăng, trụ súng hoặc chi viện.

**Bắt buộc:** Mọi hiệu ứng, đạn, vệt lướt, khói, sét, băng, nổ, vòng khóa mục tiêu và dấu vết mặt đất phải dùng **PNG sprite gốc trích xuất từ Metal Slug Attack** (`imageSmoothingEnabled = false`).

**Ngoại lệ code duy nhất được phép:**
1. Bóng đổ silhouette / contact shadow tiếp đất đồng bộ ánh sáng `Sáng/Chiều/Đêm`.
2. Giao diện HUD, nút bấm, thanh tiến trình HTML/CSS.
3. Số sát thương nổi (damage numbers) và hạt bụi/mưa/tuyết môi trường 1–2 px.

---

## 2. BẢNG HƯỚNG GỐC SPRITE ĐÃ KIỂM CHỨNG BẰNG ẢNH (NATIVE FACING TABLE)

**Bắt buộc mở ảnh PNG gốc kiểm tra hướng mũi trước khi đặt `flipX`!** Tuyệt đối không đoán mò.

| Hướng gốc | Công thức `flipX` (`ctx.scale(flipX, 1)`) | Danh sách sprite đã xác nhận |
| --- | --- | --- |
| **PHẢI (`+1`)** | `facing < 0 ? -1 : 1` | `abigail`, `beatriz`, `yoshino`, `cleopatra`, `jin`, `veronica`, `veronica/rocket`, `shield_soldier`, `sv001` (xe tăng), `sv001/shell.png`, `slug_flyer`, `slug_flyer/missile`, `drill_slug`, `drill_slug/mega`, `pow_rumi`, `beatriz_cryo` |
| **TRÁI (`-1`)** | `facing > 0 ? -1 : 1` | `sarubia_x`, `coil_tank`, `mars_people`, `mini_ufo`, `hopper_mecha`, `mummy`, `di_cokka`, `di_cokka/shell`, `hunter_walker` |
| **Đối xứng (`0`)** | `1` (không lật) | `wall_drone`, `daimanji`, `invader_king` |

> Lưu ý: `sv001/cannon_3.png` quay sang trái trong ảnh phóng tia lửa? Khi kiểm tra bộ `sv001`:
> - `idle_0..5`, `move_0..7`, `vulcan_0..5` đều hướng mũi/nòng chính sang **PHẢI**.
> - `vulcan_0..5` mới là hoạt ảnh **bắn pháo chính giật nòng + chớp lửa đầu nòng**.
> - `cannon_0..7` là hoạt ảnh **tách/phóng phụ tùng & tia lửa (dùng cho Slug Attack / tự hủy)**.
> - `gun_0..5` là **ụ súng máy Vulcan quay**.

---

## 3. ÁNH XẠ HOẠT ẢNH NGUYÊN TÁC (AUTHENTIC MSA ANIMATION MAPPING)

Không được tráo đổi chuỗi frame giữa các hành động:

- **`sv001` (`assets/skills/sv001/`)**:
  - `idle_0..5`: đứng chờ.
  - `move_0..7`: lăn bánh xích.
  - `vulcan_0..5`: bắn pháo chính (giật nòng + lửa đầu nòng).
  - `gun_0..5`: nòng súng máy phụ.
  - `shell.png`: đạn pháo chính bay (xoay theo vector vận tốc).
  - `muzzle_0..4`: chớp đạn liên thanh Vulcan / phản đạn.
  - `cannon_0..7`: Slug Attack lao tới tự hủy / tóe tia lửa.
  - `pillar_0..7`: cột lửa nổ kinh điển Metal Slug khi bom/pháo chạm đất.
  - `boom_0..8`: khói nổ tan dần sau cột lửa (`boom_6.png` dùng làm vết khói bám sàn thay hố code).
- **`slug_flyer` (`assets/skills/slug_flyer/`)**:
  - `body_0..4`: máy bay bay thẳng hướng mũi.
  - `missile_0..1`: tên lửa thả từ bụng máy bay.
  - `blast_0..7`: vụ nổ mảnh văng của tên lửa.
- **`drill_slug` (`assets/skills/drill_slug/`)**:
  - `body_0..7`: thân xe khoan.
  - `mega_0..4`: mũi khoan khổng lồ lao tới.
  - `spark_0..4`: tia lửa khi khoan trúng mục tiêu.
  - `tip_0..5`: đầu mũi phụ.
- **`sarubia_x` (`assets/skills/sarubia_x/`)**:
  - `body_0..10`: thân pháo Sarubia.
  - `shell_0..5`: quả bom/đạn sắt lăn.
  - `smoke_0..7`: đám khói chiến trường (dùng cho Hố Khói, Trượt Xả, Vùng Napalm).
- **`coil_tank` (`assets/skills/coil_tank/`)**:
  - `body_0..7`: thân xe điện từ.
  - `charge_0..3`: tụ điện xanh trên nòng trước khi bắn.
  - `bolt_0..8`: cột sét thẳng đứng đánh xuống mục tiêu.
- **`beatriz_cryo` (`assets/skills/beatriz_cryo/`)**:
  - `idle_0..4`: đứng chờ.
  - `cast_0..5`: tung chiêu đóng băng.
  - `erupt_0..5`: cụm mây băng và gai băng mọc lên dưới chân địch.
- **`pow_rumi` (`assets/skills/pow_rumi/`)**:
  - `run_0..7`: chạy tiếp tế.
  - `salute_0..3`: chào quân đội.
  - `coin_0..4`: vật phẩm/xu tiếp tế bay vòng cung.
- **`wall_drone` (`assets/skills/wall_drone/`)**:
  - `body_0..6`: drone bay giữ vị trí.
  - `shield_0..2`: khiên cầu năng lượng chặn đạn thường.
- **`dash_fx` (`assets/skills/dash_fx/`)**:
  - `arc_0..7`: chớp điện (`Chớp Điện`, sét phản kích, chiêu cuối).
  - `trail_0..7`: vệt gió tốc độ xoay theo hướng lướt.
  - `gold_0..6`: tia lửa vàng (`Phản Đạn`, `Trượt Xả`, chặn đạn).
  - `crimson_0..6`: bùng nổ đỏ (`Dịch Chuyển`, dấu vết chém `claw`).
  - `lock_green.png` / `lock_red.png`: tâm ngắm khóa mục tiêu (dấu ấn chiến thuật, điểm rơi cối, biên Lãnh Địa).
- **`fx` (`assets/fx/`)**:
  - `burst.png`, `embers.png`, `flash.png`, `glint.png`, `sparks.png`, `start.png`: dùng cho xung kích hoạt `vfx.pulse`, hiệu ứng buff `Trượt Xả`, và dấu ấn `static_charge`.

---

## 4. LUẬT CỨNG #4: BỘ 3 ĐÒN NGUYÊN TÁC MSA (AUTHENTIC 3-ATTACK MOVESET LAW)

Mọi nhân vật (Hero) và đơn vị mới thêm về sau **BẮT BUỘC** bám sát hoạt ảnh và bộ chiêu thức nguyên tác của chính nhân vật đó trong Metal Slug Attack, gồm tối đa 3 dạng đòn:
1. **Đòn Cận Chiến (Close-Range Attack)**: kích hoạt khi địch áp sát cự ly gần (nếu nhân vật có đòn cận chiến trong MSA), dùng đúng sprite cận chiến gốc.
2. **Đòn Tầm Xa (Long-Range Attack)**: đòn đánh chủ lực tầm trung–xa, dùng đúng chuỗi frame & đạn/laser gốc.
3. **Chiêu Đặc Biệt / Tối Thượng (Special Attack)**: tái hiện đúng tư thế ra lệnh + tụ năng lượng + chiêu đặc biệt nguyên tác (tuyệt đối cấm bịa kiểu bắn tỏa 8 tia ngẫu nhiên ngắn ngủn 0.5s).

> Khi cần điều chỉnh sức mạnh/tốc độ cho hợp lối chơi roguelite, chỉ tinh chỉnh thông số cân bằng **sau khi giữ đúng hoạt ảnh và bản sắc nguyên tác**.

---

## 5. CÁC LUẬT CỨNG KẾ THỪA
1. **Tỷ lệ 1:1 MSA (`1:1 Pixel-Scale Law`)**:
   - Nhân vật / quái / Boss: `Abigail 1.32×`, `Mars People 1.35×`, `Mini-UFO 1.32×`, `Dai-Manji 1.32×`, `Invader King 1.18×`. Tuyệt đối không thu nhỏ Boss về `0.6×`.
   - Công trình vs Thùng phuy: Thùng phuy (`base_drum.png` 34×47, `drum_dented.png` 44×48) hiển thị cỡ `0.76×` (`~26×36 px`, ngang ngực Abigail `41×55 px`). Các công trình / pháo đài / tháp / cổng / trụ đá hiển thị đúng tỷ lệ lớn gấp **2.1×–5.3×** chiều cao thùng phuy (`77–192 px`); tuyệt đối không để thùng phuy to ngang tòa nhà.
   - Đồng bộ chủ đề map: vật cản từng bản đồ phải **100% khớp chủ đề** (không đặt cổng đá cổ `desert_gate` trên nền sắt thép của `Căn Cứ Đêm`).
2. **Classic Scripts**: chỉ dùng `window.Game.*`, tuyệt đối không dùng ES module (`import`/`export`).
3. **Không `shadowBlur`, không tạo `createRadialGradient` / `createLinearGradient` trong vòng lặp render 60 FPS**.
4. **Cân bằng & Chống bất tử**: khiên/xe tăng có số đòn/thời gian hữu hạn, đạn nặng/laser Boss không bị vật cản thấp hay lá chắn thường xóa bỏ.
5. **Kiểm chứng bắt buộc sau mỗi lần sửa hiệu ứng**:
   - `node --check` toàn bộ file `.js`/`.cjs`.
   - Chạy unit test (`weapons-skills`, `relics`, `boss-mechanics`, `cards-v2`, `cards`, `systems`, `graphics`).
   - Chụp ảnh Playwright ở đúng thời điểm tung chiêu / lướt / chi viện / tối thượng và **mở ảnh kiểm tra trực tiếp hướng mũi + sprite**.

## 6. Kiểm toán lớp hiển thị

- `src/render/backdrop.js` chỉ dựng bầu trời, vành hành tinh, sương và sàn phối cảnh của sảnh trên canvas phụ. Bộ đệm khóa theo kích thước, màn, ánh sáng và thời tiết. Không gọi lại các hàm tạo nền trong trận hoặc khi khóa còn nguyên.
- `src/sprites.js` giữ ellipse ở bóng tiếp đất. Vệt mưa, tuyết và bụi là hạt môi trường 1–2 px. Thanh máu là HUD. Joystick là HTML/CSS.
- Quái chỉ dùng tư thế nạp đòn. Tia Boss chỉ vẽ lúc kích hoạt. Tầm đánh và thời gian cảnh báo trong mô phỏng giữ nguyên.
- `drawLink` ghép từng đoạn PNG cho tia liên tục. `novas` dùng burst tối đa 148 px, quét đợt tối đa 104 px. `slamWaves` đặt tia lửa rời trên chu vi. Không dùng đường kính vùng sát thương làm kích thước của một tia lửa.

## Hoạt ảnh nhân vật và nguồn nền Căn Cứ Đêm

- Mốc tiếp xúc của mỗi đòn và thứ tự PNG nằm trong `Game.Data.Heroes.MOTION`. `WeaponSystem` dùng thời gian nạp của đòn thường, còn `Game.Sprites` chọn frame theo cùng thời gian. Khi đổi tốc độ đánh, thời gian nạp và hoạt ảnh cùng thay đổi.
- Abigail giữ bộ `assets/abigail`. Năm nhân vật còn lại dùng PNG gốc trong `assets/heroes/<id>/motion`, theo số của thư mục `_splits` (Beatriz dùng `beatrice`). Chỉ số bắt đầu từ 0. FPS, điểm neo và mốc va chạm được căn theo tư thế trong ảnh. Chưa có dữ liệu thời gian nguyên bản cho từng frame.
- Chạy `python tools/slice_base.py` với Pillow và tệp `Downloads/MSA Fusion v1-1.apk` để dựng lại `base_reactor.png` và `base_deck.png`. Nguồn là các atlas OI `stage_amadeus_3`, `stage_kikai`, `stage_kouji` và `stage_subway`.
- Khi thêm đòn đánh gây sát thương trễ, truyền mã chiêu, thẻ, chi viện hoặc cổ vật vào đối số `damageSource` của `damageEnemy`. Giữ mã đó trên đạn cho tới khi va chạm.
