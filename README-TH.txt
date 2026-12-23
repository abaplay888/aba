ABAPLAY — Android APK + iOS Web App
=================================
ลิงก์ QR เดิม: https://netiphongs03-design.github.io/aba/?openExternalBrowser=1
เว็บไซต์ในแอป: https://abaplay.me/th/login

ชุดนี้เป็นซอร์สโค้ดสำหรับ GitHub Actions สร้าง APK แบบเซ็นแล้วและเผยแพร่ GitHub Pages
ยังไม่มี APK ที่คอมไพล์เสร็จใน ZIP: GitHub จะสร้างขึ้นเมื่อ Workflow ทำงานสำเร็จ

ตั้งค่าครั้งเดียว
1. แตก ZIP ABAPLAY-GitHub-APK.zip แล้วอัปโหลดไฟล์และโฟลเดอร์ทั้งหมดใน ZIP นี้ เข้า Repository aba เดิมที่ระดับ root
   ต้องมี android/ และ .github/workflows/abaplay-pages.yml ด้วย
   หากการอัปโหลดจากหน้า GitHub ข้ามโฟลเดอร์ .github ให้สร้างไฟล์โดย Add file > Create new file
   พิมพ์ชื่อ .github/workflows/abaplay-pages.yml แล้ววางเนื้อหาจากไฟล์ใน ZIP
2. แตก ZIP กุญแจส่วนตัว ABAPLAY-Signing-PRIVATE.zip แยกต่างหาก ห้ามอัปโหลดไฟล์ใน ZIP นี้ลง Repository
   ไป Settings > Secrets and variables > Actions > New repository secret
   Name: ABAPLAY_SIGNING
   Secret: คัดลอกข้อความทั้งหมดใน ABAPLAY-SIGNING-SECRET.txt มาวาง แล้วกด Add secret
3. Settings > Pages > Build and deployment > Source > GitHub Actions
4. Actions > Build ABAPLAY APK and publish Pages > Run workflow > เลือก main (หรือ master) > Run workflow
5. รอเครื่องหมายสีเขียวทั้ง build และ deploy
   APK จะถูกวางที่ https://netiphongs03-design.github.io/aba/ABAPLAY.apk
   หน้าเดิมจะอยู่ที่ https://netiphongs03-design.github.io/aba/

การใช้งาน
- Android: QR เดิมจะลองเริ่มดาวน์โหลดไฟล์ APK โดยอัตโนมัติ หากบราวเซอร์ปิดกั้น ให้กดปุ่มดาวน์โหลด แล้วเปิด APK เพื่อยืนยันติดตั้ง
- iPhone: ใช้หน้าแนะนำและขั้นตอนเพิ่มลงหน้าจอโฮมแบบเดิม
- คอมพิวเตอร์: แสดง QR เดิม
- แอป Android เปิดเว็บไซต์โดยตรงผ่าน WebView ไม่ต้องเปิด Chrome หลังติดตั้ง
- ไม่สามารถข้ามการยืนยันดาวน์โหลดหรือการยืนยันความปลอดภัยของ Android
- เว็บต้องรองรับ WebView จึงใช้งานได้ครบทุกฟังก์ชัน

การอัปเดต APK: เพิ่ม versionCode และ versionName ใน android/app/build.gradle แล้ว commit
ใช้ ABAPLAY_SIGNING เดิมเสมอ และเก็บ ZIP กุญแจส่วนตัวไว้ในที่ปลอดภัย
