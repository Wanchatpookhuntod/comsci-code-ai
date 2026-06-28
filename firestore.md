# การใช้งาน Firestore

Cloud Firestore คือ **ฐานข้อมูลแบบ NoSQL** บนคลาวด์ของ Google (Firebase) เก็บข้อมูลเป็นเอกสาร (document) ไม่ใช่ตารางแถว-คอลัมน์แบบ SQL จุดเด่นคือ scale อัตโนมัติ ซิงก์ข้อมูลแบบ realtime ได้ และใช้ร่วมกับเว็บ/แอปมือถือได้ง่าย

> SQL = ตาราง (table) + แถว (row) | Firestore = คอลเลกชัน (collection) + เอกสาร (document)

---

## 1. โครงสร้างข้อมูลของ Firestore

Firestore เก็บข้อมูลเป็นลำดับชั้น: **Collection → Document → Field**

```text
users (collection)
 └── user_001 (document)
      ├── name:  "Ann"        ← field
      ├── age:   25
      └── orders (subcollection)
           └── order_01 (document)
```

- **Collection** = กล่องที่รวมเอกสารหลายอันไว้ด้วยกัน (เทียบได้กับ "ตาราง")
- **Document** = ข้อมูล 1 รายการ เก็บเป็นคู่ key-value (เทียบได้กับ "แถว")
- **Field** = ค่าข้อมูลภายในเอกสาร (เทียบได้กับ "คอลัมน์")
- **Subcollection** = คอลเลกชันที่ซ้อนอยู่ในเอกสารอีกที

---

## 2. การติดตั้งและเชื่อมต่อ

ใช้ผ่าน Python ด้วยไลบรารี `firebase-admin` (ฝั่งเซิร์ฟเวอร์)

```bash
pip install firebase-admin
```

ดาวน์โหลด **Service Account Key** (ไฟล์ JSON) จาก Firebase Console
> Project Settings → Service accounts → Generate new private key

```python
import firebase_admin
from firebase_admin import credentials, firestore

# เชื่อมต่อด้วย key ที่ดาวน์โหลดมา
cred = credentials.Certificate("serviceAccountKey.json")
firebase_admin.initialize_app(cred)

# สร้างตัวเชื่อมต่อ Firestore เอาไว้ใช้ทุกที่
db = firestore.client()
```

> ไฟล์ `serviceAccountKey.json` เป็นความลับ **อย่า commit ขึ้น Git** ให้ใส่ใน `.gitignore`

---

## 3. เพิ่มข้อมูล (Create)

```python
# วิธีที่ 1: กำหนด document id เอง
db.collection("users").document("user_001").set({
    "name": "Ann",
    "age": 25,
    "email": "ann@example.com"
})

# วิธีที่ 2: ให้ Firestore สุ่ม id ให้อัตโนมัติ
db.collection("users").add({
    "name": "Bob",
    "age": 30
})
```

- `set()` = กำหนด id เอง (ถ้ามี id ซ้ำจะ **เขียนทับ**)
- `add()` = ให้ระบบสร้าง id แบบสุ่มให้

---

## 4. อ่านข้อมูล (Read)

```python
# อ่านเอกสารเดียว
doc = db.collection("users").document("user_001").get()

if doc.exists:
    print(doc.to_dict())   # แปลงเป็น dict ของ Python
else:
    print("ไม่พบเอกสาร")

# อ่านทุกเอกสารในคอลเลกชัน
docs = db.collection("users").stream()
for d in docs:
    print(d.id, "=>", d.to_dict())
```

- `.get()` = ดึงข้อมูลครั้งเดียว
- `.stream()` = วนอ่านทุกเอกสาร
- `doc.exists` = เช็กว่ามีเอกสารอยู่จริงไหม
- `doc.to_dict()` = แปลงข้อมูลเป็น dictionary

---

## 5. แก้ไขข้อมูล (Update)

```python
user_ref = db.collection("users").document("user_001")

# แก้เฉพาะ field ที่ระบุ (field อื่นคงเดิม)
user_ref.update({
    "age": 26
})

# เพิ่ม field ใหม่ก็ใช้ update ได้เลย
user_ref.update({
    "city": "Bangkok"
})
```

> ต่างจาก `set()` ตรงที่ `update()` จะแก้เฉพาะ field ที่บอก ส่วน `set()` จะเขียนทับทั้งเอกสาร
>
> ถ้าอยากแก้บาง field แต่เก็บที่เหลือไว้ด้วย `set()` ให้ใส่ `merge=True`
>
> `user_ref.set({"age": 26}, merge=True)`

---

## 6. ลบข้อมูล (Delete)

```python
# ลบทั้งเอกสาร
db.collection("users").document("user_001").delete()

# ลบเฉพาะ field เดียว
from firebase_admin import firestore
db.collection("users").document("user_002").update({
    "city": firestore.DELETE_FIELD
})
```

> Firestore **ไม่ลบ subcollection ให้อัตโนมัติ** เมื่อลบเอกสารแม่ ต้องไล่ลบเอง

---

## 7. ค้นหาแบบมีเงื่อนไข (Query)

```python
# where(field, operator, value)
results = (
    db.collection("users")
    .where("age", ">=", 25)
    .stream()
)
for r in results:
    print(r.to_dict())

# เรียงลำดับ + จำกัดจำนวน
results = (
    db.collection("users")
    .order_by("age", direction=firestore.Query.DESCENDING)
    .limit(5)
    .stream()
)
```

operator ที่ใช้บ่อย: `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `array_contains`

```python
# ใส่หลายเงื่อนไขต่อกันได้
db.collection("users").where("age", ">=", 20).where("city", "==", "Bangkok").stream()
```

> ถ้า query ซับซ้อน Firestore อาจขอให้สร้าง **Composite Index** ก่อน โดยจะมีลิงก์ให้กดสร้างใน error message

---

## 8. ทำงานกับ Subcollection

```python
# เพิ่ม order ให้ user_001
db.collection("users").document("user_001") \
  .collection("orders").document("order_01").set({
      "product": "Keyboard",
      "price": 990
  })

# อ่าน order ทั้งหมดของ user_001
orders = (
    db.collection("users").document("user_001")
    .collection("orders").stream()
)
for o in orders:
    print(o.to_dict())
```

---

## 9. ฟังข้อมูลแบบ Realtime (Listener)

ข้อเด่นของ Firestore คือ "รู้ทันที" เมื่อข้อมูลเปลี่ยน

```python
def on_snapshot(docs, changes, read_time):
    for doc in docs:
        print("อัปเดต:", doc.to_dict())

# เริ่มฟังการเปลี่ยนแปลงของคอลเลกชัน
db.collection("users").on_snapshot(on_snapshot)
```

ทุกครั้งที่มีการเพิ่ม/แก้/ลบข้อมูล ฟังก์ชัน `on_snapshot` จะถูกเรียกอัตโนมัติ

---

## 10. ใช้งานคู่กับ Flask (ตัวอย่าง API)

```python
from flask import Flask, request, jsonify
from firebase_admin import credentials, firestore
import firebase_admin

cred = credentials.Certificate("serviceAccountKey.json")
firebase_admin.initialize_app(cred)
db = firestore.client()

app = Flask(__name__)

# ดึงผู้ใช้ทั้งหมด
@app.route("/users")
def get_users():
    docs = db.collection("users").stream()
    users = [{"id": d.id, **d.to_dict()} for d in docs]
    return jsonify(users)

# เพิ่มผู้ใช้ใหม่
@app.route("/users", methods=["POST"])
def add_user():
    data = request.get_json()
    db.collection("users").add(data)
    return jsonify({"message": "เพิ่มสำเร็จ"}), 201

if __name__ == "__main__":
    app.run(debug=True)
```

---

## สรุปสิ่งที่ต้องจำ

| สิ่งที่ต้องการทำ | คำสั่ง |
| --- | --- |
| เชื่อมต่อ | `db = firestore.client()` |
| เพิ่ม (กำหนด id) | `.document(id).set({...})` |
| เพิ่ม (สุ่ม id) | `.add({...})` |
| อ่านเอกสารเดียว | `.document(id).get()` |
| อ่านทั้งหมด | `.stream()` |
| แก้ไข | `.update({...})` |
| ลบ | `.delete()` |
| ค้นหา | `.where(field, op, value)` |
| เรียง/จำกัด | `.order_by()` / `.limit()` |
| ฟัง realtime | `.on_snapshot()` |

### ความต่างหลักจาก SQL ที่ควรจำ

- ไม่มี schema ตายตัว เอกสารแต่ละอันมี field ต่างกันได้
- ไม่มี `JOIN` ต้องออกแบบโครงสร้างให้อ่านง่ายตั้งแต่แรก
- คิดเงินตามจำนวนครั้งที่ อ่าน/เขียน/ลบ ไม่ใช่ตามขนาดข้อมูล

### ขั้นถัดไปที่ควรเรียน

- **Security Rules** — กำหนดสิทธิ์ว่าใครอ่าน/เขียนข้อมูลได้
- **Batch & Transaction** — เขียนหลายอย่างให้สำเร็จพร้อมกัน
- **Pagination** — แบ่งหน้าข้อมูลด้วย `start_after()`
- **Firebase Authentication** — ระบบล็อกอินที่ใช้คู่กับ Firestore
