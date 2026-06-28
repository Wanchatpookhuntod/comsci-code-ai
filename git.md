# พื้นฐานการใช้งาน Git

Git คือ **ระบบควบคุมเวอร์ชัน (Version Control System)** ที่ใช้ติดตามการเปลี่ยนแปลงของไฟล์ในโปรเจกต์ ช่วยให้ย้อนกลับไปเวอร์ชันก่อนหน้าได้ ทำงานร่วมกันเป็นทีมได้ และเก็บประวัติการแก้ไขทั้งหมดไว้

> Git = โปรแกรมบนเครื่องเรา | GitHub/GitLab = บริการเก็บโค้ดออนไลน์ (คนละอย่างกัน)

---

## 1. การติดตั้งและตั้งค่าครั้งแรก

ดาวน์โหลด Git จาก [git-scm.com](https://git-scm.com) แล้วตั้งค่าชื่อกับอีเมล (ทำครั้งเดียวพอ)

```bash
# ตรวจสอบว่าติดตั้งแล้วหรือยัง
git --version

# ตั้งชื่อและอีเมล (จะแสดงในประวัติการ commit)
git config --global user.name "ชื่อของคุณ"
git config --global user.email "you@example.com"

# ดูค่าที่ตั้งไว้ทั้งหมด
git config --list
```

---

## 2. เริ่มต้นใช้งานกับโปรเจกต์

มี 2 วิธี: สร้างใหม่ หรือ ดึงของที่มีอยู่แล้วมา

```bash
# วิธีที่ 1: สร้าง repository ใหม่ในโฟลเดอร์ปัจจุบัน
git init

# วิธีที่ 2: คัดลอก repository จากออนไลน์มาที่เครื่อง
git clone https://github.com/user/repo.git
```

`git init` จะสร้างโฟลเดอร์ซ่อนชื่อ `.git` ขึ้นมา ซึ่งเก็บประวัติทั้งหมดของโปรเจกต์

---

## 3. แนวคิดหลัก: 3 พื้นที่ของ Git

นี่คือหัวใจที่ต้องเข้าใจ ไฟล์จะเดินทางผ่าน 3 พื้นที่นี้

```text
Working Directory  →  Staging Area  →  Repository
   (แก้ไขไฟล์)         (git add)        (git commit)
```

- **Working Directory** = โฟลเดอร์ที่เราแก้ไขไฟล์จริง
- **Staging Area** = พื้นที่พักไฟล์ที่เลือกไว้ก่อน commit
- **Repository** = ที่เก็บประวัติถาวรหลังจาก commit แล้ว

---

## 4. คำสั่งพื้นฐานที่ใช้ทุกวัน

```bash
# ดูสถานะปัจจุบันว่าไฟล์ไหนเปลี่ยน
git status

# เพิ่มไฟล์เข้า staging area
git add ไฟล์.py        # ไฟล์เดียว
git add .              # ทุกไฟล์ที่เปลี่ยน

# บันทึกการเปลี่ยนแปลง (commit) พร้อมข้อความอธิบาย
git commit -m "อธิบายว่าทำอะไร"

# ดูประวัติการ commit
git log
git log --oneline      # แบบย่อ บรรทัดเดียวต่อ commit
```

> เคล็ดลับ: `git add` + `git commit` ทำพร้อมกันได้ด้วย `git commit -am "ข้อความ"` (เฉพาะไฟล์ที่เคย track แล้ว)

---

## 5. ดูความเปลี่ยนแปลง (diff)

```bash
# ดูว่าแก้อะไรไปบ้าง (ยังไม่ได้ add)
git diff

# ดูสิ่งที่อยู่ใน staging area แล้ว
git diff --staged
```

---

## 6. ไฟล์ .gitignore

ใช้บอก Git ว่าไฟล์ไหน **ไม่ต้องติดตาม** เช่น ไฟล์ลับ, ไฟล์ชั่วคราว, โฟลเดอร์ของ library

สร้างไฟล์ชื่อ `.gitignore` ที่ root ของโปรเจกต์:

```text
# Python
venv/
__pycache__/
*.pyc

# ไฟล์ลับ
.env

# ระบบปฏิบัติการ
.DS_Store
```

---

## 7. Branch (กิ่ง) — แยกงานออกมาทำ

Branch ช่วยให้เราพัฒนาฟีเจอร์ใหม่โดยไม่กระทบโค้ดหลัก เสร็จแล้วค่อยรวมกลับ

```bash
# ดู branch ทั้งหมด
git branch

# สร้าง branch ใหม่
git branch feature-login

# ย้ายไป branch อื่น
git checkout feature-login

# สร้าง + ย้ายไป branch ใหม่พร้อมกัน (นิยมใช้)
git checkout -b feature-login

# คำสั่งใหม่ (Git เวอร์ชันใหม่) ทำแบบเดียวกัน
git switch -c feature-login
```

---

## 8. Merge — รวม branch กลับ

```bash
# กลับมาที่ branch หลักก่อน
git checkout main

# รวม branch feature-login เข้ามา
git merge feature-login

# ลบ branch ที่รวมเสร็จแล้ว
git branch -d feature-login
```

> ถ้าแก้ไฟล์เดียวกันจนชนกัน จะเกิด **merge conflict** ต้องเปิดไฟล์มาแก้เอง แล้ว `git add` + `git commit` อีกครั้ง

---

## 9. ทำงานกับ Remote (GitHub)

```bash
# เชื่อม repository ในเครื่องกับ remote บน GitHub
git remote add origin https://github.com/user/repo.git

# ดู remote ที่เชื่อมไว้
git remote -v

# ส่งโค้ดขึ้น GitHub (ครั้งแรกใส่ -u เพื่อจำ branch)
git push -u origin main

# ครั้งต่อไปแค่
git push

# ดึงโค้ดล่าสุดจาก GitHub ลงมา
git pull
```

`git pull` = `git fetch` (ดึงข้อมูลมา) + `git merge` (รวมเข้า) ในคำสั่งเดียว

---

## 10. การย้อนกลับ / แก้ไขข้อผิดพลาด

```bash
# เอาไฟล์ออกจาก staging (ยกเลิก git add)
git restore --staged ไฟล์.py

# ทิ้งการแก้ไขในไฟล์ กลับไปเป็นเวอร์ชันล่าสุด
git restore ไฟล์.py

# แก้ข้อความ commit ล่าสุด
git commit --amend -m "ข้อความใหม่"

# ย้อนกลับไป commit เก่า (สร้าง commit ใหม่ที่ยกเลิกการเปลี่ยนแปลง — ปลอดภัย)
git revert <commit-id>
```

> ระวัง: `git reset --hard` จะลบการเปลี่ยนแปลงทิ้งถาวร ใช้เมื่อแน่ใจเท่านั้น

---

## สรุปสิ่งที่ต้องจำ

| สิ่งที่ต้องการทำ | คำสั่ง |
| --- | --- |
| เริ่มโปรเจกต์ใหม่ | `git init` |
| คัดลอกโปรเจกต์มา | `git clone <url>` |
| ดูสถานะ | `git status` |
| เลือกไฟล์เข้า staging | `git add .` |
| บันทึกการเปลี่ยนแปลง | `git commit -m "..."` |
| ดูประวัติ | `git log --oneline` |
| สร้าง+ย้าย branch | `git checkout -b ชื่อ` |
| รวม branch | `git merge ชื่อ` |
| ส่งขึ้น GitHub | `git push` |
| ดึงจาก GitHub | `git pull` |

### Workflow พื้นฐานที่ใช้บ่อยสุด

```bash
git add .
git commit -m "อธิบายงานที่ทำ"
git push
```

### ขั้นถัดไปที่ควรเรียน

- **Pull Request (PR)** — เสนอการเปลี่ยนแปลงให้ทีมรีวิวก่อนรวม
- **Git Stash** — พักงานที่ยังไม่เสร็จไว้ชั่วคราว
- **Rebase** — จัดประวัติ commit ให้เป็นเส้นตรงสวยงาม
- **Tag** — ติดป้ายเวอร์ชัน (เช่น v1.0.0)
