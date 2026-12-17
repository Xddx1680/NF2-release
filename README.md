# NF app releases

ไฟล์ APK เวอร์ชันล่าสุดอยู่ที่หน้า [Releases](../../releases/latest)

## วิธีปล่อยเวอร์ชันใหม่ (เจ้าของ)

1. กด Releases > Draft a new release แล้วตั้ง tag เช่น `v600.0.0`
2. แนบไฟล์ `NF-<เวอร์ชัน>-arm64-v8a.apk` จาก Build โดยไม่เปลี่ยนชื่อไฟล์ (ถ้ามีรุ่น 32-bit ให้แนบ `armeabi-v7a` ด้วย)
3. กด Publish release (ต้องไม่ใช่ pre-release)

ห้ามอัปโหลดไฟล์ที่ลงท้าย `-key.apk` เพราะมีคีย์ฝังอยู่
