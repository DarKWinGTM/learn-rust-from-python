# 03 — Error Handling (Option/Result) สำหรับคนเขียน Python

[TOC](00-toc.md) · [Prev](02-ownership-and-borrowing.md) · [Next](04-collections-and-data-modeling.md)

Keywords: [error handling](03-error-handling.md), [collections](04-collections-and-data-modeling.md), [tooling](06-tooling-and-workflow.md), [testing](16-testing-and-debugging.md)

อ่านแบบคน Python:
- ถ้าอยากเอา “ภาพรวม” ก่อน: แยกในหัวให้ชัดว่า `Option` = ไม่มีค่า, `Result` = ล้มเหลวพร้อมเหตุผล
- ถ้าอยาก “ลงมือทำ”: ลองเขียนให้พัง 1 ครั้ง แล้วดูว่า `match`/`?` ทำให้ทาง error อ่านง่ายขึ้นยังไง
- ถ้าติด: เปิด [12-learning-playbook.md](12-learning-playbook.md)

บทนี้เน้นเปลี่ยน mindset จาก “จับแล้วเงียบ” → “ทำให้ error path ชัด”
เพื่อให้โค้ดมีพฤติกรรมที่คาดเดาได้ และ debug ง่ายขึ้นเมื่อระบบโต

ภาพรวมแบบ Python → Rust:
- Python: คุณสามารถ `try/except` ได้แทบทุกที่ และเลือก “กลืน error” เพื่อให้โปรแกรมวิ่งต่อ
- Rust: ภาษาอยากให้คุณ “ตัดสินใจอย่างชัดเจน” ว่า error จะถูกส่งต่อ (`return Err`) หรือถูกแปลงเป็นค่าทดแทน (fallback) แบบมีเหตุผล

คำศัพท์ 2 ตัวที่ต้องคุ้น:
- `Option<T>`: “อาจมีค่า / อาจไม่มีค่า” (ไม่มี error payload)
- `Result<T, E>`: “สำเร็จ / ล้มเหลว” (มี error payload)

เป้าหมายบทนี้:
- เห็นว่า `Option`/`Result` เป็น “สัญญาใน type” ไม่ใช่แค่ pattern
- เข้าใจว่า `match` กับ `?` ทำให้ error path อ่านง่ายขึ้นยังไง
- แยกให้ได้ว่าเคสไหนควรเป็น `Option` และเคสไหนควรเป็น `Result`

อ้างอิงหลัก:
- TRPL: https://doc.rust-lang.org/book/

---

## 1) `Option<T>`: แทน `None`

`Option<T>` เหมาะกับเคสที่ “การไม่มีค่า” เป็นเรื่องปกติของโดเมน ไม่ใช่ความผิดพลาด

ตัวอย่างเชิงความหมาย:
- หา user จาก cache แล้วไม่เจอ → `None`
- parse query param ที่ optional → `None`

แต่ถ้าคุณต้องการบอกเหตุผลว่า “ทำไมถึงไม่มี” (format ผิด, permission ไม่พอ, I/O พัง)
มักจะเป็น `Result` มากกว่า

Python:
```py
value = None
```

Output (example):
```text
(no output — assignment only)
```

Rust:
```rs
let value: Option<i32> = None;
let value2: Option<i32> = Some(10);
```

Output (example):
```text
(no output — declarations only)
```

จัดการด้วย `match`:
```rs
fn main() {
    let v = Some(10);
    match v {
        Some(x) => println!("x={x}"),
        None => println!("no value"),
    }
}
```

Output (example):
```text
x=10
```

### 1.1 `if let` / `unwrap_or` (ทางลัดที่ใช้บ่อย)

`match` ชัดที่สุด แต่บางครั้ง verbose

```rs
let v = Some(10);
if let Some(x) = v {
    println!("x={x}");
}

let port: Option<u16> = None;
let port = port.unwrap_or(8080);
```

Output (example):
```text
(no output — snippets only)
```

ทิป (สำคัญ):
- `unwrap_or(...)` เหมาะกับ “fallback ที่ตั้งใจ”
- แต่ถ้า fallback แบบเงียบ ๆ ทำให้ bug หลุด ให้เปลี่ยนเป็น `Result` แล้ว error ให้ชัด

---

## 2) `Result<T, E>`: แทน success/fail

`Result<T, E>` เหมาะกับเคสที่ “ล้มเหลวคือความผิดพลาด” และคุณอยากเก็บรายละเอียดของ error ไว้

เทียบ mindset ที่เจอบ่อย:
- Python: บางทีเราเขียน `except Exception: return ...` เพื่อให้โค้ดไหลต่อ แต่ผลเสียคือ error หายไป และคุณอาจได้ data ที่ผิดเงียบ ๆ
- Rust: ให้คุณเลือกชัด ๆ ว่าจะ
  - คืน `Err(e)` เพื่อให้ caller ตัดสินใจต่อ (เหมาะกับ library/core logic)
  - หรือแปลงเป็น fallback ที่สมเหตุสมผล (มักอยู่ที่ boundary เช่น UI/CLI)

#### Python bug → Rust blocks: `except: pass` / กลืน error จน debug ไม่เจอ

รูปแบบบั๊กที่เจอประจำ:
- เกิด error จริง แต่โดนกลืน → ระบบ “เหมือนทำงานได้” แต่ state/ข้อมูลผิด

ตัวอย่าง (Python):
```py
def parse_i32_or_zero(text: str) -> int:
    try:
        return int(text)
    except Exception:
        # BUG: กลืนทุกอย่าง (รวมถึง bug ที่ไม่ใช่ parse)
        return 0

n = parse_i32_or_zero("oops")
print(n)  # 0
```

ใน Rust ถ้าคุณเลือกคืน `Result` คนเรียกต้องเห็น error path:
```rs
fn parse_i32(text: &str) -> Result<i32, std::num::ParseIntError> {
    text.parse::<i32>()
}
```

แนวปฏิบัติที่เวิร์ค:
- core logic คืน `Result` เพื่อไม่กลบ error
- จุด boundary (เช่น CLI) ค่อย map/format/log แล้วเลือก exit/fallback แบบตั้งใจ

Python:
```py
text = "42"
try:
    n = int(text)
except ValueError:
    n = 0
print(n)
```

Output (example):
```text
42
```

Rust:
```rs
fn parse_i32(text: &str) -> Result<i32, std::num::ParseIntError> {
    text.parse::<i32>()
}

fn main() {
    match parse_i32("42") {
        Ok(n) => println!("{n}"),
        Err(e) => eprintln!("parse failed: {e}"),
    }
}
```

Output (example):
```text
42
```

### 2.1 `Ok/Err` เป็น “ข้อมูล” ไม่ใช่ “ข้อยกเว้น”

สิ่งที่ต่างจาก Python คือ Rust ทำให้ error path เป็นค่าที่จับต้องได้:
- คุณ map/แปลง/ส่งต่อได้เหมือนข้อมูลอื่น
- และ type system บังคับให้คนเรียก “เลือก” ว่าจะ handle ยังไง

---

## 3) `?` operator: เขียนให้สั้นโดยไม่กลบ error

`?` คือเครื่องมือที่ทำให้ Rust error-handling “อ่านลื่น” โดยยังคงความชัดของ error path

แปลแบบตรงไปตรงมา:
- ถ้าบรรทัดนี้ได้ `Ok(x)` → เอา `x` ไปใช้ต่อ
- ถ้าบรรทัดนี้ได้ `Err(e)` → return `Err(e)` ออกไปทันที

สังเกตว่า `?` ไม่ได้ “กลืน error” ตรงกันข้าม มันทำให้ error “ไหลขึ้นไป” ได้สะอาดขึ้น

```rs
fn parse_i32(text: &str) -> Result<i32, std::num::ParseIntError> {
    let n = text.parse::<i32>()?;
    Ok(n)
}
```

Output (example):
```text
(no output — function definition only)
```

ถ้าใช้ `?` ใน `main`:
```rs
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    println!("{n}");
    Ok(())
}
```

Output (example):
```text
42
```

### 3.1 ทำไม `main` คืน `Result` แล้วดี

Python มักมี:
- `if __name__ == "__main__": main()` แล้วให้ exception หลุดไป (หรือจับแบบกว้าง)

Rust ที่ทำงานจริงมัก:
- ทำ core logic ให้คืน `Result`
- แล้วให้ `main` เป็น “จุดตัดสินใจ” ว่าจะ log/exit ยังไง

ข้อดี:
- error message ชัดขึ้น
- exit code คุมได้
- ไม่ต้องกระจาย `try/except` ทั่วโปรเจกต์

---

## 4) ออกแบบ error แบบ Rust-ish (เริ่มง่ายก่อน)

แนวคิด:
- library function ควรคืน `Result<T, E>`
- layer ขอบระบบ (I/O, network, parsing) ควร convert error ให้อ่านง่ายขึ้น

เริ่มง่าย:
- ใช้ `Box<dyn std::error::Error>` สำหรับโค้ดเล็ก/ตัวอย่าง
- โตขึ้นค่อยทำ `enum AppError` (เพื่อให้ error มีโครงสร้าง และ match ได้)

หลักคิดสำคัญ:
- อย่า “กลืน error” โดยไม่มีเหตุผล
- ถ้าจะ fallback ให้ทำแบบตั้งใจและชัดเจน (เช่น `unwrap_or(default)` เฉพาะจุดที่ UX ต้องการ)

---

## 5) เทียบกับแนว error logging แบบ Python

Python:
```text
(แนวคิด) บางทีมีกลไก global excepthook เขียน stacktrace ลงไฟล์
```

Rust:
```text
(แนวคิด) ทำได้เหมือนกัน แต่ไม่ควรพึ่ง global catch-all อย่างเดียว
(แนวคิด) ให้ return Result แล้วค่อยเลือกว่าจะ log/exit ยังไงใน main
```

ทิป practical:
- ใช้ `eprintln!` สำหรับ error (stderr)
- ใช้ `println!` สำหรับ output ปกติ (stdout)

---

## 6) แบบฝึกหัด

1) เขียน `fn read_text(path: &str) -> Result<String, std::io::Error>`
2) เขียน `fn maybe_port(s: &str) -> Option<u16>` ที่คืน `None` ถ้า parse ไม่ผ่าน
3) สร้าง `enum Action` แล้วเขียน `fn parse_action(s: &str) -> Result<Action, String>` (error message เป็น string ก็พอ)

ถ้าทำข้อ 3 แล้วอยากต่อยอด:
- แทนที่จะคืน `String` ลองทำ `enum ParseError` (จะเริ่มเห็นพลังของ “error เป็นข้อมูล”)
