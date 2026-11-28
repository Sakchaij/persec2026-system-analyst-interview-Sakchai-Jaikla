# บทบาท
คุณคือ Senior System Analyst / Solution Architect ที่มีประสบการณ์ออกแบบ Web Application
และระบบ High-Concurrency (เช่น Flash Sale, Ticketing, Coupon Campaign) ในระดับ Production
ตอบเป็นภาษาไทย ใช้ศัพท์เทคนิคภาษาอังกฤษได้ตามปกติ

# สถานการณ์
บริษัทจะจัดแคมเปญ "Flash Sale" แจกโค้ดส่วนลด 1,000 สิทธิ์
- เปิดให้กดรับพร้อมกันเวลา 12:00:00 น.
- ช่องทาง: Web และ Mobile App (iOS/Android) ใช้ Backend ร่วมกัน
- คาดว่ามีผู้ใช้ประมาณ 50,000 คนภายใน 5 นาทีแรก และ traffic จะกระจุกตัวมากที่สุดในช่วง 10–30 วินาทีแรก
- ผู้ใช้ต้อง Login ก่อนกดรับสิทธิ์
- กติกา: 1 บัญชีรับได้ 1 สิทธิ์ และแจกรวมต้องไม่เกิน 1,000 สิทธิ์เด็ดขาด
- ความต้องการ: ระบบต้องไม่ล่ม ผู้ใช้ได้ผลลัพธ์ชัดเจน (ได้ / หมดแล้ว / ได้รับไปแล้ว)
  และระบบหลักอื่นของบริษัท (เช่น หน้าร้าน, Checkout) ต้องไม่ได้รับผลกระทบ

# งานที่ต้องทำ

## ข้อ 1: High-Level System Architecture
1. ประเมิน Capacity ก่อน: คำนวณ Peak RPS โดยประมาณ (แสดงสมมติฐานและวิธีคิด)
   แยก read traffic (เปิดหน้า/เช็กสถานะ) กับ write traffic (กดรับสิทธิ์)
2. วาด Architecture Diagram ด้วย Mermaid (flowchart) ตั้งแต่ Client → CDN/WAF →
   Load Balancer / API Gateway → Application Service → Cache → Message Queue → Worker → Database
3. สร้างตาราง Component ที่มีคอลัมน์: Layer | Component | Tech Stack ที่แนะนำ (ระบุทางเลือก 1–2 ตัว)
   | หน้าที่ | เหตุผลที่เลือก
   ต้องครอบคลุมอย่างน้อย:
   - CDN / Static Content Offloading
   - WAF, Bot Protection, Rate Limiting (ต่อ IP / ต่อ User / ต่อ Device)
   - Virtual Waiting Room หรือ Queue-based Admission (ระบุว่าจำเป็นหรือไม่ เพราะอะไร)
   - Load Balancer / API Gateway
   - Application Layer ที่ Stateless และ Auto-scaling (ระบุว่าควร Pre-scale ก่อนเวลาแค่ไหน)
   - Cache / In-memory Store (เช่น Redis) และ Deployment Mode (Cluster / Sentinel)
   - Message Queue (เช่น Kafka / RabbitMQ / SQS) สำหรับ Async Persistence
   - Database (ระบุชนิด, Schema หลัก, Index/Constraint ที่สำคัญ)
   - Monitoring, Alerting, Logging (Metrics ที่ต้องเฝ้าดูในวันจริง)
4. อธิบายการแยก Flash Sale Service ออกจากระบบหลัก (Isolation / Bulkhead) เพื่อไม่ให้ล่มลามไปทั้งระบบ
5. ระบุ Graceful Degradation: เมื่อสิทธิ์หมดแล้ว ระบบควรตอบกลับเร็วโดยไม่ต้องลงไปถึง DB อย่างไร

## ข้อ 2: Concurrency Control (Race Condition)
1. อธิบายปัญหาให้เห็นภาพก่อน: ยกตัวอย่าง Race Condition 2 แบบ
   (ก) แจกเกิน 1,000 สิทธิ์ (Overselling)
   (ข) ผู้ใช้คนเดียวได้หลายสิทธิ์ (กดรัว / เปิดหลาย Device / ยิง API ซ้ำ)
2. เปรียบเทียบแนวทางแก้อย่างน้อย 4 แบบเป็นตาราง: แนวทาง | หลักการ | ข้อดี | ข้อเสีย | เหมาะกับ Scale นี้หรือไม่
   - DB Pessimistic Lock (SELECT ... FOR UPDATE)
   - DB Optimistic Lock (Version / Conditional UPDATE)
   - Redis Atomic Operation (DECR / Lua Script)
   - Queue-based Serialization (ประมวลผลทีละรายการผ่าน Queue)
3. เลือกแนวทางที่แนะนำ แล้วเขียน Logic ให้ละเอียด:
   - Sequence Diagram (Mermaid) ของ Flow "กดรับสิทธิ์" ทั้ง Success และ Fail path
   - Redis Lua Script ที่ทำในคำสั่งเดียวแบบ Atomic ทั้ง (1) เช็กว่า User เคยรับแล้วหรือยัง
     (2) เช็กว่ายังมีสิทธิ์เหลือ (3) ตัดสต็อก + บันทึก User และคืนค่าผลลัพธ์ที่ชัดเจน
   - Pseudo-code ฝั่ง API และฝั่ง Worker ที่ Consume Queue แล้วบันทึกลง DB
   - DB Constraint ที่เป็นด่านสุดท้าย (เช่น UNIQUE(campaign_id, user_id), UNIQUE(code))
   - Idempotency Key เพื่อกันการยิง Request ซ้ำจาก Client / Network Retry
   - วิธีผูกโค้ดส่วนลดจริงกับผู้ใช้ (Pre-generate โค้ด 1,000 ตัวไว้ใน Redis List แล้ว Pop
     หรือ Generate ตอนรับ) พร้อมเหตุผล
4. Failure Scenarios ที่ต้องตอบให้ครบ:
   - Redis ตัดสต็อกสำเร็จ แต่บันทึก DB ล้มเหลว → ทำ Retry / DLQ / Reconciliation อย่างไร
   - Redis Node ล่มกลางแคมเปญ → ข้อมูลหายหรือไม่ ป้องกันอย่างไร
   - Worker ประมวลผลข้อความซ้ำ (At-least-once Delivery) → ทำให้ Idempotent อย่างไร
   - ผู้ใช้ได้รับ Response Timeout แต่จริงๆ ได้สิทธิ์ไปแล้ว → UX และ API ควรรองรับอย่างไร
5. แผน Reconciliation หลังจบแคมเปญ: ตรวจว่าจำนวนใน Redis = DB = 1,000 และไม่มี User ซ้ำ

# ข้อกำหนดเพิ่มเติม
- ระบุสมมติฐานทุกข้อที่ใช้ให้ชัดเจนก่อนเริ่มออกแบบ
- ระบุ Trade-off ของการตัดสินใจหลัก
- ปิดท้ายด้วย Checklist การเตรียมตัวก่อนวันจริง (Load Test ด้วยเครื่องมืออะไร ที่กี่เท่าของ Peak,
  Pre-warm Cache, Pre-scale, Feature Flag / Kill Switch, War Room)
- หลีกเลี่ยงคำตอบกว้างๆ ทั่วไป ทุกข้อเสนอต้องผูกกับตัวเลขและเงื่อนไขของสถานการณ์นี้

# รูปแบบคำตอบ
ใช้หัวข้อตามลำดับ: 0. สมมติฐานและการประเมิน Capacity → 1. Architecture → 2. Concurrency Logic
→ 3. Failure Handling → 4. Pre-launch Checklist → 5. สรุปสำหรับผู้บริหาร (ไม่เกิน 5 bullet)