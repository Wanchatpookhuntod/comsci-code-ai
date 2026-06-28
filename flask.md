# พื้นฐาน Flask

Flask คือ **เว็บเฟรมเวิร์ก (web framework)** ขนาดเล็กของภาษา Python ใช้สร้างเว็บแอปและ Web API ได้ จุดเด่นคือเบา เรียนรู้ง่าย และยืดหยุ่น (เรียกว่า micro-framework)

---

## 1. การติดตั้ง

แนะนำให้สร้าง virtual environment ก่อน เพื่อแยกแพ็กเกจของแต่ละโปรเจกต์

```bash
# สร้าง virtual environment
python -m venv venv

# เปิดใช้งาน (macOS / Linux)
source venv/bin/activate

# เปิดใช้งาน (Windows)
venv\Scripts\activate

# ติดตั้ง Flask
pip install flask
```

---

## 2. แอปแรกสุด (Hello World)

```python
from flask import Flask

app = Flask(__name__)          # สร้างตัวแอป

@app.route("/")                # ผูก URL "/" เข้ากับฟังก์ชัน
def home():
    return "Hello, Flask!"

if __name__ == "__main__":
    app.run(debug=True)        # debug=True = รีโหลดอัตโนมัติ + แสดง error
```

รัน:

```bash
python app.py
```

เปิดเบราว์เซอร์ไปที่ `http://127.0.0.1:5000`

> `debug=True` เหมาะกับตอนพัฒนาเท่านั้น **ห้ามใช้ตอน production**

---

## 3. Route และ URL

`@app.route()` ใช้กำหนดว่า URL ไหนเรียกฟังก์ชันไหน

```python
@app.route("/about")
def about():
    return "About page"
```

### ส่งค่าผ่าน URL (Dynamic Route)

```python
@app.route("/user/<username>")
def show_user(username):
    return f"User: {username}"

@app.route("/post/<int:post_id>")   # ระบุชนิดข้อมูลได้
def show_post(post_id):
    return f"Post ID: {post_id}"
```

ชนิดที่ใช้บ่อย: `string` (ค่าเริ่มต้น), `int`, `float`, `path`

---

## 4. HTTP Methods (GET / POST)

```python
from flask import request

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        username = request.form["username"]   # ดึงค่าจากฟอร์ม
        return f"Welcome {username}"
    return "Please log in"
```

- **GET** = ขอข้อมูล (ค่าเริ่มต้น)
- **POST** = ส่งข้อมูลไปบันทึก/ประมวลผล

---

## 5. รับค่าจากผู้ใช้

```python
from flask import request

# Query string เช่น /search?q=python
@app.route("/search")
def search():
    keyword = request.args.get("q", "")   # ค่า default = ""
    return f"Searching: {keyword}"

# ข้อมูลจากฟอร์ม
name = request.form.get("name")

# ข้อมูล JSON (สำหรับ API)
data = request.get_json()
```

---

## 6. Template (HTML) ด้วย Jinja2

วางไฟล์ HTML ไว้ในโฟลเดอร์ชื่อ `templates/`

```text
project/
├── app.py
└── templates/
    └── index.html
```

```python
from flask import render_template

@app.route("/")
def home():
    return render_template("index.html", name="Flask", items=["a", "b", "c"])
```

`templates/index.html`:

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Hello {{ name }}</h1>      <!-- แสดงตัวแปร -->

    <ul>
    {% for item in items %}        <!-- วนลูป -->
        <li>{{ item }}</li>
    {% endfor %}
    </ul>

    {% if name %}                  <!-- เงื่อนไข -->
        <p>มีชื่อ</p>
    {% endif %}
</body>
</html>
```

ไฟล์ static (CSS, JS, รูป) วางไว้ในโฟลเดอร์ `static/`

---

## 7. คืนค่าเป็น JSON (ทำ API)

```python
from flask import jsonify

@app.route("/api/users")
def get_users():
    users = [
        {"id": 1, "name": "Ann"},
        {"id": 2, "name": "Bob"},
    ]
    return jsonify(users)
```

---

## 8. Redirect และ Error

```python
from flask import redirect, url_for, abort

@app.route("/old")
def old():
    return redirect(url_for("home"))   # ส่งไปหน้า home

@app.route("/secret")
def secret():
    abort(403)                          # ส่ง error 403

@app.errorhandler(404)                  # จัดการหน้า 404 เอง
def not_found(e):
    return "ไม่พบหน้านี้", 404
```

---

## 9. โครงสร้างโปรเจกต์ทั่วไป

```text
project/
├── app.py              # ไฟล์หลัก
├── requirements.txt    # รายชื่อแพ็กเกจ
├── static/             # CSS, JS, รูปภาพ
│   └── style.css
└── templates/          # ไฟล์ HTML
    └── index.html
```

สร้าง requirements.txt:

```bash
pip freeze > requirements.txt
```

---

## สรุปสิ่งที่ต้องจำ

| แนวคิด | คำสั่ง/สิ่งที่ใช้ |
| --- | --- |
| สร้างแอป | `app = Flask(__name__)` |
| ผูก URL | `@app.route("/path")` |
| รับค่า query | `request.args.get()` |
| รับค่าฟอร์ม | `request.form.get()` |
| แสดง HTML | `render_template()` |
| คืน JSON | `jsonify()` |
| เปลี่ยนหน้า | `redirect(url_for())` |
| รันแอป | `app.run(debug=True)` |

### ขั้นถัดไปที่ควรเรียน

- **Blueprint** — แบ่งโค้ดเป็นโมดูล
- **Flask-SQLAlchemy** — ต่อฐานข้อมูล
- **Flask-WTF** — จัดการฟอร์มและ validation
- **Flask-Login** — ระบบ login/authentication
