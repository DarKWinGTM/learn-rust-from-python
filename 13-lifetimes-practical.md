# 13 — Lifetimes (Practical)

[TOC](00-toc.md) · [Prev](12-learning-playbook.md) · [Next](14-traits-and-generics.md)

Keywords: [lifetimes](13-lifetimes-practical.md), [ownership](02-ownership-and-borrowing.md), [borrowing](02-ownership-and-borrowing.md)

อ่านแบบคน Python:
- ถ้าอยากเอา “ภาพรวม” ก่อน: จำว่า lifetime ไม่ได้ยืดอายุข้อมูล—มันบอกความสัมพันธ์ของ reference
- ถ้าอยาก “ลงมือทำ”: ถ้าเริ่มงง ให้เปลี่ยนโจทย์เป็น “คืน owned (`String`) ได้ไหม” ก่อนค่อยกลับมาแก้ reference
- ถ้าติด: เปิด [12-learning-playbook.md](12-learning-playbook.md)

บทนี้อธิบาย `lifetime` แบบ “ใช้จริง” สำหรับคนมาจาก Python: ไม่ต้องท่อง syntax เยอะ แต่เข้าใจว่า Rust กำลังป้องกันอะไร และเราควรเลือก “ยืม” (`&T`) หรือ “ถือครอง” (`T`) ตอนไหน

แก่นของบทนี้:
- lifetime ไม่ได้ทำให้ข้อมูลอยู่ได้นานขึ้น มันแค่ “บอกความสัมพันธ์” ของ reference
- ถ้าอยากให้ข้อมูลอยู่ได้นานกว่า scope ปัจจุบัน → ให้คืน owned type (`String`, `Vec<T>`, ...)

---

## 1) Lifetime คืออะไร (แบบไม่เชิงทฤษฎี)

ใน Python เราแทบไม่คิดเรื่อง “reference นี้อยู่ได้นานแค่ไหน” เพราะ runtime/GC จัดการให้

ใน Rust: reference (`&T`) ต้อง **ไม่อยู่ยาวกว่า owner** ของข้อมูลนั้น
- owner ถูก drop แล้ว แต่เรายังถือ `&T` อยู่ → dangling reference
- Rust เลยบังคับให้ความสัมพันธ์นี้ “พิสูจน์ได้” ตอน compile

ให้มอง lifetime แบบง่าย ๆ ว่า:
- lifetime = ขอบเขตที่ reference **ยัง valid อยู่**

---

## 2) กฎทอง 2 ข้อ (จำแล้วแก้ปัญหาได้ 80%)

1) ถ้าฟังก์ชัน “รับ reference” แล้ว “คืน reference” → Rust ต้องรู้ว่า output ผูกกับ input ตัวไหน
2) ถ้าคุณอยากคืนค่าที่อยู่ได้นานกว่า scope ปัจจุบัน → **คืน owned type** เช่น `String`, `Vec<T>`

---

## 3) Lifetime elision: ทำไมหลายฟังก์ชันไม่ต้องเขียน `'a`

Rust มี “กฎเดา” (elision rules) ช่วยในเคสพื้นฐาน

### 3.1 ไม่คืน reference → มักไม่ต้องเขียน lifetime

```rs
fn len(s: &str) -> usize {
    s.len()
}
```

Output (example):
```text
(no output — function definition only)
```

เหตุผล: output ไม่ได้เป็น `&...` จึงไม่ต้องบอกความสัมพันธ์

### 3.2 คืน reference แต่มี input แค่ตัวเดียว → Rust เดาได้

```rs
fn first_char(s: &str) -> &str {
    s.get(0..1).unwrap_or("")
}
```

Output (example):
```text
(no output — function definition only)
```

มุมมองคน Python:
- คืน `&str` ที่ชี้เข้าไปใน `s`
- output ต้องผูกกับ input ตัวเดียวอยู่แล้ว

---

## 4) เคสคลาสสิก: คืน “หนึ่งในสอง input”

Python:

```py
def longer(a: str, b: str) -> str:
    return a if len(a) >= len(b) else b
```

Rust ต้องบอกว่า output ผูกกับ input ที่มี lifetime เดียวกัน:

```rs
fn longer<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}
```

Output (example):
```text
(no output — function definition only)
```

จุดสำคัญ:
- `'a` ไม่ได้ “ยืดอายุ” string
- `'a` แค่บอกว่า output จะ valid **ได้นานเท่ากับ** input ที่ยืมมา

---

## 5) เคสที่ Rust “ไม่ให้”: คืน reference ของข้อมูลที่สร้างในฟังก์ชัน

โค้ดแนวนี้ใช้ไม่ได้:

```rs
fn bad() -> &str {
    let s = String::from("hi");
    &s
}
```

Output (example):
```text
compile error (expected): cannot return reference to local variable `s`
```

เหตุผล: `s` ถูก drop ตอนจบฟังก์ชัน แต่เราพยายามคืน `&s`

แนวแก้ที่ตรงไปตรงมา: คืน owned

```rs
fn ok() -> String {
    String::from("hi")
}
```

Output (example):
```text
(no output — function definition only)
```

แนวทาง:
- “ถ้าฟังก์ชันสร้างค่าใหม่ขึ้นมาเอง” → มักต้องคืน owned

---

## 6) Lifetime กับหลาย input: output ผูกกับ input ตัวไหน?

บางครั้งคุณมี input หลายตัว แต่คืน reference ที่ผูกกับ “ตัวใดตัวหนึ่งแบบแน่นอน”

ตัวอย่าง: ฟังก์ชันนี้ “คืน a เสมอ” ดังนั้น output ผูกกับ `a` เท่านั้น

```rs
fn always_a<'a>(a: &'a str, _b: &str) -> &'a str {
    a
}
```

Output (example):
```text
(no output — function definition only)
```

นี่คือมุมคิดสำคัญ:
- lifetime annotation คือการอธิบาย “สัญญาของฟังก์ชัน”
- ถ้าสัญญาเป็น “คืนหนึ่งในสอง” → lifetime ต้องสะท้อนความสัมพันธ์นั้น

---

## 7) Struct ที่เก็บ reference (และทางเลือกที่ง่ายกว่า)

### 7.1 ถ้าจะเก็บ reference ใน struct → ต้องมี lifetime

```rs
struct View<'a> {
    name: &'a str,
}
```

Output (example):
```text
(no output — type definition only)
```

อ่านแบบง่าย:
- `View<'a>` บอกว่า `View` จะอยู่ได้ไม่เกิน owner ของ `name`

### 7.2 ทางเลือกที่มักง่ายกว่าในงานจริง: “รับยืม, เก็บ owned”

```rs
struct User {
    name: String,
}

impl User {
    fn new(name: &str) -> Self {
        Self { name: name.to_string() }
    }
}
```

Output (example):
```text
(no output — type/impl definition only)
```

เหตุผลว่าทำไมคนมาจาก Python ควรเริ่มแบบนี้:
- lifetime หายไปเกือบหมด
- state ชัด: struct เป็น owner ของข้อมูล

---

## 8) เวลาเจอ lifetime error: แก้ด้วย 4 คำถาม

1) เราพยายามคืน `&T` ทั้งที่ควรคืน `T` ไหม?
2) เราถือ reference นานเกินไปไหม (scope กว้างเกิน)?
3) เราเก็บ reference ใน struct ทั้งที่ควรเก็บ owned ไหม?
4) ถ้าต้องเก็บ reference จริง ๆ: owner อยู่ใน scope ที่ยาวพอไหม?

(โยงกับ playbook ใน `12-learning-playbook.md` ข้อ “ลด scope” และ “แยก parse/validate/run”)

---

## 9) แบบฝึกหัด (Exercises)

1) เขียน `fn first_line(s: &str) -> &str` ที่คืนบรรทัดแรก
- ใช้ `s.lines().next().unwrap_or("")`

2) แก้ฟังก์ชันให้ compile โดย “คืน owned”

```rs
fn greeting(name: &str) -> String {
    format!("hello {name}")
}
```

Output (example):
```text
(no output — function definition only)
```

3) ทำ `struct User` สองแบบ
- แบบ A เก็บ `name: String`
- แบบ B เก็บ `name: &str` แล้วใส่ lifetime ให้ถูก

4) (ท้าทาย) เขียน `fn longer_owned(a: &str, b: &str) -> String` ที่คืน `String` ของอันที่ยาวกว่า
- สังเกตว่าเคสนี้ “ไม่ต้องใช้ lifetime” เพราะคืน owned
