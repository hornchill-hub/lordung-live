lordung live - Beta 1
=====================
วันที่แพ็ก: 2026-12-26

รายละเอียดเวอร์ชัน Beta 1 (โคลนโครงสร้างและฟีเจอร์ทั้งหมดจาก HC Live Beta 32):
- เปลี่ยนชื่อแอป โลโก้ข้อความ หัวข้อหน้าเว็บ และ manifest.json เป็น "lordung live" (Beta 1)
- แยกชื่อฐานข้อมูลและแคชทั้งหมดไม่ให้ชนกับ HC Live บนโดเมน GitHub Pages เดียวกัน:
  * Service Worker CACHE_NAME: lordung-live-pwa-beta-1 (ลบเฉพาะแคช prefix lordung-live-pwa- เท่านั้น)
  * IndexedDB DB_NAME: lordung_live_db_v1
  * localStorage & Mix Memory keys: prefix lordung_live_ ทั้งหมด
- เชื่อมคลังเพลงกับโฟลเดอร์ Google Drive: lordung live
  https://drive.google.com/drive/folders/1o_gxHZQEaj9dgAJt36Eu0Jtb3fiBBCPt
- ไม่ใส่รหัสผ่านหน้าเข้าแอป (เข้าเลือกเพลงได้ทันทีเหมือน HC Live Beta 32)
- คงฟีเจอร์จาก Beta 32 ครบถ้วน:
  * ตัดคำซ้ำชื่อเพลงด้านหน้าออกทั้งหน้า Timeline และ LIVE MIXER
  * แทร็ก Click / Count / Drum Guide / Vox Guide สีเทา (#7c8594), แทร็กอื่นสีทองแชมเปญ (#d4b475) และจำสีที่ผู้ใช้แก้ไขเอง
  * LIVE MIXER ลากปรับเสียงได้เฉพาะที่หัว fader (ดับเบิลคลิกหัว fader = 100%, แตะรางไม่เลื่อน)
  * Smart Auto-Update Cache, Per-Song Mix Memory, Parallel Decode, ไม่มี A-B Loop

วิธีอัปโหลดขึ้น GitHub Pages:
1. แตกไฟล์ ZIP ทั้ง 5 ไฟล์ (index.html, sw.js, manifest.json, icon.svg, README.txt)
2. อัปโหลดขึ้นที่: https://github.com/hornchill-hub/lordung-live/upload/main
3. กด Commit changes และเปิดใช้งาน GitHub Pages (Branch: main / root)
4. ลิงก์หน้าเว็บจริง: https://hornchill-hub.github.io/lordung-live/
