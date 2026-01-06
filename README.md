# Learn Rust From Python

> การเรียน Rust สำหรับคนที่รู้ Python — เปรียบเทียบ Python ↔ Rust แบบเข้าใจง่าย

[![Rust](https://img.shields.io/badge/Rust-1.70%2B-orange.svg)](https://www.rust-lang.org)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 📚 เกี่ยวกับชุดเอกสารนี้

ชุดเอกสารนี้ออกแบบมาเพื่อ **สอน Rust สำหรับคนที่รู้ Python** โดยเปรียบเทียบ Python ↔ Rust แบบเข้าใจง่าย เน้นการเรียนรู้ที่ **นำไปใช้ได้จริง** และเข้าใจ **mental model** ของ Rust ไม่ใช่แค่ syntax

### 🎯 เป้าหมายการเรียนรู้

หลังจากอ่านชุดเอกสารนี้ คุณจะสามารถ:

- ✅ ออกแบบโปรแกรมแบบ Rust ได้: owner/borrow/error path ชัด
- ✅ อ่าน compiler error แล้วแก้ได้เป็นขั้นตอน (ไม่เดา)
- ✅ แปลง data model จาก dict/list ไปเป็น struct/Vec/HashMap แบบไม่ปวด
- ✅ วางโครงโปรเจกต์ + workflow ให้ทำงานจริงได้ (`cargo check/fmt/clippy/test`)

## 📖 เนื้อหา (19 บท)

### พื้นฐาน (Mode A - ปูพื้น)
1. [Start Basic](01-start-basic.md) — setup, hello world, variables, ownership intro, Option/Result
2. [Ownership & Borrowing](02-ownership-and-borrowing.md) — แกนที่ทำให้ Rust แตกต่าง
3. [Error Handling](03-error-handling.md) — Option/Result, `?`, error types
4. [Collections & Data Modeling](04-collections-and-data-modeling.md) — dict/list → HashMap/Vec/struct

### โครงสร้างโปรเจกต์ (Mode B - ทำงานจริง)
5. [Modules & Project Structure](05-modules-project-structure.md) — monolith → mod/crate
6. [Tooling & Workflow](06-tooling-and-workflow.md) — cargo, fmt, clippy, test
9. [Config & Serde JSON](09-config-and-serde-json.md) — อ่าน JSON แบบค่อย ๆ tighten schema
10. [CLI Basics](10-cli-basics.md) — ทำ CLI แบบ Rust: parse → command enum → execute

### ขั้นสูง
7. [Shared State & Concurrency](07-shared-state-and-concurrency.md) — Arc/Mutex/RwLock
8. [Logging Design](08-logging-design.md) — log pipeline ที่แยก concerns
11. [Mini Projects](11-mini-projects.md) — mini exercises ที่ปลอดภัย
12. [Learning Playbook](12-learning-playbook.md) — playbook การเรียนต่อ

### พิเศษ
13. [Lifetimes Practical](13-lifetimes-practical.md) — lifetimes แบบใช้จริง
14. [Traits & Generics](14-traits-and-generics.md) — duck typing → trait bounds
15. [Iterators & Closures](15-iterators-and-closures.md) — map/filter/collect
16. [Testing & Debugging](16-testing-and-debugging.md) — test structure, assert
17. [Serde Advanced](17-serde-advanced.md) — serde ขั้นสูง
18. [Rust Macros](18-rust-macros.md) — macros แบบเข้าใจง่าย
19. [Production Hygiene](19-production-hygiene.md) — production: deps/secrets/config/logs

## 🚀 วิธีใช้เอกสาร

### อ่านตามลำดับเลขไฟล์ (00 → 19)
จะต่อเนื่องที่สุด เพราะบทถูกเรียงตาม "ลำดับที่สมองคนมาจาก Python มักสะดุด"

### อ่านแบบมีเป้าหมาย (3 โหมด)

**โหมด A: ปูพื้นให้เขียน Rust ได้เร็ว** (แนะนำสำหรับมือใหม่)
```
01 → 02 → 03 → 04
```

**โหมด B: ทำงานจริงแบบโปรเจกต์เล็ก** (เน้นใช้งาน)
```
05 → 06 → 10 → 09
```

**โหมด C: สะสมทักษะต่อเนื่อง** (แก้ตอนสะดุด)
```
12 — เปิดทันทีเมื่อเจอ borrow checker/compile error
11 — ฝึกแบบ "หนึ่งโปรเจกต์ = หนึ่ง crate"
```

## 💡 สิ่งที่ทำให้ชุดเอกสารนี้แตกต่าง

- ✍️ **เขียนเป็นภาษาไทย** — เข้าใจง่ายกว่าอ่านภาษาอังกฤษ
- 🔄 **เปรียบเทียบ Python ↔ Rust** — ช่วยให้เข้าใจ mental model ของ Rust
- 📊 **มีตัวอย่างโค้ดจริง** — ไม่ใช่แค่ทฤษฎี
- 🎯 **นำไปใช้ได้จริง** — เน้น pattern ที่ใช้ใน production
- 🔧 **เจาะจง** — เลี่ยงไปทางที่คน Python มักสะดุด

## 🛠️ เครื่องมือที่ต้องการ

```bash
# ติดตั้ง Rust toolchain
rustc --version
cargo --version

# สร้างโปรเจกต์แรก
cargo new hello_rust
cd hello_rust
cargo run
```

**เครื่องมือแนะนำ:**
- `rust-analyzer` — IDE extension (VS Code / IntelliJ IDEA)
- `cargo` — build/test/dependency manager
- `cargo check` — เช็คโค้ดเร็วโดยไม่ build

## 📖 อ้างอิง

- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rust Standard Library](https://doc.rust-lang.org/std/)

## 📝 License

MIT License — อนุญาตให้ใช้ได้ทั้งเชิงพาณิชย์และส่วนตัว

## 🤝 การมีส่วนร่วม

ถ้าต้องการมีส่วนร่วม หรือพบข้อผิดพลาด สามารถ:
- Open issue
- Pull request
- ติดต่อผ่านทาง GitHub

---

**สนุกกับการเรียน Rust!** 🦀
