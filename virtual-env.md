# Python Virtual Environment

**Virtual Environment (venv)** คือสภาพแวดล้อม Python แบบแยกส่วนสำหรับแต่ละโปรเจกต์ ทำให้แพ็กเกจ (library) ของแต่ละโปรเจกต์ไม่ปะปนกัน

---

## 1. ทำไมต้องใช้ Virtual Environment?

ลองนึกภาพว่าเรามี 2 โปรเจกต์:

- โปรเจกต์ A ต้องใช้ `Flask 2.0`
- โปรเจกต์ B ต้องใช้ `Flask 3.0`

ถ้าติดตั้งแพ็กเกจรวมกันทั้งเครื่อง (global) จะมีได้แค่เวอร์ชันเดียว ทำให้ชนกัน

**venv ช่วยแก้ปัญหานี้** โดยสร้าง "กล่อง" แยกให้แต่ละโปรเจกต์ มีแพ็กเกจและเวอร์ชันของตัวเอง

| ปัญหา | ผลที่ได้จาก venv |
| --- | --- |
| แพ็กเกจชนเวอร์ชันกัน | แต่ละโปรเจกต์มีเวอร์ชันของตัวเอง |
| ลบโปรเจกต์แล้วเครื่องรก | ลบโฟลเดอร์ venv ทิ้งได้เลย |
| ส่งงานให้คนอื่นรันต่อไม่ได้ | มี `requirements.txt` ติดตั้งซ้ำได้ |

---

## 2. สร้าง Virtual Environment

ใช้โมดูล `venv` ที่ติดมากับ Python อยู่แล้ว (Python 3.3+)

```bash
# รูปแบบ: python -m venv <ชื่อโฟลเดอร์>
python -m venv venv
```

- คำสั่งนี้สร้างโฟลเดอร์ชื่อ `venv` ขึ้นมา
- นิยมตั้งชื่อว่า `venv` หรือ `.venv`
- บางเครื่องใช้ `python3` แทน `python`

```bash
python3 -m venv venv
```

---

## 3. เปิดใช้งาน (Activate)

ต้อง **activate** ก่อนทุกครั้งที่จะทำงานในโปรเจกต์

```bash
# macOS / Linux
source venv/bin/activate

# Windows (Command Prompt)
venv\Scripts\activate

# Windows (PowerShell)
venv\Scripts\Activate.ps1
```

เมื่อ activate สำเร็จ จะเห็น `(venv)` นำหน้าบรรทัดคำสั่ง:

```bash
(venv) user@computer:~/project$
```

> ถ้าเห็น `(venv)` แปลว่าตอนนี้กำลังใช้ Python ในกล่องนี้อยู่

---

## 4. ปิดการใช้งาน (Deactivate)

```bash
deactivate
```

`(venv)` จะหายไป กลับมาใช้ Python ของเครื่องตามปกติ

---

## 5. ติดตั้งและจัดการแพ็กเกจด้วย pip

หลัง activate แล้ว ติดตั้งแพ็กเกจได้เลย แพ็กเกจจะถูกเก็บไว้ในโฟลเดอร์ `venv` เท่านั้น

```bash
# ติดตั้งแพ็กเกจ
pip install flask

# ติดตั้งเวอร์ชันที่ระบุ
pip install flask==3.0.0

# อัปเกรดแพ็กเกจ
pip install --upgrade flask

# ลบแพ็กเกจ
pip uninstall flask

# ดูรายชื่อแพ็กเกจที่ติดตั้ง
pip list
```

---

## 6. requirements.txt (สำคัญมาก)

ไฟล์ `requirements.txt` คือ "รายชื่อแพ็กเกจ" ของโปรเจกต์ ใช้เพื่อให้คนอื่น (หรือเครื่องอื่น) ติดตั้งแพ็กเกจชุดเดียวกันได้

```bash
# บันทึกรายชื่อแพ็กเกจปัจจุบันลงไฟล์
pip freeze > requirements.txt

# ติดตั้งทุกแพ็กเกจจากไฟล์ (ตอนรับงานต่อ / ย้ายเครื่อง)
pip install -r requirements.txt
```

ตัวอย่างเนื้อหาใน `requirements.txt`:

```text
Flask==3.0.0
requests==2.31.0
python-dotenv==1.0.0
```

---

## 7. ขั้นตอนการทำงานจริง (Workflow)

ลำดับที่ใช้ทุกครั้งเมื่อเริ่มโปรเจกต์ใหม่:

```bash
# 1) สร้าง venv
python -m venv venv

# 2) เปิดใช้งาน
source venv/bin/activate        # macOS / Linux

# 3) ติดตั้งแพ็กเกจที่ต้องใช้
pip install flask

# 4) บันทึกรายชื่อแพ็กเกจ
pip freeze > requirements.txt

# 5) ทำงาน / เขียนโค้ด ...

# 6) เลิกงานก็ปิด
deactivate
```

เมื่อมีคนรับงานต่อ:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## 8. ใช้ร่วมกับ Git

**ห้าม** เอาโฟลเดอร์ `venv` ขึ้น Git (มันใหญ่และเฉพาะเครื่อง) ให้ใส่ใน `.gitignore` แทน

`.gitignore`:

```text
venv/
.venv/
__pycache__/
*.pyc
.env
```

> ขึ้น Git แค่ `requirements.txt` ก็พอ คนอื่นเอาไปติดตั้งซ้ำเองได้

---

## 9. ปัญหาที่เจอบ่อย

| ปัญหา | สาเหตุ / วิธีแก้ |
| --- | --- |
| พิมพ์ `pip install` แล้วลงผิดที่ | ลืม activate — ดูว่ามี `(venv)` หรือยัง |
| PowerShell รัน activate ไม่ได้ | รัน `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `python` ไม่เจอ | ลองใช้ `python3` แทน |
| อยากลบ venv | ลบโฟลเดอร์ `venv` ทิ้งได้เลย ไม่กระทบเครื่อง |
| ย้ายโฟลเดอร์ venv แล้วพัง | venv ย้ายที่ไม่ได้ — ให้สร้างใหม่ |

---

## สรุปสิ่งที่ต้องจำ

| งาน | คำสั่ง |
| --- | --- |
| สร้าง venv | `python -m venv venv` |
| เปิดใช้งาน (Mac/Linux) | `source venv/bin/activate` |
| เปิดใช้งาน (Windows) | `venv\Scripts\activate` |
| ปิดใช้งาน | `deactivate` |
| ติดตั้งแพ็กเกจ | `pip install <ชื่อ>` |
| ดูแพ็กเกจ | `pip list` |
| บันทึกรายชื่อ | `pip freeze > requirements.txt` |
| ติดตั้งจากไฟล์ | `pip install -r requirements.txt` |

### ขั้นถัดไปที่ควรเรียน

- **python-dotenv** — จัดการค่าลับ (API key) ผ่านไฟล์ `.env`
- **pip-tools** — จัดการ dependency ให้แม่นยำขึ้น
- **Poetry / uv** — เครื่องมือจัดการ venv + แพ็กเกจสมัยใหม่
