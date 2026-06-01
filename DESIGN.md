# Gacha Drop Rate Simulator — v2 Design Spec

- **โปรเจกต์:** เว็บจำลองกาชา (single-file HTML)
- **ฐาน:** ต่อยอดจาก v1 (`projects/gacha-simulator/gacha-simulator.html`, 130/130) — ไม่แตะ v1
- **เป้าหมาย v2:** ยกระดับจาก v1 — ครบสเปกเดิม + อุดช่องโหว่ที่ v1 บันทึกไว้เอง
- **ไฟล์ผลลัพธ์:** `projects/gacha-simulator/v2/gacha-simulator.html`
- **วันที่:** 2026-05-31 · **สถานะ:** approved (พร้อมเขียน implementation plan)

---

## 1. เป้าหมาย & ขอบเขต

v2 ต้อง **ครบทุก requirement ของ v1** (Must + Advanced + Bonus) แล้ว **ยกระดับ 3 จุด**:

1. **⭐ Pity เข้า Monte Carlo / Player POV** — แก้ช่องโหว่หลักของ v1 ที่ pity ทำงานเฉพาะ Single Simulation
2. **⭐ Self-test panel ในหน้าเว็บ** — กดรันแล้วเช็ค logic เองด้วยเกณฑ์เชิงสถิติ (อุดบทเรียน v1 ที่ "ไม่เคยรันทดสอบจริง")
3. **⭐ ยกเครื่อง UX/ภาพ** — ธีม Dark Game + เลย์เอาต์ Sidebar+Main + validation แบบ inline

### ข้อจำกัด (คงเดิมทั้งหมด)
- HTML/CSS/JS **ไฟล์เดียว** · **vanilla JS** · ห้าม framework ที่ต้อง build
- CSV export ผ่าน **Blob / URL.createObjectURL / download attribute** เท่านั้น — ห้ามส่ง server
- RNG ใช้ **`Math.random()`** — ห้าม hardcode ผล (สุ่มซ้ำผลต้องเปลี่ยน)
- เปิดด้วยการ **double-click ไฟล์** บน Chrome/Edge/Safari รุ่นปัจจุบันแล้วใช้ได้ทันที

### Non-goals (อยู่นอกขอบเขต v2 — ตัดออกชัด ๆ)
- ❌ Seeded RNG / ผลซ้ำได้ (ผู้ใช้ไม่เลือก) — self-test ใช้ tolerance เชิงสถิติแทน
- ❌ Soft pity / rate ramp (เลือก Hard pity) — เปิดทางทำภายหลังได้
- ❌ Multi-banner, save/load presets, เทียบหลาย scenario
- ❌ Backend / persistence ข้ามเซสชัน (state อยู่ใน memory ของหน้าเว็บ)

---

## 2. การตัดสินใจที่ล็อกแล้ว (Decisions)

| เรื่อง | เลือก | เหตุผล |
|-------|-------|--------|
| ทิศทาง | ยกระดับจาก v1 | v1 ผ่าน 130/130 — ต่อยอดดีกว่าเริ่มใหม่ |
| ภาษา UI | ไทยหลัก + ศัพท์เทคนิคอังกฤษ | ตรงกับ v1 (`lang="th"`) และผู้ใช้ |
| ธีม | **A · Dark Game** | เข้าโดเมนกาชา + สีเรียริตี้เด่นช่วยอ่านผล |
| เลย์เอาต์ | **C · Sidebar + Main** | รองรับลูป "ปรับ config → ดูผล"; มือถือยุบคอลัมน์เดียว |
| Pity model | **Hard pity** | สะอาด/ทดสอบง่าย/ครบ requirement |
| โฟลเดอร์ | `projects/gacha-simulator/v2/` | ตาม schema `projects/<project>/<task>/` |

---

## 3. สถาปัตยกรรม

ไฟล์เดียวแบ่ง 3 ส่วน: `<style>` → `<body>` (semantic) → `<script>`

**โมดูลใน `<script>` (แยกหน้าที่ชัด, ทุกตัวอ่าน/เขียนผ่าน `state` เดียว):**

| โมดูล | หน้าที่ |
|------|--------|
| `state` | single source of truth — rates, pool, configs, results, history |
| `rng` | `rollRarity(rates)`, `rollItem(rarity, pool)` |
| `rules` | pity (hard), free-roll, normalize/validate rate |
| `singleSim` | รัน Single Simulation → ผล + สถิติ |
| `monteCarlo` | รัน Player POV หลายรอบ (pity + free-roll ต่อรอบ) |
| `render` | วาด UI จาก `state` (cards, tables, chart, insight) |
| `csv` | สร้าง + ดาวน์โหลด CSV (latest pulls / POV summary) |
| `validate` | กฎ validation + แสดง inline error |
| `selftest` | ชุดเช็คในหน้าเว็บ |

หลักการ: **render เป็น pure function ของ state** เปลี่ยน state แล้ว re-render เสมอ — ทำให้แก้/ทดสอบง่าย

---

## 4. โมเดลข้อมูล (state)

```js
state = {
  rates: { SSR: 1, SR: 9, R: 30, N: 60 },        // % รวม = 100
  pool:  [ { id, name, rarity } ],                // หลายรายการ
  single: { rolls: 10, pricePerRoll: 30 },
  pity:   { enabled: true, threshold: 90 },        // Hard pity
  pov: {
    budget: 3000, pricePerRoll: 30, sims: 1000,
    freeRoll: { enabled: true, everyX: 10, grantY: 1 }
  },
  results: {
    lastPulls: [ { rollNo, rarity, itemName, type } ], // type: 'paid'|'free'
    povSummary: { /* ผล Monte Carlo */ },
    history: [ /* 10 ล่าสุด */ ]
  }
}
```

ค่า default ตรงกับ v1: **SSR 1% · SR 9% · R 30% · N 60%**

---

## 5. แกน Logic การสุ่ม (คงของ v1)

- `rollRarity(rates)` — สร้าง cumulative distribution จาก rate แล้วเทียบกับ `Math.random()` คืน rarity
- `rollItem(rarity, pool)` — สุ่ม uniform เลือก item ใน rarity นั้น
- **สองชั้นนี้ใช้ร่วมกันทั้ง Single Sim และ Monte Carlo** (สุ่ม rarity ก่อน แล้วค่อยสุ่ม item)

---

## 6. ⭐ Pity (Hard) — เข้า Monte Carlo

**กติกา Hard pity:**
- มี counter นับจำนวน roll ที่ "ไม่ได้ SSR" ติดต่อกัน
- ได้ SSR เมื่อไร → reset counter = 0
- เมื่อ counter ถึง `threshold` (เช่น 90) → roll ถัดไป **การันตี SSR** (ข้ามการสุ่ม rarity ปกติ บังคับ SSR แล้วสุ่ม item ใน SSR) จากนั้น reset
- มี toggle เปิด/ปิด + input `threshold` (> 0)

**จุดยกระดับ:** loop ของ Monte Carlo ใช้ pity counter **ต่อรอบ simulation** — ทุก simulated roll อัปเดต counter เหมือน Single Sim
→ ผล `chance ≥1 SSR`, `avg SSR`, best/worst **สะท้อน pity จริง** (ไม่ใช่อัตราดิบอย่างเดียว)

> Single Sim: counter ต่อเนื่องทั้ง session (เหมือนผู้เล่นจริงสุ่มไปเรื่อย ๆ) · Monte Carlo: counter เริ่มใหม่ต่อรอบ (แต่ละรอบ = ผู้เล่นคนใหม่ตั้งแต่ counter 0)

---

## 7. Free Roll (คงกติกา v1)

- สุ่มครบ `everyX` ครั้ง (นับเฉพาะ **paid rolls**) → ได้ฟรี `grantY` ครั้ง
- **free roll ไม่นับรวมเพื่อสร้าง free roll เพิ่ม** (free ไม่สร้าง free)
- จำนวน free ต่อรอบ = `floor(paidRolls / everyX) * grantY`
- `totalRolls = paidRolls + freeRolls`
- toggle เปิด/ปิดได้

---

## 8. Single Simulation

**Input + validation:** `rolls > 0` (จำนวนเต็ม), `pricePerRoll ≥ 0`

**Output:**
- **Result cards:** จำนวน rolls, total cost (`rolls × price`), SSR count, most common rarity
- **Result table:** rarity · rate ที่ตั้ง · count · **% จริง** (เทียบ rate ตั้ง vs สัดส่วนจริง)
- **Item result:** count ต่อ item ที่สุ่มได้
- **CSS bar chart:** สัดส่วน rarity (SSR/SR/R/N) ด้วยสีธีม
- บันทึกลง **history** (เก็บ 10 ล่าสุด, reset ได้)

---

## 9. ⭐ Player POV / Monte Carlo

**Input:** `budget ≥ 0`, `pricePerRoll > 0`, `sims > 0` + **limit guards (คงของ v1):**
`totalRolls ≤ 1,000,000` · `sims ≤ 100,000` · `totalRolls × sims ≤ 50,000,000`

**Algorithm:**
1. `paidRolls = floor(budget / pricePerRoll)` (ต้อง ≥ 1 ไม่งั้น error "งบไม่พอ")
2. คำนวณ `freeRolls` จากกติกา → `totalRolls`
3. ทำซ้ำ `sims` รอบ: แต่ละรอบ roll `totalRolls` ครั้ง (pity counter เริ่ม 0 ต่อรอบ) นับ SSR/SR/R/N
4. รวมสถิติข้ามรอบ

**Output:**
- paid / free / total rolls
- **chance ได้ SSR ≥ 1**, **chance ได้ 0 SSR**, **avg SSR count**
- **best / worst** SSR result จากทุกรอบ
- **Insight ภาษาไทย** เช่น *"เติม 3,000฿ (สุ่มได้ ~110 ครั้ง/รอบ) มีโอกาสได้ SSR อย่างน้อย 1 ตัว ~67%"*
- ระบุชัดว่า pity เปิด/ปิด มีผลต่อผลอย่างไร

---

## 10. ⭐ Self-test Panel

ปุ่ม **"รัน Self-test"** → รันชุดเช็คในเบราว์เซอร์ แสดง ✅/❌ + ค่าจริงที่วัดได้ ต่อข้อ
(ใช้ **tolerance เชิงสถิติ ไม่ต้อง seed**; N ใหญ่พอให้ variance เล็กกว่า tolerance มาก จึงไม่ flaky)

| # | เช็ค | เกณฑ์ผ่าน |
|---|------|----------|
| 1 | rate รวม validation | rate รวม ≠ 100 → ระบบ flag เป็น error |
| 2 | **การกระจายลู่เข้า** | สุ่ม `N=100,000` ครั้ง — สัดส่วนจริงแต่ละ rarity อยู่ใน **±1.0 percentage point** ของ rate ที่ตั้ง |
| 3 | **ไม่ fix ผล** | สุ่ม 2 ชุด (N=1,000) ผลต่างกัน |
| 4 | free roll math | paid=100, X=10, Y=1 → free=10, total=110 |
| 5 | **pity (hard)** | ตั้ง SSR=0%, threshold=10 → roll ที่ 10 ต้องได้ SSR (counter ทำงาน) |
| 6 | pool validation | rarity ที่ rate>0 แต่ pool ว่าง → ระบบ flag เป็น error |
| 7 | cost | `rolls × pricePerRoll` = total cost ที่แสดง |

> Self-test รันบน "sandbox state" ของตัวเอง ไม่กระทบค่าที่ผู้ใช้ตั้งไว้

---

## 11. Validation (ครบเดิม + UX ดีขึ้น)

แสดง **inline error ต่อ field** + **live region** (`role="alert"`/`role="status"`) สำหรับ a11y:

- **Rate:** ห้ามติดลบ · รวมต้อง = 100 (มี indicator สด ครบ/ไม่ครบ)
- **Item Pool:** ทุก rarity ที่ rate > 0 ต้องมี item ≥ 1 ชิ้น
- **Single:** rolls > 0 · price ≥ 0
- **Player POV:** budget ≥ 0 · price > 0 · sims > 0 · ผ่าน limit guards · งบพอสุ่ม ≥ 1
- ข้อความผิดเป็นภาษาไทย ชัดเจน (เช่น "Rarity SSR มี rate 1% แต่ไม่มี item ใน pool — เพิ่มอย่างน้อย 1 ชิ้น")

---

## 12. CSV Export (2 ปุ่ม, ใส่ UTF-8 BOM กันภาษาไทยเพี้ยนใน Excel)

- **Latest Pull Result CSV:** `roll no.`, `rarity`, `item name`, `type (paid/free)`
- **Player POV Summary CSV:** `budget`, `paidRolls`, `freeRolls`, `totalRolls`, `sims`, `chance≥1 SSR`, `chance 0 SSR`, `avg SSR`, `best`, `worst`, `pity (on/off + threshold)`

---

## 13. ธีม A · Dark Game (design tokens)

```
--bg:        radial navy/purple เข้ม (#0e0c1c → #241546)
--card:      rgba(255,255,255,.05) + border rgba(255,255,255,.08)
--text:      #ece9ff   --muted: #9a96bf
--ssr: #ffd24a (+ glow)   --sr: #7a4dff   --r: #2f7ff0   --n: #8a8a9a
--ok: เขียว   --err: แดง/ส้ม
```
- ปุ่ม/อินพุต **min-height 44px** · input **font-size 16px** (กัน iOS auto-zoom) · `tabular-nums` กับตัวเลข
- `:focus-visible` ring ชัด · respect `prefers-reduced-motion` · micro-interaction เบา ๆ บนปุ่มสุ่ม

---

## 14. เลย์เอาต์ C · Sidebar + Main

- **Desktop (> 860px):** CSS grid 2 คอลัมน์
  - ซ้าย (sticky): **Config** = Rate Settings + Item Pool
  - ขวา (scroll): Single Simulation → Player POV → History → Self-test
- **มือถือ (≤ 860px):** ยุบ **คอลัมน์เดียว** — Config อยู่บน (พับเก็บ/กางได้), ตามด้วยส่วนผล
- กัน **horizontal scroll** ทั้งหน้า · ตารางมี wrapper `overflow-x:auto`
- Header: title "🎰 Gacha Drop Rate Simulator" + subtitle สั้น

---

## 15. ส่งมอบ & เอกสาร

- `projects/gacha-simulator/v2/gacha-simulator.html` — ตัวงาน (deliverable)
- `projects/gacha-simulator/v2/DESIGN.md` — สเปกนี้
- `projects/gacha-simulator/v2/IMPLEMENTATION-PLAN.md` — แผน (จากขั้น writing-plans)
- **ออปชัน (ตัดสินตอนจบ):** `PROMPT_HISTORY.md` / `REFLECTION.md` แบบ v1
- เมื่อได้บทเรียน durable (gotcha/pattern/decision) → capture เข้า `wiki/` ตาม schema ของ repo

---

## 16. Acceptance Criteria (ใช้เป็นเกณฑ์ตรวจตอนจบ)

**คงมาตรฐาน v1 (หลัก 110 + โบนัส 20):** File single-HTML · Rate Setting + validation · Item Pool CRUD + validation · Single Sim สุ่มจริง 2 ชั้น · Result (summary/table/item/%จริง/cost) · CSV latest · Player POV (budget→paid/free/total + Monte Carlo) · POV output (chance≥1/0 SSR, averages, best/worst, insight) · Validation + limit guards · UI/UX responsive · Pity toggle · History 10 + reset · CSS chart · POV Summary CSV · polish

**เพิ่มของ v2 (ต้องผ่านเพิ่ม):**
- ✅ Pity มีผลใน Monte Carlo (เปิด pity แล้ว chance≥1 SSR เปลี่ยนไปอย่างสมเหตุผล)
- ✅ Self-test panel รันแล้ว **ผ่านทั้ง 7 ข้อ**
- ✅ ธีม Dark Game + เลย์เอาต์ Sidebar+Main (มือถือยุบคอลัมน์เดียว ไม่มี horizontal scroll)
- ✅ Validation แบบ inline ต่อ field

> บทเรียนจาก v1: **อย่าเชื่อคำว่า "เสร็จแล้ว"** — ตรวจด้วย acceptance criteria นี้ + รัน self-test + เปิดไฟล์จริงบนมือถือยืนยัน
