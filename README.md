# Kacha Haus — จอในร้าน

กราฟิกตัวอักษรเคลื่อนไหวสำหรับจอ MagicPlayer ในร้าน Kacha Haus · React + Vite + GSAP + Three.js

**ลิงก์จอ:** https://xkaebii.github.io/kacha-haus-screen/ (ใส่ในแอพ LedArt → Web Page · **ปิด Refresh**)

## เมนู (จอแนวนอน 1920×1080)
**https://xkaebii.github.io/kacha-haus-screen/menu/** · หน้าเดี่ยวใน `public/menu/index.html` (ไม่ผ่าน build ของ React)
- **หน้าเดียวเห็นทุกเมนู ทำตามป้ายเมนูอ้างอิงที่เจ้าของร้านเลือก** (2026-12-02, รูปอ้างอิงอยู่ที่ `refs/menu-board/` ใน repo หลัก — ใช้รูป `…auntea-jenny-closeup.jpg` ที่ชัดกว่าเป็นหลัก) — พื้นขาว **ตัวหนังสือและราคาสีเข้ม น้ำหนักกลาง สีส้มเหลือเฉพาะจุด "แนะนำ"** · หัวข้อ ("ชาจีน 6 ชนิด", หัวรายการ) มีเส้นบางใต้หัวข้อ
  - ซ้ายบน: **ภาพใหญ่ = ฉากสตูดิโอไมโครซีเมนต์สองสี ไม่มีแก้ว (`img/b/hero-cement.jpg`) + แก้ว 3 ใบและเงาเป็น `<img>` แยกชั้นในหน้า ยืนบนแท่น 3 แท่นในรูป** (`img/cup-s2.png`, `img/b/shadow.png` — ตำแหน่ง/ขนาดแก้ที่ตัวแปร `HERO`: `[กึ่งกลาง x, y ของก้นแก้ว, กว้าง]` หน่วย px ในรูป 470×452) · เงาแก้วเป็นรูปแยก ไม่ได้อบในพื้นหลัง → ย้ายแก้วได้เลย (ให้ก้นแก้วอยู่บนหน้าแท่น) · ใต้รูป: แถบแนวตั้งจากฉากเดียวกัน (`img/b/strip-cement.jpg`)
  - **ภาพใหญ่ + แถบแนวตั้ง = คอนเซปไมโครซีเมนต์** (เจ้าของร้าน 2026-12-03: "เอาคอนเซปเป็น ไมโครซีเมนต์ดีกว่า") — ฉากสตูดิโอไมโครซีเมนต์ฉาบมือ ลุคเดียวกับรูป POS ของร้าน สองสี **ผนัง terracotta × พื้นและแท่นสีคราม** (คู่สี Claude เลือก ยังไม่ได้ยืนยัน) กิ่งชา ใบชาคั่ว หิน · รูปเจนเองทั้งหมด (Nano Banana Pro ตามสัดส่วนช่อง) ไม่มีคน/มือ
  - ขวาบน: การ์ด 2 แถว = ชา 6 ชนิด + ชาองุ่นปั่น (การ์ดกว้าง 2 ช่อง) — **ไม่มีกาดิเนียแล้ว** (เจ้าของร้าน 2026-12-03) · **การ์ดแบบ D (เจ้าของร้าน 2026-12-03: "ลองแบบ D")** = การ์ดเต็มใบมุมโค้ง 4 มุม สีตามชา + **คำอังกฤษ Higed ตัวยักษ์สีอ่อนอยู่หลังแก้ว เลื่อนวนไปทางซ้ายช้าๆ** (เจ้าของร้าน 2026-12-03: "ลองให้ตัวอักษรใหญ่ๆในการ์ดมัน loop เคลื่อนที่หน่อย") — 3 ชั้น: `img/b/t-ID.jpg` แผ่นสี · `img/b/w-ID.png` แถบคำซ้ำ ขยับด้วย transform ในกล่อง overflow:hidden · `img/b/o-ID.png` แผ่นปิดนิ่ง (ทำให้ตัวอักษรจางใต้ชื่อ/ราคา + สีขาวนอกมุมโค้ง) · ความเร็วแก้ที่ `WORD_SPEED` · **แก้วตัดพื้นหลัง + เงา ยืนด้านขวา** (`img/cup-s2.png` ไฟล์เดียวใช้ทุกใบ, `img/b/shadow.png`) · **ของประจำชา 3 ชิ้น อยู่หน้า/หลังแก้ว ยื่นทะลุขอบการ์ดได้** (`img/b/e2-ID-a/b/c.png` รูปถ่ายจาก Nano Banana Pro ตัดพื้นหลัง เงาอบในไฟล์) · ด้านซ้ายตัวขาว: ชื่อไทย ชื่ออังกฤษ badge ราคาแถวเดียว (ป้ายเล็ก + ตัวเลข ไม่ใส่ ฿) · **ไม่มี stamp ที่มุมการ์ด มีแค่ badge "แนะนำ" สีส้มบนการ์ดที่ตั้ง `rec: 1`** (ตอนนี้ = ต้าหงเผา กับ มะลิ)
  - ล่าง: รายการตัวหนังสือ ไม่มีเส้นคั่นแถว — **"เมนูชา" ชาทั้ง 6 รวมรายการเดียว เรียง 2 คอลัมน์** (ไม่แยกอู่หลง/ชาเขียว, ชื่อ + คำอธิบายบรรทัดเล็กใต้ชื่อ, ราคา 2 คอลัมน์ ชาใส / ชานม สีเข้มทั้งคู่ มีป้ายคอลัมน์ตัวเล็กใต้เส้น · เมนู `rec: 1` มีป้ายส้มเล็ก "แนะนำ" หลังชื่อ) · ขวา: **ชาปั่น** (หมวดแยก) + **ระดับความหวาน** (ป้ายเม็ดยาขอบเส้น 3 อัน: **น้อย** (ป้ายเล็ก กรุงเทพ) · **ปกติ** · **มาก** (ป้ายเล็ก ชลบุรี) — เจ้าของร้าน 2026-12-03, แก้ที่ `SWEET`) · เส้นบาง + บรรทัดหมายเหตุขึ้นต้นด้วย * ล่างสุด · **wordmark ตัวเล็กที่มุมขวาล่าง**
- ชื่อ ราคา ป้าย แก้ที่ตัวแปร `TEAS` / `GRAPE` / `BLENDED` / `CLEAR` / `MILK` / `SWEET` ในไฟล์ (`rec: 1` = ติด badge "แนะนำ" · `fs` = ขนาดชื่อไทยถ้าชื่อยาว · `ens` = ขนาดชื่ออังกฤษถ้ายาว · `id` = เลขไฟล์รูปของเครื่องดื่ม (06 = กาดิเนีย ไม่ใช้) · `u` / `n` = ความกว้าง 1 รอบคำ (px) และจำนวนรอบในแถบคำ `w-ID.png` · `wide: 1` = การ์ดกว้าง 2 ช่อง · `fl` = ของรอบแก้ว: `[ตัวอักษรไฟล์, left, top, กว้างของรูปรวมขอบเงา, 1 = อยู่หน้าแก้ว / 0 = หลังแก้ว]` หน่วย px ในการ์ด 317×194) · เปลี่ยนสีการ์ด/คำตัวยักษ์ต้องรัน `build-tiles-loop.sh` ใน repo หลักใหม่ (ได้ `t-`, `w-`, `o-` ครบชุด) แล้วแก้ `u` / `n` ให้ตรง
- **มุมโค้งอบอยู่ในไฟล์ JPG** (มุมเป็นสีขาวเท่าพื้น) ไม่ได้ใช้ CSS ตัดมุม → เครื่องเล่นอ่อนไม่ต้องทำ mask · ถ้าเปลี่ยนสีพื้นหน้าเว็บต้องทำรูปใหม่
- **การ์ดชาองุ่นปั่น** ใช้รูปแก้ว 22oz เดี่ยวของร้าน ตัดพื้นหลังแล้ว (`img/b/grape-solo.png`, ต้นฉบับ `digital/menu-photos/layers-board/grape-cup-solo.png` ใน repo หลัก) · รูปแก้วในมือจากโปสเตอร์องุ่น (`img/b/grape-cup.png`) เหลือใช้แค่ใน `stamp.html`
- สะกด **อู่หลง** (มีไม้เอก) ทุกที่
- ป้ายอ้างอิงมี QR ที่มุมขวาล่าง — ของเรายังไม่มีลิงก์ให้สแกน จึงไม่มี QR
- ขยับ: เปิดมารูป การ์ด แถว เลื่อนขึ้นไล่กัน · **แก้ว 3 ใบในภาพใหญ่ลอยขึ้นทีละใบ (26px, expo.out 1.7 วิ ห่างกัน 0.16 วิ) แล้วนิ่ง** · ของรอบแก้วค่อยๆ ปรากฏหลังการ์ด (opacity + scale 0.8 → 1, expo.out 1.4 วิ) แล้วขยับขึ้นลง + เอียงช้าๆ ตลอดเวลา (sine, คนละจังหวะ, ชิ้นหน้าแก้วขยับมากกว่าชิ้นหลังแก้ว สูงสุด ~7px / ~4.5°) · **นอกนั้นนิ่งหมด: แก้วไม่ขยาย ไม่เลื่อน และไม่มีกล่องสีส้มไล่สว่างทีละแถวในรายการราคา** (ผู้ใช้สั่งเอาออกทั้งสองอย่าง 2026-12-02)
- จอแนวตั้งได้เลย์เอาต์ 1080×1920 อัตโนมัติ
- ตัวเลือก: `?calm=1` ของข้างแก้วไม่ลอย (ถ้าเครื่องเล่นกระตุก — ของลอย 24 ชิ้นเป็น PNG เล็กๆ ขยับแค่ transform) · `?at=7` กระโดดไปวินาทีที่ 7 (ไว้ถ่ายภาพหน้าจอ)
- ขยับแค่ transform/opacity · `?calm=1` = ของรอบแก้วไม่ลอย คำตัวยักษ์หยุดนิ่ง (สำหรับเครื่องเล่นที่กระตุก) · ตัวหนังสือใช้ Anuphan (SIL OFL, `public/menu/fonts/`)
- วิธีทำรูป + prompt: `docs/higgsfield-menu-photos.md` v34 (ภาพใหญ่ + แถบ ไมโครซีเมนต์ · คำเลื่อนวน) · v31 (การ์ดแบบ D + ของรอบแก้ว) · v27 (แก้ว) ใน repo หลัก · ทำของรอบแก้วใหม่: `digital/menu-photos/layers-board/build-elements-v2.sh` · แผ่นการ์ด + แถบคำ: `digital/menu-photos/layers-board/build-tiles-loop.sh` · ภาพใหญ่/แถบ: ท้ายไฟล์ `compose-board.sh`
- รุ่นก่อน: `menu/court.html` (ชา 7 ตัวมีกาดิเนีย คำตัวยักษ์นิ่ง ภาพใหญ่/แถบธีมเทนนิส ม่วง × เขียวมะนาว) · `menu/haus.html` (ภาพใหญ่/แถบเป็นฉาก "บ้านชา" ครามอมม่วง × ขาวอมม่วง) · `menu/paint.html` (การ์ดรูปตัดครึ่ง พื้นหลังภาพเขียน ของลอยชุดเก่า ภาพใหญ่/แถบเป็นภาพเขียน) · `menu/photo.html` (พื้นหลังเป็นรูปถ่ายวัตถุดิบ แก้ว 3 ใบอบอยู่ในรูปกลุ่ม) · `menu/orange.html` (ราคาตัวเอียงสีส้ม ป้ายเม็ดยาส้ม ชื่อตัวหนา) · `menu/stamp.html` (ป้ายกลมที่มุมการ์ด รายการแยกชาอู่หลง/ชาเขียว wordmark ตัวใหญ่ แก้วองุ่นในมือ) · `menu/float.html` (แก้วขยายวนทีละใบ การ์ดองุ่นเป็นพวงองุ่น) · `menu/banner.html` (แถบสีมุมโค้งทั้ง 4 มุม แก้วเดิม ไม่มีของลอย) · `menu/cards.html` (การ์ดเต็มใบ แก้วอยู่ในการ์ด) · `menu/list.html` (การ์ดเหลี่ยม + ตาราง 2 คอลัมน์ราคา) · `menu/grid.html` (ตาราง 5 × 4 เมนูละช่อง) · `menu/lineup.html` (7 ช่องแนวตั้ง พื้นกรมท่า) · `menu/cycle.html` (ทีละชา)

## ฉาก (scene)
| type | ฉาก | จุดหักมุม |
|---|---|---|
| `led` | ป้าย LED เดิม: คำเฉียงวิ่งสวนกัน + โลโก้กลาง | – |
| `video` | **วิดีโอ** เล่นไฟล์ MP4 วนเต็มจอ (เบาที่สุด) · ใช้กับลุคที่หนักเกินจะเล่นสดบนเครื่องเล่น เช่น Portal ที่เรนเดอร์ไว้ใน `public/videos/` | `video.src`, `video.fit` · ในเพลย์ลิสต์ใส่ `{ "type": "video", "src": "videos/x.mp4", "seconds": 8 }` ได้ |
| `portal` | **Portal Title** (HyperFrames block): ตัวอักษร 3D เส้นโครงทะลุประตูที่ระเบิดออก แล้วตัวอักษรสลับเป็นอีกประโยค มีกลิตช์ตอนลง · 8 วิ วนซ้ำ | `blocks.portal.title` (≤18), `replacementPhrase`, `subtitle`, `accent` |
| `glass` | **Glass Shards** (HyperFrames block): เศษกระจก 3D บินฝ่าหมอกมาประกอบเป็นคำ แล้วบินผ่านกล้องออก · 12 วิ | `blocks.glass.headline` (≤40) |
| `hyper` | **Hyper** สไตล์คลิปโชว์จอ LED: คำกระแทกทีละคำ (คำ `*` เป็นสีเน้น) → คำถูกเหวี่ยง ตบ หมุน 3 แกน → หัวข้อกระแทกพร้อมสั่น 3 เฟรม → ตัวอักษรแตกแล้วรวม → โลโก้ + วงแหวน · เบลอตามความเร็ว (พอร์ตจาก HyperFrames ด้านล่าง) | ตั้งค่า `hyper.slamA`, `shutter`, `headline`, `explode`, `slamB`, `accent` |
| `ramp` | **Speed Ramp** (GSAP ล้วน) คำพุ่งเข้าเร็วมาก ผ่อนจนเกือบหยุดให้อ่าน แล้วพุ่งออก (ความเร็วรูปตัว U) เบลอและยืดตามความเร็ว · สลับทิศ ขวา/ซ้าย/ล่าง/ซูมทะลุ · จบด้วยโลโก้ | ตั้งค่า `ramp.words`, `ramp.font`, `ramp.drift` |
| `type` | **Type (GSAP ล้วน)** คำใหญ่ทีละคำ แต่ละคำเข้าด้วยท่าต่างกัน 15 ท่า ทุก 4 คำมีกำแพงคำหมุน −90° (พอร์ตจาก Codrops ด้านล่าง) | – |
| `kinetic` | **Kinetic 3D** (พอร์ตจาก Codrops ด้านล่าง) 4 รูปทรงบนวงกลม หมุนต่อกัน · `endless` ปมคำ · `swirl` ลูกบอลคำ · `twisted` แท่งคำบิด · `relax` ผืนคำเป็นคลื่น (เลือกเดี่ยวได้) | – |
| `stretch` | **Stretch Stack** คำเต็มความกว้างซ้อนกัน คำหนึ่งยืดเต็มจอทีละคำ | ทั้งกองพับเข้ากลางจอ โลโก้หยดน้ำบานออกมา |
| `tunnel` | **Tunnel Dive** (Three.js) ดิ่งในอุโมงค์ที่ผนังเป็นคำ เร่ง-ผ่อนเป็นจังหวะ | ผนังหายไป โลโก้ลอยขึ้นมาจากความลึก |
| `beat` | **One Line, One Beat** "IF I WERE YOU I WOULD DRINK MYSELF TOO" ทีละท่อนเต็มจอ | "TOO" ค่อยๆ ถูกเติมเหมือนนมไหลขึ้น แล้วกลายเป็นโลโก้ |
| `windows` | **Letters as Windows** KACHA / HAUS ตัวยักษ์เป็นหน้าต่าง มองทะลุเห็นป้าย LED วิ่ง | ตัวอักษรหุบ หน้าต่างกลายเป็นหยดน้ำ แล้วเติมเป็นโลโก้ |

การเคลื่อนไหวทั้งหมด: ease-out ยาว (expo / quart) ไม่เด้ง ไม่ overshoot ไม่แฟลช

## หน้า control (แก้จอแบบ live)
**https://xkaebii.github.io/kacha-haus-screen/control.html** · เข้าด้วยบัญชี Google ของร้าน (`kachahaus@gmail.com`) · แก้แล้วจอเปลี่ยนในไม่กี่วินาที
- เลือกเพลย์ลิสต์ / ฉากเดียว / รูป / จอดำ · เปิดปิดฉาก ตั้งเวลา เรียงลำดับ · สี · คำของทุกฉาก · ป้าย LED (มุม ขนาด ความเร็ว โลโก้)
- ค่าเก็บใน Firebase Realtime Database โปรเจค `kacha-haus-screen` (บัญชีร้าน, แพลนฟรี Spark, Singapore) ที่ `screen/config`
- กฎฐานข้อมูล: ใครก็อ่าน `screen` ได้ (จอต้องอ่าน) · เขียนได้เฉพาะบัญชีร้านที่ยืนยันอีเมลแล้ว · จะเพิ่มคนแก้ได้ ต้องแก้ Rules ใน Firebase console
- ถ้ามีค่าใน Firebase จอใช้ค่านั้น · ถ้าไม่มี (หรือเชื่อมไม่ได้ตั้งแต่ต้น) ใช้ `public/config.json` · ปุ่ม "รีเซ็ตเป็นค่าเริ่มต้น" = โหลดจาก `config.json`
- ทดสอบหน้า control ในเครื่องโดยไม่ล็อกอิน: `npm run dev` แล้วเปิด `/control.html?demo` (ไม่บันทึกจริง)

## เปลี่ยนสิ่งที่ขึ้นจอผ่านไฟล์ (ค่าเริ่มต้น)
แก้ `public/config.json` แล้ว commit (มือถือ: แอพ GitHub → repo นี้ → public/config.json → ✏️) · GitHub Actions build + deploy ~1–2 นาที แล้วจอเปลี่ยนเองภายใน 1 นาที (ไม่ต้อง refresh)

- `mode`: `playlist` วนตาม `scenes` · หรือชื่อฉากเดียว (`led`, `stretch`, `tunnel`, `beat`, `windows`) · `image` รูปเต็มจอ (`image` = ลิงก์รูป, `fit` = `cover`/`contain`) · `black` จอดำ
- `scenes`: `[{ "type": "stretch", "seconds": 16.5 }, …]` ลำดับและเวลาต่อฉาก (เวลาเท่ากับหนึ่งรอบพอดีจะจบที่โลโก้)
- `rows`: คำของป้าย LED (ใช้ใน `led`, `tunnel`, `windows`) · หนึ่งบรรทัด = หนึ่งแถว · `*` หน้าคำ = ตัวทึบ
- `stretch.words`, `beat.lines` (ใช้ `/` แบ่งแถวในท่อนเดียว), `windows.words` เปลี่ยนคำของแต่ละฉากได้
- `bg` / `fg` สีพื้น / ตัวอักษร · `angle`, `size`, `speed` ของป้าย LED · `logo`, `logoX`, `logoY`, `logoSize` โลโก้ในป้าย LED
- `logoStyle`: `solid` โลโก้ทึบ · `glass` = **liquid glass** (กระจกขุ่น: คำที่วิ่งข้างหลังหักเหผ่านหยดน้ำแบบเลนส์ เบลอ + ขาวนวล + ขอบกระจก ไม่มีแสงกวาด) · ตัวหนังสือวิ่งเป็น CSS animation (เบาสุด)
- `guides`: `true` = เส้นกลางจอ + ขอบ + ขนาดที่เบราว์เซอร์เห็น
- เพิ่ม `version` ทุกครั้งที่แก้ · ต่อท้ายลิงก์ `?debug=1` เห็นฉาก/เวอร์ชันมุมขวาล่าง · ทดสอบฉากเดียว: `?scene=tunnel`

## พัฒนา
```
npm install
npm run dev        # http://localhost:5173  (?scene=…)
npm run build      # dist/ + build.json
```
- push เข้า `main` = deploy อัตโนมัติ (`.github/workflows/deploy.yml`)
- หน้าเว็บเช็ก `build.json` ทุก 1 นาที ถ้ามีเวอร์ชันใหม่จะจางออกแล้วโหลดใหม่เอง · รีโหลดนุ่มๆ ทุก 6 ชม. · เน็ตหลุดโชว์ของเดิมต่อ
- ฉากอยู่ใน `src/scenes/` · สี/ฟอนต์/โลโก้/ease ใน `src/lib/brand.js`
- ฟอนต์ Higed © arijuanda (All Rights Reserved) — ยังต้องเช็กไลเซนส์การใช้งาน

## ฟอนต์
ทุกฉากใช้ **Higed** (ฟอนต์ร้าน) เป็นค่าเริ่มต้น · ฉาก Type / Speed Ramp / Kinetic 3D สลับกลับเป็นฟอนต์ต้นฉบับได้ในหน้า control

## เครดิต
- ฉาก `kinetic` / `endless` / `swirl` / `twisted` / `relax` พอร์ตจาก **Kinetic Typography with Three.js** โดย Mario Carrillo (marioecg) สำหรับ Codrops (2020) — https://tympanus.net/codrops/2020/06/02/kinetic-typography-with-three-js/ · https://github.com/marioecg/codrops-kinetic-typo · MIT License, Copyright (c) 2009 - 2020 Codrops
- ฟอนต์ต้นฉบับของฉากนี้: Orbitron, Montserrat Alternates, Archivo Black, Open Sans (SIL Open Font License ผ่าน @fontsource)
- ตั้งค่าใน config: `kinetic.words` (4 คำ), `kinetic.palette` (`original` / `brand`), `kinetic.font` (`original` / `higed`), `kinetic.hold` (วินาทีที่ค้างแต่ละรูปทรง)
- ฉาก `type` พอร์ตจาก Codrops **On-Scroll Typography Animations** (https://github.com/codrops/OnScrollTypographyAnimations) และ **Kinetic Type Page Transition** (https://github.com/codrops/KineticTypePageTransition) · MIT License, Copyright (c) Codrops · ต้นฉบับขยับตามการเลื่อนหน้า ที่นี่เล่นตามเวลา · ตั้งค่า `type.words`, `type.font` (`archivo` / `higed`), `type.hold`
- ฉาก `hyper` พอร์ตจาก **HyperFrames** โดย HeyGen (https://github.com/heygen-com/hyperframes) · Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0) · ใช้คอมโพเนนต์ caption-kinetic-slam, shutter-slam, headline-slam, char-slam-explode, logo-sting · สิ่งที่เปลี่ยน: คำ/โลโก้ของร้าน, จัดสำหรับจอแนวตั้ง, เบลอคิดจากความเร็วจริงแทนการเรนเดอร์ shutter, ตัดแฟลชขาว 1 เฟรมของ logo-sting ออก
- ฉาก `portal` / `glass` = HyperFrames blocks **wireframe-portal-title** และ **glass-shard-title** (Apache License 2.0) เก็บไว้ทั้งไฟล์ใน `public/blocks/` · สิ่งที่เปลี่ยน: เพิ่ม shim อ่านตัวแปรจาก URL, เล่นวนเอง (portal), เปลี่ยนคำ kicker เป็น KACHA HAUS PRESENTS, **ฟอนต์ Geist ทั้งหมดเปลี่ยนเป็น Higed** (รวมตัวอักษร 3D ของ portal), ทำ `portrait.html` (ตัวอักษร portal ใหญ่ขึ้น, กลุ่มกระจก glass ขยาย 2.1 เท่า) (และ `glass-main-portrait.js`) ที่สลับเฟรมเป็น 1080×1920 · ใช้ Three.js / GSAP / clipper-lib / d3-delaunay จาก jsDelivr · ฟอนต์ Geist และ Cormorant Garamond (SIL OFL, ไฟล์ไลเซนส์อยู่ใน assets/fonts) · Three.js MIT (assets/Three-LICENSE.txt)
- วิดีโอใน `public/videos/` เรนเดอร์จาก HyperFrames blocks แบบทีละเฟรม (seek timeline → screenshot 1080×1920 → ffmpeg H.264 High, 30 fps)
