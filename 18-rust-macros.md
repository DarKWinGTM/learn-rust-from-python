# 18 — Rust Macros (เข้าใจ `println!` แบบไม่งง)

[TOC](00-toc.md) · [Prev](17-serde-advanced.md) · [Next](19-production-hygiene.md)

Keywords: [macros](18-rust-macros.md), [testing](16-testing-and-debugging.md), [tooling](06-tooling-and-workflow.md)

อ่านแบบคน Python:
- ถ้าอยากเอา “ภาพรวม” ก่อน: จำว่า `something!(...)` คือ macro และมันถูกขยายก่อน type check
- ถ้าอยาก “ลงมือทำ”: ลองทำให้ `println!` คอมไพล์พัง 1 ครั้ง แล้วอ่าน error (จะเห็นประโยชน์ทันที)
- ถ้าติด: เปิด [12-learning-playbook.md](12-learning-playbook.md)

บทนี้ออกแบบสำหรับคนเริ่มต้นที่เห็น `println!` แล้วสงสัยว่า “ทำไมมี `!`” และ macro คืออะไร

แก่นของบทนี้:
- `something!(...)` = เรียก macro (สังเกต `!`)
- macro ทำงานตอน compile-time โดยถูก “ขยาย (expand)” เป็นโค้ด Rust จริง
- หลัง expand แล้ว โค้ดที่ได้ยังโดนตรวจ type/borrow/check ตามปกติ

---

## 1) Macro คืออะไร (เทียบกับฟังก์ชันแบบง่าย)

### Function
- ทำงานกับ “ค่า” (values) ตอนโปรแกรมกำลังรัน (runtime)
- ตัวอย่าง: `s.len()`, `x + y`

### Macro
- ทำงานกับ “ชิ้นส่วนโค้ด” (tokens)
- สร้างโค้ดใหม่ตอน compile (ก่อนรัน)

จำง่าย: function ทำงานกับ values, macro ทำงานกับ code

---

## 2) Pipeline: macro ทำงานตรงไหน

มองเป็นขั้นตอนสั้น ๆ:

```text
Rust source
  ↓
Tokenizer (แยกเป็น tokens)
  ↓
Macro expansion  ← จุดที่ `println!`, `vec!`, `format!` ถูกขยาย
  ↓
Parsing (กลายเป็น AST)
  ↓
Type checking + borrow checking
  ↓
Codegen
```

จุดสำคัญ:
- macro expansion เกิดก่อน type checking
- แต่หลัง expand แล้ว โค้ดที่ได้ต้องถูกต้องเหมือนโค้ดที่คุณเขียนเอง

---

## 3) ทำไม `println!` ต้องเป็น macro

`println!` รองรับรูปแบบหลายแบบ เช่น:

```rs
println!("hi");
println!("x={}", 10);
println!("x={} y={}", 10, 20);
```

Output (example):
```text
hi
x=10
x=10 y=20
```

Macro ช่วยให้:
- เขียนสั้น (ไม่ต้องสร้าง string เองทุกครั้ง)
- ตรวจ “รูปแบบ” ได้ดีขึ้น เช่นจำนวน `{}` ต้องพอดีกับจำนวนค่า

ตัวอย่างที่ “คอมไพล์ไม่ผ่าน” (ช่วยกัน bug ตั้งแต่แรก):

```rs
fn main() {
    let x = 10;
    println!("x={} y={}", x);
}
```

Output (example):
```text
compile error (expected): placeholder 2 ช่อง แต่ส่งค่า 1 ตัว
```

---

## 4) Macro ที่ใช้บ่อย (เทียบกับ Python)

### 4.1 `println!` ↔ `print` + f-string

Python:

```py
x = 10
print(f"x={x}")
```

Rust:

```rs
fn main() {
    let x = 10;
    println!("x={}", x);
}
```

### 4.2 `format!` ↔ f-string / `.format()`

Python:

```py
name = "Rust"
s = f"hi {name}"
print(s)
```

Rust:

```rs
fn main() {
    let name = "Rust";
    let s = format!("hi {}", name);
    println!("{}", s);
}
```

### 4.3 `vec!` ↔ list literal (`[ ... ]`)

Python:

```py
v = [1, 2, 3]
print(v)
```

Rust:

```rs
fn main() {
    let v = vec![1, 2, 3];
    println!("{:?}", v);
}
```

### 4.4 `dbg!` ↔ `print(x)` เวลา debug

Python:

```py
x = 2 + 3
print(x)
```

Rust:

```rs
fn main() {
    let x = dbg!(2 + 3);
    dbg!(x);
}
```

Output (example):
```text
[src/main.rs:LINE] 2 + 3 = 5
[src/main.rs:LINE] x = 5
```

---

## 5) macro ใน Rust มีแบบไหนบ้าง (แค่รู้ภาพรวม)

```text
Rust macros
├─ Declarative (macro_rules!)
│  └─ เหมาะกับ “pattern → code” แบบตรงไปตรงมา
└─ Procedural (advanced)
   ├─ derive macros     ← `#[derive(Debug)]`
   ├─ attribute macros  ← `#[some_attr]`
   └─ function-like     ← `some_macro!(...)`
```

สำหรับผู้เริ่มต้น ให้จำว่า:
- `println!`, `vec!`, `format!` คือ macro แบบ function-like
- `#[derive(Debug)]` ก็เป็น macro (คนละชนิด/คนละระดับ)

---

## 6) เขียน macro เองแบบง่าย (ให้เห็นภาพ “รับโค้ด → สร้างโค้ด”)

### 6.1 macro แบบง่าย: เขียนสั้นลง

```rs
macro_rules! say_hi {
    ($name:expr) => {
        println!("hi {}", $name);
    };
}

fn main() {
    say_hi!("Rust");
}
```

Output (example):
```text
hi Rust
```

มุมมองคน Python:
- `$name:expr` คือ “รับนิพจน์ (expression) 1 ตัว”
- ข้างใน `{ ... }` คือโค้ดที่จะถูกสร้างแทนที่

### 6.2 macro ที่รับหลายค่า

```rs
macro_rules! log_kv {
    ($k:expr, $v:expr) => {
        println!("{}={}", $k, $v);
    };
}

fn main() {
    log_kv!("port", 8080);
    log_kv!("mode", "dev");
}
```

Output (example):
```text
port=8080
mode=dev
```

---

## 7) Macro ไม่ใช่ “ทางลัดข้ามการตรวจ”

macro ช่วยเขียน/สร้างโค้ด แต่โค้ดที่ได้ต้องผ่าน:
- type checking
- borrow checking
- lint (clippy)

ถ้า error มีข้อความประมาณ `in this macro invocation`:
- error เกิดในโค้ดที่ macro ขยายออกมา
- แต่ต้นตอเริ่มจากบรรทัดที่คุณเรียก macro นั่นเอง

---

## 8) แบบฝึกหัด (Exercises)

1) ลองเขียน `println!()` (ไม่มี arg) แล้วดูว่าเกิดอะไรขึ้น

2) ลองเขียนให้คอมไพล์พัง 1 ครั้ง แล้วอ่าน error:

```rs
fn main() {
    println!("{} {}", 1);
}
```

Output (example):
```text
compile error (expected): placeholder 2 ช่อง แต่ส่งค่า 1 ตัว
```

3) เขียน macro `shout!($s)` ให้พิมพ์ string ตัวพิมพ์ใหญ่ เช่น `"hi"` → `"HI"`
- Hint: ใช้ `.to_uppercase()` ในโค้ด Rust ที่ macro สร้าง

4) (ท้าทาย) ทำ macro `times!($n, $body)` ให้รัน `$body` ซ้ำ `$n` ครั้ง
