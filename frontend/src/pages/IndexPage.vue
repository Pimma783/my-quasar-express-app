<template>
  <q-page padding>
    <div class="text-h4 q-mb-md">Version Control + Docker Demo (Quasar)</div>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Git Workflow (ตัวอย่างขั้นตอนทำงาน)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(step, index) in gitSteps" :key="index">
            <q-item-section avatar>
              <q-badge>{{ index + 1 }}</q-badge>
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ step.title }}</q-item-label>
              <q-item-label caption>{{ step.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card>
      <q-card-section>
        <div class="text-h6">Docker Concepts (สรุปสั้น ๆ)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(item, index) in dockerItems" :key="index">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>
    <q-card class="q-mt-md">
      <q-card-section>
        <div class="text-h6">Docker Quick Reference</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="item in dockerCommands" :key="item.command">
            <q-item-section>
              <q-item-label
                ><code class="docker-command">{{ item.command }}</code></q-item-label
              >
              <q-item-label caption>{{ item.description }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
const gitSteps = [
  {
    title: 'แก้โค้ด Quasar ใน src/',
    detail: 'เพิ่มหน้า / component ใหม่ เช่น IndexPage.vue, Layout ต่าง ๆ',
  },
  {
    title: 'ตรวจสอบสถานะไฟล์',
    detail: 'ใช้คำสั่ง `git status` ดูว่าไฟล์ไหนเปลี่ยนแปลงบ้าง',
  },
  {
    title: 'เพิ่มไฟล์เข้า staging',
    detail: 'ใช้ `git add .` หรือ `git add src/pages/IndexPage.vue`',
  },
  {
    title: 'สร้าง commit พร้อมข้อความแบบ Conventional Commits',
    detail: 'เช่น `feat: add Git workflow demo page`',
  },
  {
    title: 'push ขึ้น GitHub',
    detail: 'ใช้ `git push origin feature/quasar-demo` แล้วเปิด Pull Request',
  },
]

const dockerItems = [
  {
    title: 'Image',
    detail: 'แม่พิมพ์ของ container สร้างจาก Dockerfile เช่น image สำหรับ Quasar SPA',
  },
  {
    title: 'Container',
    detail: 'instance ของ image ที่กำลังรัน เช่น container ที่รัน Nginx เสิร์ฟไฟล์ของ Quasar',
  },
  {
    title: 'Volume',
    detail: 'ใช้เก็บข้อมูลถาวร เช่น log / ไฟล์ upload (frontend อาจไม่ใช้มากเท่า backend)',
  },
  {
    title: 'Network',
    detail: 'เชื่อม container ระหว่างกัน เช่น frontend คุยกับ backend ผ่าน network ของ Docker',
  },
]
const dockerCommands = [
  {
    command: 'docker build -t my-quasar-frontend:latest -f frontend/Dockerfile ./frontend',
    description: 'ใช้จากรากโปรเจกต์เมื่อต้องการสร้าง image ใหม่หลังแก้ไขโค้ดหน้าเว็บ',
  },
  {
    command:
      'docker run -d -p 8080:80 --name my-quasar-frontend-container my-quasar-frontend:latest',
    description:
      'ใช้เริ่ม container จาก image เพื่อเปิดหน้าเว็บที่ localhost:8080 โดยพอร์ตและชื่อ container ต้องว่าง',
  },
  {
    command: 'docker ps',
    description: 'ใช้ตรวจสอบ container ที่กำลังทำงาน รวมถึงสถานะและพอร์ตที่เปิดใช้งาน',
  },
  {
    command: 'docker stop my-quasar-frontend-container',
    description: 'ใช้หยุด container ที่รันด้วย docker run เพื่อคืนพอร์ต 8080 ก่อนรันด้วย Compose',
  },
  {
    command: 'docker compose up -d --build',
    description: 'ใช้จากรากโปรเจกต์เพื่อ build image และเริ่มบริการตามไฟล์ Compose ในเบื้องหลัง',
  },
  {
    command: 'docker compose logs frontend',
    description: 'ใช้ดูบันทึกของบริการ frontend เมื่อต้องการตรวจสอบการทำงานหรือหาสาเหตุที่เปิดเว็บไม่ได้',
  },
  {
    command: 'docker compose down',
    description: 'ใช้หยุดและลบ container กับเครือข่ายที่ Compose สร้าง เมื่อเลิกใช้งานโปรเจกต์',
  },
]
</script>

<style scoped>
.docker-command {
  overflow-wrap: anywhere;
}
</style>
