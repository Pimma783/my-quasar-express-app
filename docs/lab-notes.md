# Lab 1.1

เจ้าของโปรเจกต์: Phanusak Jongaksorn

## ขั้นตอนที่ทำ

1. สร้าง Quasar SPA ด้วย JavaScript, ESLint และ Prettier
2. เริ่ม Git ที่ root และ commit โครงสร้าง frontend
3. สร้าง repository ใหม่ในบัญชี Pimma783 และ push main
4. เพิ่ม Readme.txt บน GitHub แล้ว fetch และ merge กลับมา
5. สร้าง feature/quasar-version-control-page และเพิ่มหน้า Git และ Docker
6. เปิด Pull Request เพื่อตรวจโค้ดก่อน merge

## การตรวจสอบ

- npm ci --legacy-peer-deps สำเร็จ
- npm run lint ผ่าน
- npm run build ผ่าน

## Dockerfile

ใช้ Node 22 build และ Nginx เสิร์ฟ SPA พร้อม fallback routing
คัดลอก source ก่อน npm ci เพราะ postinstall ของ Quasar ต้องอ่าน config
เก็บ .dockerignore ใน Git และใช้ build context ./frontend จาก root

## ผลทดสอบ Docker

- Multi-stage build ผ่าน
- nginx -t ผ่าน
- HTTP หน้าแรกและ JavaScript assets ตอบ 200
- SPA fallback ส่ง index.html ได้
- docker run ที่พอร์ต 8081 ผ่าน แล้ว stop และ remove
- docker compose up และ down ผ่าน โดยเปิดบริการสุดท้ายที่พอร์ต 8080

เครือข่าย container เข้า npm registry timeout ในเครื่องนี้ จึง seed แคช npm ลง local builder image แล้ว build ด้วย --build-arg NODE_IMAGE=lab-npm-cache:local โดยยังรัน npm ci และ npm run build ภายใน Docker ครบ Default builder ใช้ node:22-bookworm-slim

- npm run dev และ HTTP ที่พอร์ต 9000 ผ่าน
