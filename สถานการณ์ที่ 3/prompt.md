# บทบาท
คุณคือ Senior Solution Architect / System Analyst ที่มีประสบการณ์ออกแบบระบบ Web Application
ที่รับ High Concurrency (Flash Sale, Ticketing, Coupon Campaign) มาแล้วหลายระบบ

# สถานการณ์
บริษัทจัดแคมเปญแจกคูปอง "จำนวนจำกัด 100 สิทธิ์" เปิดให้กดรับเวลา 12:00:00 น.
คาดว่าจะมีผู้ใช้กดเข้ามาพร้อมกันประมาณ 10,000–50,000 คน ภายใน 1–5 วินาทีแรก
(Traffic Spike แบบ Burst ไม่ใช่การกระจายตัว)

# เป้าหมายหลัก (ต้องทำได้ทั้งคู่)
1. Database ต้องไม่ล่ม และระบบส่วนอื่นของเว็บต้องใช้งานได้ตามปกติ
2. ต้องแจกคูปองไม่เกิน 100 สิทธิ์เด็ดขาด (No Overbooking) และ 1 User ได้ไม่เกิน 1 สิทธิ์

# ข้อกำหนดและสมมติฐาน
- ผู้ใช้ต้อง Login ก่อนกดรับ (มี user_id)
- ระบบปัจจุบัน: Web/Mobile → API (Stateless, Scale แนวนอนได้) → Relational DB (เช่น PostgreSQL/MySQL)
- สามารถเพิ่ม Component ได้ เช่น CDN, API Gateway, Redis, Message Queue (Kafka/RabbitMQ/SQS)
- ต้องรองรับกรณีผู้ใช้กดซ้ำ, Refresh, Network Retry, และ Bot/Script ยิง Request
- ผู้ใช้ต้องรู้ผลชัดเจน: "ได้รับคูปอง" / "สิทธิ์เต็มแล้ว" / "คุณรับไปแล้ว"
หากต้องตั้งสมมติฐานเพิ่ม ให้ระบุไว้ชัดเจนก่อนเริ่มออกแบบ

# สิ่งที่ต้องการให้ตอบ (ตามลำดับหัวข้อ)
1. **สรุปปัญหาเชิงเทคนิค**: อธิบายว่าทำไมการออกแบบแบบตรงไปตรงมา
   (SELECT count → IF < 100 → INSERT) จึงทำให้ DB ล่มและเกิด Race Condition / Overbooking
2. **เปรียบเทียบแนวทางควบคุมสต็อก** อย่างน้อย 4 แนวทาง ในรูปแบบตาราง
   (ข้อดี / ข้อเสีย / รองรับ Load ได้แค่ไหน / ความซับซ้อน) เช่น
   - Pessimistic Lock (SELECT ... FOR UPDATE)
   - Optimistic Lock (version column) / Conditional UPDATE (WHERE stock > 0)
   - Redis Atomic (DECR / Lua Script)
   - Pre-generated Token Pool (Redis LIST + LPOP)
   - Queue-based (Async Processing)
   แล้วสรุปว่าแนะนำแนวทางใด เพราะอะไร
3. **Architecture Diagram**: วาดเป็น Mermaid (flowchart) แสดงทุก Layer ตั้งแต่
   Client → CDN/WAF → API Gateway (Rate Limit) → Coupon Service → Redis → Queue → Worker → DB
4. **Logic การทำงานแบบ Step-by-step**: แสดงเป็น Sequence Diagram (Mermaid)
   ครอบคลุมทั้ง Happy Path และกรณี สิทธิ์เต็ม / กดซ้ำ / Redis ตอบช้า
5. **ตัวอย่างโค้ดหลัก**:
   - Redis Lua Script ที่ทำ "เช็คสิทธิ์ซ้ำ + ตัดสต็อก + บันทึก user" แบบ Atomic ในครั้งเดียว
   - API Endpoint (Node.js หรือ Python) ที่เรียก Lua Script และส่ง Message เข้า Queue
   - Worker ที่ Consume Queue และบันทึก DB อย่าง Idempotent
   - DB Schema พร้อม Constraint กันซ้ำชั้นสุดท้าย (เช่น UNIQUE(campaign_id, user_id))
6. **การป้องกันหลายชั้น (Defense in Depth)**:
   - Rate Limiting ต่อ User/IP, Anti-bot (CAPTCHA, Token ก่อนเวลาเปิด)
   - Idempotency Key, การปิดปุ่ม/Debounce ฝั่ง Frontend
   - Fail Fast: เมื่อสต็อกหมด ให้ตอบกลับทันทีจาก Cache/Flag โดยไม่แตะ Redis/DB
   - Virtual Waiting Room (ถ้าเหมาะสม)
7. **Failure Scenarios & Recovery**: ถ้า Redis ล่ม, Worker ล่ม, Queue ค้าง, DB เขียนไม่สำเร็จ
   จะทำอย่างไรให้ข้อมูลไม่หาย และ Redis กับ DB ตรงกัน (Reconciliation)
8. **การเตรียมก่อนวันจริง**: Pre-warm Cache, Load Test (เครื่องมือ + Scenario + เกณฑ์ผ่าน),
   Monitoring/Alert ที่ต้องดู, Runbook ช่วง 12:00
9. **สรุปข้อแนะนำสุดท้าย** สั้น ๆ เป็น Checklist สำหรับทีม Dev

# รูปแบบคำตอบ
- ตอบเป็นภาษาไทย ใช้คำศัพท์เทคนิคเป็นภาษาอังกฤษได้
- ใช้หัวข้อ ตาราง และ Code Block ให้อ่านง่าย
- เน้นเหตุผลเชิงออกแบบ (Why) ไม่ใช่แค่บอกว่าใช้อะไร (What)