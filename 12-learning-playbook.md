# 12 — Learning Playbook (จาก Python ไป Rust แบบไม่หลงทาง)

[TOC](00-toc.md) · [Prev](11-mini-projects.md) · [Next](13-lifetimes-practical.md)

Keywords: [playbook](12-learning-playbook.md), [ownership](02-ownership-and-borrowing.md), [lifetimes](13-lifetimes-practical.md), [tooling](06-tooling-and-workflow.md), [testing](16-testing-and-debugging.md)

อ่านแบบคน Python:
- ถ้าอยากเอา “ภาพรวม” ก่อน: ใช้เป็น checklist เวลาเจอ error—ไม่ต้องอ่านรวดเดียว
- ถ้าอยาก “ลงมือทำ”: ทำ minimal repro แล้วแก้ทีละ error ให้ `cargo check` ผ่านก่อน
- ถ้าติด: เริ่มจาก TL;DR แล้วค่อยไล่หัวข้อที่ตรงอาการ

บทนี้เป็น playbook สำหรับ “เวลาติดจริง” ตอนย้ายจาก Python ไป Rust โดยเฉพาะเรื่อง ownership/borrow checker และการทำให้โค้ด “ถูกต้องแบบพิสูจน์ได้” ผ่านการจัดโครงสร้าง + tests

อ่านบทนี้เหมือน checklist: ไม่ต้องอ่านรวดเดียวก็ได้ แต่ให้กลับมาเปิดทุกครั้งที่เจอปัญหาเดิมซ้ำ ๆ

---

## TL;DR (เวลาติด ให้ทำ 6 ข้อนี้ก่อน)

1) ลดให้เหลือเคสเล็กสุด (minimal repro)
2) รัน `cargo check` เพื่อไล่ type/borrow เร็ว ๆ
3) อ่าน error ให้ครบ 2 จุด: where + why (expected/found)
4) แก้ทีละ error (อย่า refactor หลายอย่างพร้อมกัน)
5) ถ้าเป็นรหัส `E0xxx`: ใช้ `rustc --explain E0xxx`
6) เติม test หนึ่งอันเพื่อ “ล็อก” พฤติกรรมก่อน refactor

---

## 0) Mindset shift: จาก “วิ่งได้ก็พอ” → “พิสูจน์ได้ว่าถูก”

Python ช่วยให้ลองเร็วมาก แต่ bug บางแบบจะโผล่ตอน runtime (เช่นชนิดไม่ตรง, ลืมเช็ก None, state เปลี่ยนโดยไม่ตั้งใจ)

Rust บังคับให้คุณชัดตั้งแต่แรกว่า:
- ข้อมูลนี้ใครเป็น owner
- ตอนนี้เรากำลังอ่าน (`&T`) หรือกำลังแก้ (`&mut T`)
- error path เป็นส่วนหนึ่งของ API (ไม่ใช่เรื่องที่ค่อยไปจัดการทีหลัง)

มุมมองที่ช่วยให้ไปต่อได้:
- borrow checker ไม่ได้ “ขัดขา” คุณเฉย ๆ แต่กำลังบังคับให้คุณทำ boundary ให้ชัด
- ถ้าโค้ดออกแบบดี borrow checker จะกลายเป็นผู้ช่วย เพราะมันทำให้ bug บางชนิด “เกิดไม่ได้”

---

## 1) เวลาเจอ error ให้ไล่ตามลำดับนี้ (เร็วและไม่หลงทาง)

### Step 1: ทำให้เป็น minimal repro

เป้าคือเหลือเคสที่ยังพัง แต่เล็กที่สุด:
- คอมเมนต์/ลบโค้ดจนเหลือแค่ฟังก์ชัน/ส่วนที่ทำให้ error โผล่
- ทำให้ error เหลือ 1–2 อันที่อธิบายได้

ผลลัพธ์ที่อยากได้: คุณ “เห็นปัญหาเดียวชัด ๆ” แทนการถูก error ถล่ม

### Step 2: ใช้คำสั่งที่เร็วที่สุด

- ใช้ `cargo check` แทน `cargo build` ตอนยังแก้อยู่
- ใช้ `cargo test name_of_test` เพื่อรันเฉพาะเคสที่เกี่ยวข้อง
- ถ้าอยากเห็น `println!` ตอน test ผ่าน: `cargo test -- --nocapture`

### Step 3: อ่าน error แบบมี pattern

อ่านให้ครบ 2 จุดเสมอ:
- where: ชี้บรรทัดไหน/ตัวแปรไหน
- why: เหตุผล + expected/found

ถ้ามีรหัสอย่าง `E0502`:
- ใช้ `rustc --explain E0502` เพื่อดู pattern มาตรฐานของปัญหา

### Step 4: แก้ทีละอย่าง

- แก้ให้ error หนึ่งหายก่อน แล้วค่อยไปต่อ
- หลีกเลี่ยง “แก้ทีเดียวหลายเรื่อง” เช่น refactor โครง + เปลี่ยนชนิด + เพิ่ม feature

### Step 5: ล็อกพฤติกรรมด้วย test

- เพิ่ม unit test 1 อันที่สะท้อนพฤติกรรมที่ต้องการ
- แล้ว refactor โดยให้ test เป็นกันชน

แนวคิด: test ไม่ได้มีไว้ “พิสูจน์ว่าคุณเก่ง” แต่มีไว้ให้คุณ “กล้าเปลี่ยนโค้ดโดยไม่พังเงียบ ๆ”

---

## Python bug → Rust blocks (วิธีแทรกให้คมและไม่รก)

กล่องนี้ถูกใช้เพื่อให้คนมาจาก Python “เห็นบั๊กแบบเดิมของตัวเอง” แล้วเข้าใจว่ากฎของ Rust ช่วยกันอะไร

รูปแบบที่แนะนำ (1 กล่อง/บท):
- หัวข้อ: `#### Python bug → Rust blocks: <ชื่อบั๊กสั้น ๆ>`
- 3 ส่วนสั้น ๆ:
  1) **Symptom**: ใน Python มันพัง/เงียบยังไง
  2) **Python snippet**: ตัวอย่างสั้นมาก (10–20 บรรทัด)
  3) **Rust snippet**: โค้ดที่ “บังคับเจตนา/บังคับ handle” (10–25 บรรทัด)

Checklist คุณภาพ (กันการทำให้บทฟุ้ง):
- โค้ดต้องสั้นและชี้ “จุดบั๊ก” แค่ 1 จุด (อย่าใส่หลายปัญหาในกล่องเดียว)
- Rust ต้องโชว์ *กฎ/เครื่องมือเดียว* ที่กันบั๊กนั้น (เช่น `&mut`, `Result`, `match`, `deny_unknown_fields`)
- เขียนประโยคสรุป 1–2 บรรทัดว่า “Rust บังคับอะไร” และ “ทำไมถึงดี”
- หลีกเลี่ยงตัวอย่างที่ต้องพึ่ง network/ระบบภายนอก (คงหลัก local/offline)

---

## 2) Borrow checker checklist: ถามตัวเอง 5 ข้อ

### 1) ใครเป็น owner ของข้อมูลนี้?

- ถ้าเป็นของ state (อยู่ข้ามหลายฟังก์ชัน): มักเป็น `String`, `Vec<T>`, `HashMap<..>` ใน struct
- ถ้าเป็น input ชั่วคราว: มักเป็น `&str`, `&[T]`, `&T`

คำถามต่อยอด:
- จำเป็นต้องเก็บไหม? ถ้าไม่จำเป็น อย่าเปลี่ยน `&str` เป็น `String` เร็วเกินไป

### 2) ตอนนี้เราต้อง “อ่าน” หรือ “แก้”?

- อ่าน: `&T`
- แก้: `&mut T` (และต้องแน่ใจว่าไม่มี `&T` ค้างอยู่)

### 3) เราถือ reference/lock นานเกินไปไหม?

สาเหตุยอดนิยม:
- เก็บ `&T` ไว้ในตัวแปร แล้วไปแก้ state ต่อ
- จับ `MutexGuard` แล้วทำงานยาว ๆ (เช่น I/O, loop ใหญ่)

### 4) ลด scope ได้ไหม?

เทคนิคที่ใช้บ่อย:
- สร้าง block `{ ... }` ให้ borrow/lock หลุดก่อน
- แยกเป็นฟังก์ชันย่อย: ทำให้ lifetime สั้นลงแบบธรรมชาติ

### 5) จริง ๆ ต้อง shared mutable ไหม?

- ถ้าอยู่ใน thread เดียว: `&mut` ตรง ๆ มักง่ายที่สุด
- ถ้าข้าม thread: ค่อยพิจารณา `Arc<Mutex<_>>` หรือส่ง message ผ่าน channel

---

## 3) แนวทางสำหรับคนเขียน Python (เลือกชนิดให้ “ไม่ปวด”)

### 3.1 Input: รับอะไรดี

- รับ string ที่ไม่ต้องเก็บ: `&str`
- รับ list/array เพื่ออ่าน: `&[T]`
- รับ object เพื่ออ่าน: `&T`

### 3.2 State: เก็บอะไรดี

- เก็บข้อความ: `String`
- เก็บหลายค่า: `Vec<T>`
- เก็บ key-value: `HashMap<K, V>`

### 3.3 ออกแบบฟังก์ชันให้ borrow checker ช่วยเรา

- ฟังก์ชันที่ “ต้องแก้ state”: รับ `&mut AppState`
- ฟังก์ชันที่ “แค่คำนวณ”: รับ `&T` แล้วคืนค่าใหม่

### 3.4 clone อย่างมีเหตุผล

clone ที่ boundary มักโอเค:
- รับ input แล้วต้องเก็บใน state (`&str` → `String`)
- ต้องส่งข้อมูลออกไปแต่ไม่อยากถือ borrow นาน

ถ้า `clone()` โผล่หลายจุดเพื่อแก้ borrow: ให้ย้อนกลับไปถามข้อ 1–4 ใน checklist

---

## 4) Checklist เวลาออกแบบโค้ด: แยก parse / validate / run

pattern นี้ใช้ได้ตั้งแต่ CLI เล็ก ๆ ไปจนถึงโปรเจกต์กลาง:

1) `parse_*`
- แปลง input เป็นโครงสร้างข้อมูล
- ตัวอย่าง: args → `Command`, JSON string → `ConfigRaw`

2) `validate_*`
- ตรวจเงื่อนไขเชิงธุรกิจ/ข้อจำกัด
- ตัวอย่าง: port อยู่ในช่วง, ชื่อไม่ว่าง, รายการไม่ซ้ำ

3) `run_*`
- ทำงานหลักโดย assume ว่าข้อมูล validate แล้ว
- โค้ดส่วน run จะสั้นลง อ่านง่ายขึ้น และ error น้อยลง

ข้อดี:
- test ง่าย (ทดสอบ parse/validate แบบแยกได้)
- error message ชัด (รู้ว่าพังตอน parse หรือ validate)
- borrow สั้นลง (เพราะแต่ละขั้นตอนจบในตัว)

---

## 5) Workflow ที่แนะนำ (พร้อมวิธี validate)

### 5.1 วงจรทำงานพื้นฐาน

- `cargo check`
- `cargo test`
- `cargo fmt`
- `cargo clippy`

### 5.2 วิธี validate ให้มั่นใจว่า “ถูกจริง”

Checklist สั้น ๆ:
- มี unit tests ครอบคลุม: happy path + edge case + invalid input
- แยก logic ออกจาก I/O
  - I/O (อ่านไฟล์/อ่าน args/พิมพ์ผล) ทดสอบยาก
  - ให้ test ไปจับ parse/validate/business function ที่รับ `&str`/struct แทน

### 5.3 ถ้า runtime panic ให้ไล่แบบมีเหตุผล

- อ่าน stack trace แล้วชี้ “จุดแรกที่เป็นของเรา”
- ทำให้ reproducible
- เพิ่ม test ที่ทำให้พัง แล้วแก้จน test ผ่าน

---

## 6) รูปแบบปัญหาที่เจอบ่อย + วิธีคิด

### 6.1 `borrowed value does not live long enough`

อาการ: คุณพยายามคืน reference ไปยังค่าที่สร้างในฟังก์ชัน

ทางแก้ที่ตรงไปตรงมา:
- คืน owned (`String`, `Vec<T>`) แทน reference
- หรือให้ caller เป็นคนถือ owner แล้วส่ง `&str`/`&T` ลงมา

สัญญาณที่ช่วยจำ:
- “ถ้าฟังก์ชันสร้างค่าใหม่ขึ้นมาเอง” มักคืน reference ไม่ได้ (เพราะ owner อยู่ในฟังก์ชันนั้น)

### 6.2 `cannot borrow ... as mutable because it is also borrowed as immutable`

อาการ: มี `&x` ค้างอยู่ แล้วพยายามทำ `&mut x`

ทางแก้ที่ใช้ได้บ่อย:
- ย้ายการอ่านให้เสร็จก่อน แล้วค่อยแก้
- ลด scope ของ `&x` ด้วย block หรือแยกฟังก์ชัน

มุมมองแบบ Python:
- ใน Python คุณอ่าน/เขียนจากตัวแปรเดียวกันได้ตลอดเวลา แต่ใน Rust ต้อง “เลือกช่วง” ให้ชัด

### 6.3 `move occurs because ... does not implement Copy`

อาการ: คุณเผลอย้าย ownership ออกไป แล้วอยากใช้ต่อ

ทางแก้:
- ถ้าต้องใช้ต่อ: ยืม (`&T`) หรือ clone แบบมีเหตุผล
- ถ้าต้องย้ายจริง ๆ: ทำให้โค้ดสะท้อนเจตนา เช่นใช้ `into_*`, `take()`

---

## 7) ใช้ playbook นี้คู่กับ mini-projects ยังไง

- ติด Project A (Config)
  - มักติด parse/validate → แยกฟังก์ชันให้ชัด แล้ว test ด้วย `&str`

- ติด Project B (Logger)
  - มักติด enum/ordering → เขียน tests ให้ชัดว่า level ไหนควรผ่าน filter

- ติด Project C (AppState + Commands)
  - มักติด ownership ตอน parse args → แปลง input เป็น owned ให้เรียบร้อยก่อน

- ติด Project D (Threads)
  - มักติด ownership ตอนส่งค่าเข้า thread → ใช้ `Arc::clone` และทำให้ lock สั้น

---

## 8) References (ทางการ)

- TRPL: https://doc.rust-lang.org/book/
- Ownership: https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html
- Arc: https://doc.rust-lang.org/std/sync/struct.Arc.html
- Mutex: https://doc.rust-lang.org/std/sync/struct.Mutex.html
- RwLock: https://doc.rust-lang.org/std/sync/struct.RwLock.html
- serde_json: https://docs.rs/serde_json

---

## 9) ขอบเขตและความปลอดภัย

เอกสารชุดนี้ตั้งใจให้ใช้เพื่อการเรียนภาษาและการออกแบบซอฟต์แวร์อย่างปลอดภัย

- ตัวอย่างและ mini-projects เน้นงาน local/offline (อ่านไฟล์, parse, validate, state, concurrency ขั้นพื้นฐาน)
- ถ้าจะนำแนวคิดไปใช้กับโค้ดที่แตะ network/ระบบปฏิบัติการ/สิทธิ์การเข้าถึงข้อมูล: ให้ทบทวน threat model, การอนุญาต, และ error handling อย่างรอบคอบก่อนเสมอ
