# 🎰 Gacha Drop Rate Simulator

เครื่องจำลองอัตราดรอปกาชา (single-file HTML, ไม่มี build / ไม่มี backend) —
ตั้ง rate, จัด item pool, สุ่มจริง 2 ชั้น (rarity → item), จำลองมุมมองผู้เล่นด้วย
Monte Carlo พร้อมระบบ **Pity (การันตี SSR)** และ export CSV

**Live:** เสิร์ฟไฟล์ `index.html` (= v2) ที่ root โดยตรง — Vercel แบบ static ไม่ต้อง build

## ฟีเจอร์ (v2)
- **Rate Settings** — ตั้ง % ต่อ rarity + validation (รวม 100%, ห้ามติดลบ) แบบ inline
- **Item Pool** — เพิ่ม/ลบ item + เตือนเมื่อ rarity มี rate แต่ไม่มี item
- **Single Simulation** — สุ่มจริง, ผลเปลี่ยนทุกครั้ง, cards / table %จริง / item result / cost
- **Player POV (Monte Carlo)** — งบ → paid/free rolls → โอกาสได้ SSR ≥1, เฉลี่ย, ดีสุด/แย่สุด
- **Pity (Hard)** — การันตี SSR ภายใน N ครั้ง, **มีผลทั้ง Single sim และ Monte Carlo**
  (แก้บั๊ก v1 ที่ pity ไม่ส่งผลต่อ POV)
- **History** 10 รายการล่าสุด + reset
- **CSV Export** — latest pulls + POV summary (UTF-8 BOM, ภาษาไทยไม่เพี้ยนใน Excel)
- **Self-test panel** ในหน้า — กดปุ่ม "รัน Self-test" ตรวจ logic 7 ข้อ
- ธีม Dark Game + เลย์เอาต์ sidebar/main, responsive (มือถือคอลัมน์เดียว)

## โครงสร้าง
```
index.html   ← v2 (ไฟล์ที่ Vercel เสิร์ฟ)
vercel.json  ← static config
v2/          ← gacha-simulator.html + DESIGN.md
v1/          ← เวอร์ชันแรก + PROMPT_HISTORY.md + REFLECTION.md
```

## รันในเครื่อง
ดับเบิลคลิก `index.html` — เปิดบน Chrome / Edge / Safari ได้เลย ไม่ต้องลงอะไร

## Deploy (Vercel)
1. New Project → Import จาก GitHub repo นี้
2. Framework Preset: **Other** (static) — ไม่ต้องตั้ง build command / output dir
3. Deploy — Vercel เสิร์ฟ `index.html` ที่ root อัตโนมัติ
