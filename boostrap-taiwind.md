# การใช้ Bootstrap และ Tailwind CSS

ทั้ง Bootstrap และ Tailwind เป็น **CSS Framework** ที่ช่วยให้เขียนหน้าตาเว็บได้เร็วขึ้น โดยไม่ต้องเขียน CSS เองทั้งหมด แต่แนวคิดต่างกัน

| | Bootstrap | Tailwind CSS |
| --- | --- | --- |
| แนวคิด | ให้ **คอมโพเนนต์สำเร็จรูป** (ปุ่ม, การ์ด, navbar) | ให้ **คลาสย่อย (utility)** มาประกอบเอง |
| ความเร็วเริ่มต้น | เร็วมาก ใช้คลาสเดียวจบ | ต้องประกอบหลายคลาส |
| ความยืดหยุ่น/ความแตกต่าง | หน้าตาคล้ายกันทุกเว็บ | ปรับแต่งได้อิสระ ดีไซน์ไม่ซ้ำใคร |
| เหมาะกับ | ทำงานเร็ว, prototype | งานที่ต้องการดีไซน์เฉพาะตัว |

> สรุปสั้น ๆ: **Bootstrap = เฟอร์นิเจอร์สำเร็จรูป** ส่วน **Tailwind = ตัวต่อเลโก้** ประกอบเองได้ทุกชิ้น

---

## ส่วนที่ 1: Bootstrap

## 1. การติดตั้ง (วิธีง่ายสุดด้วย CDN)

แค่วาง 2 บรรทัดนี้ในไฟล์ HTML ก็ใช้ได้เลย ไม่ต้องลงอะไรเพิ่ม

```html
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <!-- CSS ของ Bootstrap -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

  <h1>สวัสดี Bootstrap</h1>

  <!-- JS ของ Bootstrap (จำเป็นสำหรับ dropdown, modal ฯลฯ) -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

---

## 2. คอมโพเนนต์ที่ใช้บ่อย

### ปุ่ม (Button)

```html
<button class="btn btn-primary">ปุ่มหลัก</button>
<button class="btn btn-success">สำเร็จ</button>
<button class="btn btn-danger">อันตราย</button>
<button class="btn btn-outline-primary">ขอบอย่างเดียว</button>
```

สีที่ใช้ได้: `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark`

### การ์ด (Card)

```html
<div class="card" style="width: 18rem;">
  <img src="pic.jpg" class="card-img-top" alt="รูป">
  <div class="card-body">
    <h5 class="card-title">หัวข้อการ์ด</h5>
    <p class="card-text">ข้อความอธิบายสั้น ๆ</p>
    <a href="#" class="btn btn-primary">อ่านต่อ</a>
  </div>
</div>
```

### แถบเมนู (Navbar)

```html
<nav class="navbar navbar-expand-lg bg-dark navbar-dark">
  <div class="container">
    <a class="navbar-brand" href="#">โลโก้</a>
    <ul class="navbar-nav">
      <li class="nav-item"><a class="nav-link" href="#">หน้าแรก</a></li>
      <li class="nav-item"><a class="nav-link" href="#">เกี่ยวกับ</a></li>
    </ul>
  </div>
</nav>
```

### Alert (กล่องแจ้งเตือน)

```html
<div class="alert alert-success">บันทึกสำเร็จ!</div>
<div class="alert alert-danger">เกิดข้อผิดพลาด</div>
```

---

## 3. ระบบ Grid (จัดเลย์เอาต์)

Bootstrap แบ่งหน้าจอออกเป็น **12 คอลัมน์** เสมอ

```html
<div class="container">
  <div class="row">
    <div class="col-6">ครึ่งซ้าย (6/12)</div>
    <div class="col-6">ครึ่งขวา (6/12)</div>
  </div>

  <div class="row">
    <div class="col-md-4">1 ใน 3</div>
    <div class="col-md-4">1 ใน 3</div>
    <div class="col-md-4">1 ใน 3</div>
  </div>
</div>
```

- `container` = กรอบกึ่งกลางหน้า
- `row` = แถว
- `col-*` = คอลัมน์ (รวมกันใน 1 row ไม่ควรเกิน 12)
- `col-md-*` = ใช้ขนาดนี้เมื่อจอ **md ขึ้นไป** ถ้าจอเล็กกว่าจะเรียงลงล่างอัตโนมัติ

จุด breakpoint: `sm` (≥576px), `md` (≥768px), `lg` (≥992px), `xl` (≥1200px)

---

## ส่วนที่ 2: Tailwind CSS

## 4. การติดตั้ง (วิธีง่ายสุดด้วย CDN)

> CDN เหมาะกับการลองเล่น/เรียนรู้เท่านั้น โปรเจกต์จริงควรติดตั้งผ่าน npm

```html
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <h1 class="text-3xl font-bold text-blue-600">สวัสดี Tailwind</h1>
</body>
</html>
```

---

## 5. แนวคิด Utility Class

Tailwind ไม่มีคอมโพเนนต์สำเร็จรูป แต่ให้คลาสเล็ก ๆ มา **ประกอบเอง** หนึ่งคลาสทำหนึ่งหน้าที่

```html
<button class="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-700">
  ปุ่ม
</button>
```

อ่านทีละคลาส:

| คลาส | ความหมาย |
| --- | --- |
| `bg-blue-500` | พื้นหลังสีฟ้า (ความเข้ม 500) |
| `text-white` | ตัวอักษรสีขาว |
| `px-4` | padding ซ้าย-ขวา (4 = 1rem) |
| `py-2` | padding บน-ล่าง |
| `rounded` | มุมโค้ง |
| `hover:bg-blue-700` | ตอนเอาเมาส์ชี้ ให้พื้นเข้มขึ้น |

ค่าสี 50–950 ยิ่งเลขมากยิ่งเข้ม เช่น `blue-100` (อ่อน) → `blue-900` (เข้ม)

---

## 6. คลาสที่ใช้บ่อย (โกงไว้ดูเร็ว)

### ระยะห่าง (Spacing)

```html
<div class="m-4">margin รอบด้าน</div>
<div class="p-4">padding รอบด้าน</div>
<div class="mt-2 mb-6">margin บน 2 / ล่าง 6</div>
```

`m` = margin, `p` = padding ตามด้วยทิศ `t`(บน) `b`(ล่าง) `l`(ซ้าย) `r`(ขวา) `x`(ซ้ายขวา) `y`(บนล่าง)

### ตัวอักษร (Typography)

```html
<p class="text-sm">เล็ก</p>
<p class="text-xl font-bold">ใหญ่และหนา</p>
<p class="text-center text-gray-500">จัดกึ่งกลาง สีเทา</p>
```

### Flexbox (จัดของเป็นแถว)

```html
<div class="flex justify-between items-center gap-4">
  <span>ซ้าย</span>
  <span>ขวา</span>
</div>
```

- `flex` = เปิดโหมด flex
- `justify-between` = ดันออกหัวท้าย
- `items-center` = จัดกึ่งกลางแนวตั้ง
- `gap-4` = เว้นช่องระหว่างชิ้น

---

## 7. Responsive ใน Tailwind

ใส่ prefix ของขนาดจอไว้หน้าคลาส คลาสจะมีผล "เมื่อจอขนาดนั้นขึ้นไป"

```html
<!-- มือถือ = ตัวอักษรเล็ก, จอ md ขึ้นไป = ใหญ่ -->
<h1 class="text-lg md:text-3xl lg:text-5xl">หัวข้อ</h1>

<!-- มือถือเรียงลง, จอ md ขึ้นไปเรียงเป็นแถว -->
<div class="flex flex-col md:flex-row gap-4">
  <div>กล่อง 1</div>
  <div>กล่อง 2</div>
</div>
```

Prefix: `sm:` `md:` `lg:` `xl:` `2xl:` (แนวคิด **mobile-first** เขียนของมือถือก่อนเสมอ)

---

## 8. ตัวอย่างการ์ดเดียวกัน เทียบ 2 แบบ

**Bootstrap**

```html
<div class="card p-3 shadow-sm" style="width:18rem;">
  <h5 class="card-title">หัวข้อ</h5>
  <p class="card-text text-muted">คำอธิบาย</p>
  <button class="btn btn-primary">กดเลย</button>
</div>
```

**Tailwind**

```html
<div class="w-72 p-3 rounded-lg shadow-sm bg-white">
  <h5 class="text-lg font-bold">หัวข้อ</h5>
  <p class="text-gray-500">คำอธิบาย</p>
  <button class="mt-2 bg-blue-500 text-white px-4 py-2 rounded">กดเลย</button>
</div>
```

---

## สรุปสิ่งที่ต้องจำ

| งานที่ทำ | Bootstrap | Tailwind |
| --- | --- | --- |
| ปุ่ม | `btn btn-primary` | `bg-blue-500 text-white px-4 py-2 rounded` |
| จัดกึ่งกลางแนวนอน | `text-center` | `text-center` |
| ระยะห่าง | `p-3`, `m-2` | `p-3`, `m-2` |
| เลย์เอาต์ | `row` + `col-*` (12 คอลัมน์) | `flex` หรือ `grid` |
| Responsive | `col-md-*` | `md:` นำหน้าคลาส |

### เลือกอันไหนดี?

- อยากได้ **เร็ว หน้าตามาตรฐาน** → Bootstrap
- อยากได้ **ดีไซน์เฉพาะตัว คุมทุกพิกเซล** → Tailwind
- ไม่ควรใช้สองตัวพร้อมกันในโปรเจกต์เดียว (คลาสจะตีกัน)

### ขั้นถัดไปที่ควรเรียน

- **Tailwind ผ่าน npm + config** — ปรับ theme, สี, ฟอนต์เอง และลดขนาดไฟล์ (purge)
- **Bootstrap Modal / Dropdown** — คอมโพเนนต์ที่ต้องใช้ JavaScript
- **Flexbox & Grid** — พื้นฐาน CSS ที่อยู่เบื้องหลังทั้งสองตัว
- **DaisyUI / Flowbite** — ไลบรารีคอมโพเนนต์สำเร็จรูปที่ต่อยอดบน Tailwind
