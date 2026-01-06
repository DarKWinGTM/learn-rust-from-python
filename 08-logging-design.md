# 08 — Logging Design (จาก override `print()` → log pipeline)

[TOC](00-toc.md) · [Prev](07-shared-state-and-concurrency.md) · [Next](09-config-and-serde-json.md)

Keywords: [logging](08-logging-design.md), [error handling](03-error-handling.md), [tooling](06-tooling-and-workflow.md)

อ่านแบบคน Python:
- ถ้าอยากเอา “ภาพรวม” ก่อน: จำว่า log ที่ดีเริ่มจาก “event ที่มีโครงสร้าง” แล้วค่อย format
- ถ้าอยาก “ลงมือทำ”: แยกให้ชัดว่า core logic สร้าง event ส่วน I/O ไปอยู่ที่ sink
- ถ้าติด: เปิด [12-learning-playbook.md](12-learning-playbook.md)

บทนี้โฟกัส “แนวคิด” มากกว่าเครื่องมือ: ทำ logging ให้เป็นระบบด้วยการแยกเป็น pipeline เพื่อให้โปรเจกต์โตได้แบบไม่พัง

ถ้าคุณเคยทำ Python แล้วเผลอ “ยัดทุกอย่างไว้ใน `print()`” (format + filter + route + write file) คุณจะรู้สึกได้ทันทีว่า:
- แก้รูปแบบ log ทีเดียว กระทบทั้งระบบ
- เพิ่ม output ใหม่ (เช่น file/JSON/remote) ต้องไปแตะหลายจุด
- business logic เริ่มมี if/else เรื่อง log ปนอยู่

เป้าหมายของบทนี้:
- แยกให้ชัดว่า log คือ “ข้อมูลเหตุการณ์” ก่อนเป็น “ข้อความ”
- ออกแบบ API logging ที่ทำให้ core logic ไม่ต้องรู้เรื่อง formatting/I/O
- ทำให้ test ง่ายขึ้นโดยแยก event / formatter / sink

---

## 1) ปัญหาของการรวมทุกอย่างไว้ใน `print()` (ภาพแบบ Python)

ตัวอย่าง pain point ที่เจอบ่อย:
- format + color
- filter message
- append buffer
- write file ตามชนิด log

พอระบบโต:
- ทุกอย่างผูกกันแน่น (coupling สูง)
- เปลี่ยนจุดเดียวกระทบหลายส่วน
- ยากต่อการทดสอบ (เพราะ I/O ปนอยู่ทุกที่)

สิ่งที่บทนี้จะพาไปคือ: แยกเป็น pipeline ที่มี “ชั้น” ชัดเจน

---

## 2) Mental model: log คือ “ข้อมูลเหตุการณ์” ก่อนเป็น “ข้อความ”

เวลาระบบโต สิ่งที่เราอยากเก็บไม่ใช่แค่ข้อความสวย ๆ แต่คือ “ข้อมูลเหตุการณ์” (event) ที่มีโครงสร้าง แล้วค่อย “เรนเดอร์” (format) ออกไปตามปลายทาง

คำศัพท์ที่ใช้ในบทนี้:
- event: ข้อมูล log ที่ยังไม่ถูกเรนเดอร์เป็นข้อความ (structured)
- formatter: กติกาแปลง event → string (หรือ JSON)
- sink: ปลายทางที่รับผลลัพธ์ไปเขียน (console/file/remote)

มองเป็น pipeline แบบ step-by-step:
1) สร้าง event จาก business logic (ยังไม่สนใจสี/ไฟล์)
2) filter ว่าควรปล่อย event นี้ไหม (ตาม level/category)
3) enrich เติม context (เช่น request_id, module, user)
4) format ให้เหมาะกับปลายทางแต่ละตัว (console readable vs file parseable)
5) sink ทำหน้าที่ “เขียน” และจัดการ I/O (flush, rotation, buffering)

จุดต่างสำคัญ:
- business logic ต้องหยุดอยู่ที่ “สร้าง event” เท่านั้น

---

## 3) Rust-ish pipeline 2 ชั้น

### ชั้น A: event (ข้อมูล log ที่ยังไม่ format)

ตัวอย่าง field ที่พบบ่อย:
- level: info/warn/error
- category: auth, api, config
- fields: user_id, action, status

ภาพที่ควรอยู่ในหัว:
- event เป็น struct/enum ที่เก็บข้อมูลครบ แต่ยังไม่ตัดสินใจเรื่องการแสดงผล

### ชั้น B: sinks

- console (อ่านง่าย/มีสีได้)
- file (parseable/structured)

ข้อดี:
- เปลี่ยนการแสดงผลได้โดยไม่แตะ business logic
- เพิ่ม sink ใหม่ได้โดยไม่ต้องแก้ทุกจุดที่เรียก log
- แยก “rules” (filter/format) ออกจาก “I/O” (เขียน stdout/file)

หมายเหตุ: ใน Rust โลกจริงมักใช้แนวคิดนี้ผ่าน crate เช่น `log`/`env_logger` หรือ `tracing`/`tracing_subscriber` แต่บทนี้ตั้งใจเริ่มจากหลักการก่อน

---

## 4) เริ่มแบบ minimal (ไม่พึ่ง crate)

เป้าหมายของส่วนนี้คือ “เริ่มแยกชั้น” ก่อน ไม่ใช่ทำระบบ logging สมบูรณ์แบบ

### 4.1 ฝั่ง Python: แยก API logging ก่อน

Python (แนวคิดเทียบ):
- แทนที่จะ override `print()` ทั้งระบบ ให้ทำฟังก์ชัน log แยกชั้น
- จุดสำคัญคือ “เรียกง่าย” และ “ไม่เอา logic อื่นมาปน”

ตัวอย่าง (Python):
```py
def log_info(msg: str) -> None:
    print(f"[INFO] {msg}")


def log_error(msg: str) -> None:
    print(f"[ERROR] {msg}")


def log_ok(msg: str) -> None:
    green = "\x1b[32m"
    reset = "\x1b[0m"
    print(f"{green}[OK]{reset} {msg}")
```

เสริมจากตัวอย่างโค้ดจริงที่เจอบ่อย:
- การ override `print()` ทั้งระบบแล้วใส่ filter/format/write-file เข้าไปหมด (แบบใน `AWCLOUD/[AWCLOUD] awcloud-cpanel-source/awcloudc.py:93`) จะทำให้ coupling สูงมาก
- พอเริ่มมี “เงื่อนไขเยอะ” (เช่น match ข้อความด้วย regex) จุดเดียวนี้จะกลายเป็นศูนย์กลางของบั๊กและการแก้แบบลุกลาม

แนวทางที่ปลอดภัยกว่า:
- เก็บ log เป็น event ที่มี `level/category/fields` ก่อน แล้วค่อย render ตาม sink

Output (example):
```text
[INFO] hello
[ERROR] boom
[OK] done
```

สิ่งที่ได้จากเวอร์ชันนี้ (แม้ยังไม่ structured):
- business logic ไม่ต้องรู้เรื่อง prefix/color
- คุณเริ่มมี “API ของ logging” ที่จะค่อย ๆ ขยายเป็น pipeline ได้

### 4.2 ฝั่ง Rust: แยก stdout/stderr และเตรียมไป event-first

```rs
fn log_info(msg: &str) {
    println!("[INFO] {msg}");
}

fn log_error(msg: &str) {
    eprintln!("[ERROR] {msg}");
}

fn log_ok(msg: &str) {
    let green = "\x1b[32m";
    let reset = "\x1b[0m";
    println!("{green}[OK]{reset} {msg}");
}
```

Output (example):
```text
[INFO] hello
[ERROR] boom
[OK] done
```

จุดที่ควรสังเกต:
- แยก `stdout` (ข้อมูลทั่วไป) กับ `stderr` (error) ตั้งแต่ต้น ช่วยเวลา redirect output หรือเก็บ log ใน production
- ตอนนี้ยังเป็น “format-first” (เรา format ก่อน) แต่กำลังจะพาไปสู่ “event-first” (เก็บข้อมูลก่อน)

---

## 5) ทำไมต้องแยก event กับ sinks (สรุปแบบ practical)

- เปลี่ยนรูปแบบไม่กระทบ logic
  - วันนี้ console อยากอ่านง่าย → human text + color
  - พรุ่งนี้ file อยาก parse ได้ → JSON หรือ key=value
  - ถ้า business logic ยิง event เหมือนเดิม คุณเปลี่ยน formatter ได้เลย

- เพิ่มปลายทางได้แบบต่อขยาย
  - เพิ่ม file sink, เพิ่ม remote sink, หรือเพิ่มสองอันพร้อมกัน โดยไม่ต้องไปไล่แก้ทุก `log_*()`

- ลด coupling และทำให้แก้/ทดสอบง่าย
  - test filter: event ไหนควรออก
  - test formatter: event เดียวกันแปลงเป็นข้อความถูกต้อง
  - test sink: เขียนไฟล์/จัดการ error/I/O อย่างเดียว

- รองรับ structured logging อย่างเป็นธรรมชาติ
  - พอมี fields (user/action/status) คุณค้นหา/รวมสถิติภายหลังได้ง่ายกว่า log เป็นประโยคยาว ๆ

---

## 6) Session/request id และ “context” (ทำให้ log ไล่เหตุการณ์ได้)

พอระบบเริ่มมีหลาย request/หลายงานพร้อมกัน คุณจะเจอปัญหาแบบนี้:
- log เป็นข้อความสวย ๆ แต่ไล่ไม่ได้ว่า “อันไหนเป็นเหตุการณ์ชุดเดียวกัน”

แนวคิดที่ใช้ได้จริง:
- ใส่ `request_id`/`trace_id` (หรืออย่างน้อย `job_id`) ลงใน event ทุกอัน
- อย่าไปประกอบ string ยาว ๆ ใน business logic ให้เก็บเป็น fields แล้วให้ formatter เป็นคน render

ตัวอย่าง event fields (แนวคิด):
- `level`: info/warn/error
- `category`: auth/api/config
- `request_id`: UUID
- `actor`: user/account
- `action`: login/load_config

สิ่งนี้ช่วยให้:
- grep/search ทำงานได้จริง
- ทำสรุปสถิติภายหลังได้ (counts, error rate) โดยไม่ต้อง parse ประโยคธรรมชาติ

---

## 7) เมื่อโปรเจกต์โต: ใช้ crate logging (แนวคิด)

คุณสามารถใช้แนวคิด structured logging ได้ แต่ในเอกสารนี้ไม่บังคับ stack

แนวคิดที่มักเกิดขึ้นเมื่อใช้ crate:
- event มาจาก macro เช่น `info!`, `warn!`, `error!`
- subscriber/logger ทำหน้าที่ filter + format
- sink/appenders ทำหน้าที่เขียนปลายทาง (console/file)

ถ้าคุณเข้าใจ pipeline ที่บทนี้อธิบาย การอ่าน docs ของ crate เหล่านี้จะเร็วขึ้นมาก เพราะชื่อเรียกต่างกัน แต่แนวคิดเหมือนกัน

---

## 7) แบบฝึกหัด

1) ทำ enum `LogLevel` แล้วให้ `log(level, msg)` เลือก prefix ตาม level
2) แยก `filter` ออกเป็นฟังก์ชัน `should_log(level, min_level) -> bool`
3) (แนะนำ) เพิ่ม `category` และลองทำ rule ง่าย ๆ เช่น `auth` โชว์เฉพาะ `warn/error`
4) (แนะนำ) ลองคิด event-first: เปลี่ยน signature เป็น `log(level, category, fields, msg)` แล้วให้ formatter เป็นคนประกอบเป็น string
