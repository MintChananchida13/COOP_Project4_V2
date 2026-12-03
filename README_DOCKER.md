# รัน OCR Studio ด้วย Docker

## ไฟล์สำหรับส่งมอบเป็น ZIP

แนบ `project_frontend/`, `project_backend/`, `compose.yaml`, `scripts/postgres/`, `database_seed/` สำหรับจุด mount ของ Compose, ไฟล์ `*.example` และคู่มือ ถ้าเครื่องมือ ZIP ข้ามโฟลเดอร์ว่าง Compose มี bind mount สำหรับโฟลเดอร์นี้อยู่แล้ว ฐานข้อมูลใหม่เริ่มได้โดยไม่มี dump

ข้าม `.env` และ `.env.local` ทุกระดับ รวมถึง `.git/`, `.agents/`, `.codex/`, `.venv/`, `node_modules/`, `.next/`, ไฟล์ใน storage และ `database_seed/database.dump` หากส่งมอบเฉพาะซอร์สและคู่มือ ให้ส่งข้อมูลหรือ dump ที่ต้องย้ายแยกจาก ZIP ตามสิทธิ์ของผู้รับงาน

## 1. เปิดเว็บบนเครื่องปลายทาง

1. แตก ZIP หรือ clone repo ไปเครื่องปลายทาง
2. เปิด Docker Desktop แล้วรอให้ Docker Engine พร้อม
3. เปิด PowerShell ในโฟลเดอร์ที่มีไฟล์ `compose.yaml` แล้วรัน

   ```powershell
   docker compose up -d --build
   docker compose ps
   ```

4. เปิดเว็บที่ <http://localhost:3000>

คำสั่งนี้เปิด Frontend (Next.js), Backend (FastAPI) และ PostgreSQL ให้พร้อมกัน หน้าเว็บเรียก Backend ผ่าน `/backend` การเปิดเว็บใช้ได้ทันทีเมื่อทั้งสามบริการพร้อม ส่วน OCR ต้องเชื่อม Model Gateway ตามขั้นตอนด้านล่าง

### ค่าที่ต้องตั้งใน Docker

รันชุดหลักบนเครื่องตัวเองได้ด้วยค่าเริ่มต้นของ Compose หากต้องกำหนดค่าเอง ให้คัดลอก `env.compose.example` เป็น `.env` ข้าง `compose.yaml` แล้วตั้งเฉพาะรายการที่ใช้

| ค่า | ตั้งเมื่อ |
| --- | --- |
| `DATABASE_URL` | ใช้ PostgreSQL ที่จัดเตรียมแยกจาก Compose หากใช้บริการ `db` ที่ให้มาให้เว้นไว้ |
| `POSTGRES_PASSWORD` | ต้องการเปลี่ยนรหัสผ่านของ PostgreSQL ใน Compose ให้ตั้งก่อนสร้าง volume ครั้งแรก การแก้ค่านี้ภายหลังไม่เปลี่ยนรหัสผ่านในฐานข้อมูลเดิม |
| `GATEWAY_URL` | ต้องการใช้ Detection และ OCR ให้ใส่ URL ฐานที่ Backend เชื่อมถึงได้ |
| `MODEL_GATEWAY_API_KEY` | Gateway กำหนดให้ใช้ Bearer key |
| `EXTERNAL_OCR_ENCRYPTION_KEY` | ต้องการบันทึกคีย์ OCR ภายนอก ดูวิธีสร้างใน `project_backend/env.local.example` และเก็บค่าเดิมไว้สำหรับอ่านคีย์ที่เคยบันทึก |
| `WEB_BIND_ADDRESS`, `WEB_PORT` | ต้องการเปลี่ยน IP หรือพอร์ตเว็บจากค่าเริ่มต้น `127.0.0.1:3000` |

Frontend ใน Docker ใช้ `/backend` ผ่าน proxy ที่ Dockerfile ตั้งไว้ จึงเปิดเว็บได้โดยไม่ต้องสร้างไฟล์ env แยกให้ Frontend การใช้ PostgreSQL ใน Compose ไม่ต้องตั้งค่า Neon หรือ AWS และไม่ต้องใช้ `.env.local` ที่ root

หากรันแยกโดยไม่ใช้ Compose ดู [การตั้งค่า Backend และ Frontend สำหรับเครื่องนักพัฒนา](LOCAL_DEVELOPMENT.md) หลังตั้งค่าระบบแล้วให้ทำตาม [คู่มือตรวจรับด้วยมือ](docs/developer_handover/11_TESTING_DEPLOYMENT.md)

ตรวจ Backend ผ่าน proxy ของ Docker โดยใช้พอร์ตเว็บที่ตั้งไว้

```powershell
Invoke-RestMethod http://localhost:3000/backend/health
Invoke-RestMethod http://localhost:3000/backend/health/db
Invoke-RestMethod http://localhost:3000/backend/health/models
```

`/health/models` แสดงการตั้งค่า URL ให้ลอง Detection และ OCR จากหน้าเว็บเพื่อยืนยันว่า Gateway รับคำขอและประมวลผลได้

## 2. เชื่อม Model Gateway สำหรับ OCR

### ใช้ Gateway ที่มีอยู่แล้ว

ตั้งค่าในไฟล์ `.env` ข้าง `compose.yaml` โดยใช้ค่าของ Gateway จริง

```dotenv
GATEWAY_URL=https://gateway.example.com
MODEL_GATEWAY_API_KEY=your-gateway-key
```

ถ้า Gateway ต้องใช้คีย์ ให้ใช้ค่าเดียวกับที่ตั้งบน Gateway ตัว Backend อยู่ใน container จึงต้องใช้ URL ที่ container เชื่อมถึงได้ ถ้า Gateway อยู่บนเครื่องเดียวกันที่ใช้ Docker Desktop ให้ใช้ `host.docker.internal` พร้อมพอร์ตที่ Gateway เปิดรับ

หลังแก้ `.env` ให้รัน `docker compose up -d` อีกครั้งเพื่อให้ Backend ใช้ค่าใหม่

### รันโมเดลพร้อมเว็บบนเครื่องเดียวกัน

นำ `API_Service` และไฟล์ weights ไปด้วย โดยวางไฟล์ใน `API_Service/weights` ตามโครงสร้างของบริการโมเดล เครื่องปลายทางต้องมี NVIDIA GPU ที่ Docker ใช้งานได้

```powershell
docker compose -f compose.yaml -f compose.models.yaml --profile table-v2 --profile optional-paddle up -d --build
```

ชุดนี้ให้ Backend ใช้ `http://gateway:8000` โดยอัตโนมัติเมื่อไม่ได้กำหนด `GATEWAY_URL` ใน `.env` ใช้ชุด `-f` และ `--profile` เดิมเมื่อเรียก `ps`, `logs` หรือ `down` สำหรับชุดที่มีโมเดล

## คำสั่งที่ใช้บ่อย

| งาน | คำสั่ง |
| --- | --- |
| ดูสถานะ | `docker compose ps` |
| ดู log | `docker compose logs --tail 100 frontend backend db` |
| อัปเดตหลังแก้โค้ด | `docker compose up -d --build` |
| หยุดระบบ | `docker compose down` |

หากต้องเปิดเว็บให้เครื่องอื่นในเครือข่ายเข้าถึง ให้ตั้ง `WEB_BIND_ADDRESS=0.0.0.0` ใน `.env` แล้วรัน `docker compose up -d` อีกครั้ง พอร์ตเว็บตั้งได้ด้วย `WEB_PORT` ค่าเริ่มต้นคือ `3000`

## รัน User Flow Benchmark

วางไฟล์ทดสอบใน `benchmark/input` แล้วรันจากโฟลเดอร์หลัก

```powershell
docker compose --profile benchmark run --rm --build benchmark --repeats 1
```

Benchmark เปิด Chromium แบบไม่มีหน้าต่าง และบันทึก Excel ลง
`benchmark/output` บนเครื่อง ดูคำสั่งสำหรับชุดที่รันโมเดลด้วยใน
[คู่มือ Benchmark](benchmark/README.md)

## ข้อมูลเดิมและการย้ายเครื่อง

### ย้ายทั้งฐานข้อมูลจาก Neon

บนเครื่องใหม่ เปิด Docker Desktop แล้วรันจากโฟลเดอร์ที่ clone มา

```powershell
.\scripts\export_database.ps1
```

ใส่ Connection String แบบ Direct ของฐานข้อมูล Neon เมื่อระบบถาม คำสั่งจะ
export โครงสร้างครบทุกตารางและข้อมูลเดิมลง `database_seed/database.dump`
โดยเว้นข้อมูลใน `processing_logs` และ `processing_log_images` ตารางทั้งสอง
จะว่างหลัง restore ส่วนข้อมูลใน `ocr_jobs` และ `publish_jobs` ยังมาด้วย
Git จะข้ามไฟล์ dump ซึ่งอาจมีข้อมูลผู้ใช้ ให้เก็บไว้ในพื้นที่ส่วนตัว
หากมี dump ที่สร้างก่อนปรับเงื่อนไขนี้ ให้ย้ายไฟล์เดิมออกแล้ว export ใหม่
Compose ใช้บัญชี PostgreSQL
บนเครื่องเป็นเจ้าของตารางและใช้สิทธิ์ของเครื่องปลายทาง

ค่าเริ่มต้นใช้ PostgreSQL 16 หาก Neon ใช้รุ่นสูงกว่า ให้ตั้ง
`POSTGRES_IMAGE` ในไฟล์ `.env` ให้เป็นรุ่นเดียวกับ Neon ก่อน export และ
ก่อนสร้างฐานข้อมูลใน Docker เช่น `POSTGRES_IMAGE=postgres:17`

หลัง export เสร็จ ให้ตรวจว่า `DATABASE_URL` ในไฟล์ `.env` หรือ PowerShell
ไม่ได้ชี้ไป Neon แล้วรัน

```powershell
docker compose up -d --build
```

PostgreSQL จะกู้คืนไฟล์โดยอัตโนมัติเมื่อสร้าง volume ฐานข้อมูลใหม่
Backend จะรอจน PostgreSQL พร้อม หากเคยเปิดระบบและมี volume อยู่แล้ว ให้ใช้
ชื่อ Compose project ใหม่ เช่น `docker compose -p ocr-local up -d --build`
หลังจากหยุดบริการเดิมที่ใช้พอร์ตเดียวกัน การใช้ชื่อใหม่จะเก็บ volume เดิมไว้

รูปที่ฝังในฐานข้อมูลจะมาพร้อม dump ส่วนไฟล์บนดิสก์ใน
`project_backend/storage` และ `project_backend/app/storage` ให้คัดลอกแยก
ไปยัง volumes `backend-storage` และ `backend-app-storage` ตามลำดับ
ข้ามโฟลเดอร์ `project_backend/app/storage/processing_logs` ถ้าไม่ต้องการ
ย้ายไฟล์ภาพจากประวัติการประมวลผล
ถ้ามีคีย์ OCR ที่เข้ารหัสไว้ ให้ใช้ `EXTERNAL_OCR_ENCRYPTION_KEY` ค่าเดิม

สำหรับเครื่องที่เปิดให้คนอื่นใช้ ให้เปลี่ยนรหัสผ่านบัญชีเริ่มต้นและตั้ง `POSTGRES_PASSWORD` ก่อนเริ่มระบบครั้งแรก หากใช้ URL ฐานข้อมูลที่ Compose สร้างให้ ให้เลือกรหัสผ่านที่ใช้ใน URL ได้โดยตรง
