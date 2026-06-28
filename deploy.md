# การ Deploy เว็บไซต์

**Deploy** คือการนำเว็บที่เราพัฒนาเสร็จแล้วขึ้นไปไว้บนเซิร์ฟเวอร์ออนไลน์ เพื่อให้คนทั่วไปเข้าถึงผ่านอินเทอร์เน็ตได้

เอกสารนี้แบ่งเป็น 2 แบบที่ใช้บ่อย:

| วิธี | เหมาะกับ | ราคา |
| --- | --- | --- |
| **GitHub Pages** | เว็บ static (HTML, CSS, JS) ไม่มีฝั่งเซิร์ฟเวอร์ | ฟรี |
| **GCP Cloud Run** | เว็บที่มีฝั่งเซิร์ฟเวอร์ เช่น Flask, API | จ่ายตามใช้จริง (มีโควต้าฟรี) |

> หลักการเลือก: ถ้าเว็บมีแค่ไฟล์ HTML/CSS/JS ธรรมดา → ใช้ GitHub Pages
> ถ้าเว็บมี Python/Flask, ฐานข้อมูล, หรือ logic ฝั่งเซิร์ฟเวอร์ → ใช้ Cloud Run

---

## ส่วนที่ 1: GitHub Pages

GitHub Pages คือบริการ host เว็บ **static ฟรี** จาก GitHub เหมาะกับเว็บที่เป็น HTML/CSS/JS ล้วน เช่น เว็บ portfolio, landing page, เอกสาร, เว็บที่ทำด้วย Bootstrap/Tailwind

> ข้อจำกัด: รันโค้ดฝั่งเซิร์ฟเวอร์ไม่ได้ (ไม่มี Python, PHP, ฐานข้อมูล) — ถ้าต้องการส่วนนั้นให้ข้ามไปอ่านส่วน Cloud Run

### 1. เตรียมไฟล์

โครงสร้างโปรเจกต์ตัวอย่าง:

```text
my-website/
├── index.html      # หน้าหลัก (ต้องชื่อ index.html)
├── style.css
└── script.js
```

> ไฟล์หน้าแรก **ต้องชื่อ `index.html`** และอยู่ที่ระดับบนสุด (root) ของ repo

### 2. สร้าง Repository บน GitHub แล้ว push ขึ้นไป

```bash
# ในโฟลเดอร์โปรเจกต์
git init
git add .
git commit -m "first commit"

# เชื่อมกับ repo บน GitHub (เปลี่ยน URL เป็นของตัวเอง)
git branch -M main
git remote add origin https://github.com/USERNAME/my-website.git
git push -u origin main
```

> ทบทวนคำสั่ง git พื้นฐานได้ที่ไฟล์ `พื้นฐานการใช้งาน-git.md`

### 3. เปิดใช้งาน GitHub Pages

1. เข้าไปที่หน้า repository บน GitHub
2. กดแท็บ **Settings**
3. เมนูซ้าย เลือก **Pages**
4. หัวข้อ **Branch** เลือก `main` และโฟลเดอร์ `/ (root)`
5. กด **Save**

รอประมาณ 1–2 นาที เว็บจะออนไลน์ที่:

```text
https://USERNAME.github.io/my-website/
```

### 4. อัปเดตเว็บ

แค่ push โค้ดใหม่ขึ้นไป GitHub Pages จะอัปเดตอัตโนมัติ

```bash
git add .
git commit -m "update content"
git push
```

### 5. (ทางเลือก) Deploy อัตโนมัติด้วย GitHub Actions

ถ้าเว็บใช้ build tool เช่น Vite, React, หรือ Tailwind ที่ต้อง compile ก่อน ให้ใช้ GitHub Actions ช่วย build แล้ว deploy ให้อัตโนมัติ

สร้างไฟล์ `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build        # สร้างโฟลเดอร์ dist/
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist            # โฟลเดอร์ผลลัพธ์ของ build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

> อย่าลืมตั้งค่าใน Settings → Pages → Source ให้เป็น **GitHub Actions**

---

## ส่วนที่ 2: GCP Cloud Run

**Cloud Run** คือบริการของ Google Cloud ที่รัน **container** ให้เราโดยไม่ต้องดูแลเซิร์ฟเวอร์เอง (serverless) เหมาะกับ Flask, FastAPI, Node.js หรือแอปอะไรก็ได้ที่ใส่ใน Docker ได้

จุดเด่น:
- จ่ายเฉพาะตอนมีคนเรียกใช้ (ไม่มีคนเข้า = ไม่เสียเงิน, scale ลงเหลือ 0 ได้)
- รองรับ HTTPS อัตโนมัติ
- Scale ขึ้น-ลงตามจำนวนผู้ใช้เอง

### 1. สิ่งที่ต้องเตรียม

1. บัญชี Google Cloud + สร้าง **Project** ([console.cloud.google.com](https://console.cloud.google.com))
2. เปิดใช้งาน **Billing** (มีโควต้าฟรีให้)
3. ติดตั้ง **gcloud CLI** ([cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install))
4. ติดตั้ง **Docker** (ถ้าจะ build เอง — แต่วิธีในเอกสารนี้ให้ Cloud Build ช่วย build ได้โดยไม่ต้องมี Docker)

### 2. เตรียมแอป Flask

โครงสร้างโปรเจกต์:

```text
my-flask-app/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

`app.py` — จุดสำคัญคือต้องอ่าน **PORT** จาก environment variable ที่ Cloud Run ส่งมาให้:

```python
import os
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Cloud Run!"

if __name__ == "__main__":
    # Cloud Run จะกำหนด PORT มาให้ผ่าน environment variable
    port = int(os.environ.get("PORT", 8080))
    app.run(host="0.0.0.0", port=port)
```

> ต้องใช้ `host="0.0.0.0"` ไม่งั้น container จะรับ request จากภายนอกไม่ได้

`requirements.txt`:

```text
flask
gunicorn
```

> ตอน production ควรใช้ **gunicorn** เป็นตัวรันแทน `app.run()` เพราะรองรับหลาย request พร้อมกันได้ดีกว่า

### 3. สร้าง Dockerfile

`Dockerfile` คือสูตรบอกวิธีสร้าง container ของแอปเรา:

```dockerfile
# ใช้ Python เวอร์ชันเล็ก
FROM python:3.12-slim

# โฟลเดอร์ทำงานใน container
WORKDIR /app

# ติดตั้ง dependencies ก่อน (ใช้ cache ได้ดีกว่า)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# คัดลอกโค้ดทั้งหมดเข้าไป
COPY . .

# รันด้วย gunicorn — Cloud Run ส่ง $PORT มาให้
# app:app หมายถึง ไฟล์ app.py ตัวแปรชื่อ app
CMD exec gunicorn --bind :$PORT --workers 1 --threads 8 app:app
```

`.dockerignore` — ไม่ต้องเอาไฟล์พวกนี้เข้า container:

```text
venv/
__pycache__/
*.pyc
.git/
.env
```

### 4. Deploy ขึ้น Cloud Run

ล็อกอินและตั้งค่า project ครั้งแรก:

```bash
# ล็อกอินเข้าบัญชี Google
gcloud auth login

# ตั้ง project ที่จะใช้ (ดู PROJECT_ID ได้จากหน้า console)
gcloud config set project YOUR_PROJECT_ID

# เปิดใช้งานบริการที่จำเป็น
gcloud services enable run.googleapis.com cloudbuild.googleapis.com
```

Deploy ด้วยคำสั่งเดียว (gcloud จะ build จาก Dockerfile ผ่าน Cloud Build แล้ว deploy ให้):

```bash
gcloud run deploy my-flask-app \
  --source . \
  --region asia-southeast1 \
  --allow-unauthenticated
```

อธิบาย option:

| Option | ความหมาย |
| --- | --- |
| `my-flask-app` | ชื่อ service |
| `--source .` | build จากโค้ดในโฟลเดอร์ปัจจุบัน |
| `--region asia-southeast1` | เลือก region (สิงคโปร์ ใกล้ไทยสุด) |
| `--allow-unauthenticated` | ให้คนทั่วไปเข้าได้โดยไม่ต้องล็อกอิน |

เมื่อ deploy เสร็จ จะได้ URL แบบนี้:

```text
https://my-flask-app-xxxxxxxx-as.a.run.app
```

### 5. อัปเดตแอป

แก้โค้ดเสร็จแล้วรันคำสั่ง deploy เดิมซ้ำได้เลย:

```bash
gcloud run deploy my-flask-app --source . --region asia-southeast1 --allow-unauthenticated
```

### 6. ตั้งค่า Environment Variables (ความลับ)

ถ้าแอปต้องใช้ค่าลับ เช่น API key, รหัสฐานข้อมูล ห้ามเขียนใส่โค้ดตรง ๆ ให้ส่งผ่าน env แทน:

```bash
gcloud run deploy my-flask-app \
  --source . \
  --region asia-southeast1 \
  --allow-unauthenticated \
  --set-env-vars "API_KEY=xxxx,DB_NAME=mydb"
```

ในโค้ด Python อ่านค่าด้วย:

```python
import os
api_key = os.environ.get("API_KEY")
```

> ถ้าแอปต่อกับ **Firestore** (ดูไฟล์ `การใช้งาน-firestore.md`) และอยู่ใน project เดียวกัน Cloud Run จะ authenticate ให้อัตโนมัติผ่าน service account ไม่ต้องตั้งค่า key เพิ่ม

### 7. ดู Log และจัดการ

```bash
# ดูรายชื่อ service ทั้งหมด
gcloud run services list

# ดู log แบบ real-time
gcloud run services logs read my-flask-app --region asia-southeast1

# ลบ service
gcloud run services delete my-flask-app --region asia-southeast1
```

> ดู log แบบหน้าเว็บได้ที่ Cloud Console → Cloud Run → เลือก service → แท็บ LOGS

---

## สรุปเปรียบเทียบ

| หัวข้อ | GitHub Pages | GCP Cloud Run |
| --- | --- | --- |
| ประเภทเว็บ | static (HTML/CSS/JS) | มีฝั่งเซิร์ฟเวอร์ (Flask, API) |
| ราคา | ฟรี | จ่ายตามใช้ (มีฟรีโควต้า) |
| ฐานข้อมูล | ไม่ได้ | ได้ (เช่น Firestore) |
| วิธี deploy | push ขึ้น git | `gcloud run deploy` |
| HTTPS | มีให้ | มีให้ |
| เหมาะกับ | portfolio, landing page, เอกสาร | เว็บแอปจริง, API |

### Checklist ก่อน deploy

สำหรับ GitHub Pages:

- [ ] ไฟล์หน้าแรกชื่อ `index.html` อยู่ที่ root
- [ ] push ขึ้น branch `main` แล้ว
- [ ] เปิด Settings → Pages เรียบร้อย

สำหรับ Cloud Run:

- [ ] มี `Dockerfile` และ `requirements.txt`
- [ ] แอปอ่าน `PORT` จาก environment variable
- [ ] ใช้ `host="0.0.0.0"`
- [ ] ไม่ commit ไฟล์ลับ (`.env`) ขึ้น git
