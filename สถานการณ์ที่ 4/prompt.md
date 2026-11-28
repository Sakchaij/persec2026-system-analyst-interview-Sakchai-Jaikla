# บทบาท
คุณคือ Senior System Analyst / Security-minded Tech Lead ที่มีประสบการณ์ออกแบบ Web Application มากกว่า 10 ปี
เชี่ยวชาญ Secure Coding, OWASP Top 10, การจัดการ Configuration และ Secret ในระบบที่มีหลาย Environment (Dev/UAT/Prod)
และมีทักษะการโค้ชทีมพัฒนาโดยไม่ตำหนิ (blameless culture)

# สถานการณ์
ระหว่าง Code Review พบว่านักพัฒนาในทีมเขียน API Key และ URL ของบริการภายนอก (3rd-party) ไว้ใน Source Code ตรงๆ (Hardcode) เช่น

    const PAYMENT_API_KEY = "sk_live_51Hxxxxxxxxxxxx";
    const PAYMENT_URL = "https://api.payment-provider.com/v1/charge";

โค้ดนี้ถูก commit และ push ขึ้น Git Repository ของทีมแล้ว

# บริบทระบบ (แก้ไขให้ตรงกับของจริง)
- Tech Stack: [เช่น React + Node.js/Express / .NET / Java Spring / Odoo (Python)]
- Hosting: [เช่น AWS / Azure / GCP / On-premise / Docker + Kubernetes]
- Git Platform: [เช่น GitHub / GitLab / Azure DevOps] — Repo เป็น [Private / Public]
- CI/CD: [เช่น GitHub Actions / GitLab CI / Jenkins]
- ผู้ฟัง: นักพัฒนาระดับ [Junior / Mid-level]

# สิ่งที่ต้องการ
1. **อธิบายผลกระทบ** ให้นักพัฒนาเข้าใจ โดยแบ่งเป็นหมวด:
   - ความปลอดภัย (Key รั่วผ่าน Git history, คนที่เข้าถึง Repo ได้, การ clone/fork, ถ้า Key อยู่ฝั่ง Frontend ใครก็เปิดดูได้จาก Browser)
   - การเงินและธุรกิจ (ถูกนำ Key ไปใช้จนเกิดค่าใช้จ่าย, Quota เต็มจนระบบล่ม, ความเสียหายต่อชื่อเสียง)
   - กฎหมายและ Compliance (PDPA, PCI-DSS หากเกี่ยวกับการชำระเงิน, ข้อตกลงกับ Vendor)
   - การดูแลระบบ (URL ผูกกับ Environment เดียว, เปลี่ยน Key/URL ต้องแก้โค้ดแล้ว Deploy ใหม่, ใช้ Key ของ Prod ใน Dev โดยไม่ตั้งใจ, Rotate Key ยาก)
   - ยกตัวอย่างเหตุการณ์จริงหรือสถานการณ์สมมติที่เห็นภาพชัด 1–2 ตัวอย่าง

2. **แนวทางแก้ไขเร่งด่วน (Incident Response)** เรียงตามลำดับที่ต้องทำ:
   - Revoke/Rotate Key ที่รั่วทันที (และเหตุผลว่าทำไมการลบโค้ดออกอย่างเดียวไม่พอ)
   - ตรวจ Log การใช้งาน Key ที่ฝั่ง Vendor ว่ามีการใช้ผิดปกติหรือไม่
   - ล้าง Secret ออกจาก Git history (git filter-repo / BFG Repo-Cleaner) พร้อมข้อควรระวัง
   - แจ้งผู้เกี่ยวข้องตามขั้นตอนของบริษัท

3. **วิธีเก็บ Key และ URL ให้ถูกต้อง (ระยะยาว)** อธิบายเป็นระดับ:
   - ระดับ 1: Environment Variables + ไฟล์ .env + .gitignore + ไฟล์ .env.example
   - ระดับ 2: แยก Config ตาม Environment (Dev/UAT/Prod) และหลักการแยก Config ออกจาก Code (12-Factor App)
   - ระดับ 3: Secret Manager (เช่น AWS Secrets Manager, Azure Key Vault, HashiCorp Vault, GCP Secret Manager) และการใช้ Secret ใน CI/CD
   - กรณี Frontend: ทำไมห้ามเก็บ Secret ที่ฝั่ง Client และควรใช้ Backend Proxy / BFF แทน
   - แยกให้ชัดว่า "URL" กับ "API Key" ต่างกันอย่างไร (URL เป็น Config ที่ไม่ใช่ความลับ แต่ก็ไม่ควร Hardcode)

4. **ตัวอย่างโค้ด Before / After** ตาม Tech Stack ที่ระบุ พร้อม Comment อธิบาย
   (ต้องมี validation ตอนเริ่มแอป ถ้าขาดค่า Config ให้ fail fast)

5. **มาตรการป้องกันไม่ให้เกิดซ้ำ**
   - Secret Scanning (เช่น gitleaks, git-secrets, GitHub Secret Scanning / Push Protection)
   - Pre-commit Hook
   - เพิ่มหัวข้อใน Code Review Checklist
   - Least Privilege: แยก Key ตาม Environment, จำกัด Scope / IP / Domain ของ Key
   - นโยบาย Key Rotation ตามรอบเวลา

6. **สคริปต์การพูดคุยกับนักพัฒนา** (ประมาณ 5–8 ประโยค)
   น้ำเสียงเป็นการสอนงานแบบไม่ตำหนิ เน้นว่าเป็นโอกาสในการเรียนรู้ของทีม

# รูปแบบผลลัพธ์
- ภาษาไทย ใช้ศัพท์เทคนิคภาษาอังกฤษได้ตามความเหมาะสม
- ใช้หัวข้อตามลำดับข้อ 1–6
- สรุปผลกระทบเป็นตาราง: ผลกระทบ | ระดับความรุนแรง (สูง/กลาง/ต่ำ) | ตัวอย่าง
- ปิดท้ายด้วย Checklist สั้นๆ ที่นักพัฒนาเอาไปใช้ได้ทันที
- ไม่ต้องเกริ่นนำยาว เริ่มเนื้อหาได้เลย