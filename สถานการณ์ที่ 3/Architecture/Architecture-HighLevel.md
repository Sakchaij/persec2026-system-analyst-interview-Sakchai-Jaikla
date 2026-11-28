# Architecture & Logic (High-Level): ระบบแจกคูปอง 100 สิทธิ์

> เป้าหมาย: **(1) Database ไม่ล่ม** และ **(2) แจกไม่เกิน 100 สิทธิ์ / 1 User ได้ 1 สิทธิ์**
> รายละเอียดเชิงลึก (โค้ด, Failure, Load Test) ดูที่ `../result.md`

---

## 1. ปัญหาของการออกแบบแบบตรงไปตรงมา

`SELECT count → IF < 100 → INSERT` ใน DB มีปัญหา 2 ข้อ

| ปัญหา | สาเหตุ |
|---|---|
| **แจกเกิน (Overbooking)** | หลาย request อ่านได้ค่า "99" พร้อมกัน แล้วต่างคน INSERT ได้หมด (Race Condition) |
| **DB ล่ม** | ผู้ใช้ 50,000 คนยิงเข้า DB พร้อมกัน ทำให้ Connection เต็ม, Lock แย่งกัน และระบบอื่นที่ใช้ DB เดียวกันล่มตาม |

---

## 2. แนวคิดหลัก (3 ข้อ)

1. **กรองก่อนถึงชั้นที่แพง:** ตัด Bot, การกดซ้ำ และ request หลังสิทธิ์หมดออกตั้งแต่ชั้นหน้า
2. **ตัดสินผลใน Redis แบบ Atomic:** ใช้ Lua Script ทำ "เช็คซ้ำ + ตัดสต็อก + บันทึกผู้ได้รับ" ในคำสั่งเดียว เร็วระดับ μs และไม่มีอะไรแทรกได้
3. **DB รับเฉพาะผู้ชนะ 100 รายการ:** เขียนผ่าน Queue แบบ Async และมี Constraint เป็นด่านสุดท้าย

---

## 3. Architecture

```mermaid
flowchart LR
    U["ผู้ใช้<br/>Web / Mobile"] --> E["CDN + WAF<br/>กัน Bot / Cache หน้าเว็บ"]
    E --> G["API Gateway<br/>Login + Rate Limit"]
    G --> S["Coupon Service<br/>Fail Fast เมื่อหมด"]
    S -->|"ตัดสินผล (Atomic)"| R[("Redis<br/>สต็อก 100 + รายชื่อผู้ได้รับ")]
    R -->|"เฉพาะผู้ชนะ"| Q[["Queue"]]
    Q --> W["Worker"]
    W -->|"~100 writes"| D[("Database<br/>UNIQUE Constraint")]
```

| ชั้น | หน้าที่ | ช่วยเรื่อง |
|---|---|---|
| CDN + WAF | เสิร์ฟหน้าเว็บ, บอกสถานะ "สิทธิ์เต็ม" จาก Cache, กัน Bot | ลด Load |
| API Gateway | ตรวจ Login, จำกัดจำนวนครั้งต่อ User/IP | ลด Load, กันยิงรัว |
| Coupon Service | ถ้ารู้แล้วว่าหมด ให้ตอบทันทีโดยไม่แตะ Redis | ลด Load |
| **Redis** | **ตัดสินว่าใครได้ ด้วยคำสั่ง Atomic เดียว** | **กันแจกเกิน / กันซ้ำ** |
| Queue + Worker | ส่งเฉพาะผู้ได้รับ 100 รายการเข้า DB อย่างช้า ๆ | **DB ไม่ล่ม** |
| Database | เก็บถาวร + `UNIQUE(campaign, user)` | ด่านสุดท้ายกันซ้ำ |

---

## 4. Logic การทำงาน

```mermaid
sequenceDiagram
    actor U as ผู้ใช้
    participant S as Coupon Service
    participant R as Redis
    participant Q as Queue → Worker
    participant D as Database

    U->>S: กดรับคูปอง
    alt สิทธิ์หมดแล้ว (Service รู้อยู่แล้ว)
        S-->>U: "สิทธิ์เต็มแล้ว" (ไม่แตะ Redis/DB)
    else ยังไม่รู้ผล
        S->>R: Lua Script (Atomic)
        alt เคยรับแล้ว
            R-->>S: ALREADY
            S-->>U: "คุณรับไปแล้ว"
        else สต็อกหมด
            R-->>S: SOLD_OUT
            S-->>U: "สิทธิ์เต็มแล้ว"
        else ยังมีสิทธิ์
            R-->>S: SUCCESS + รหัสคูปอง
            S-->>U: "ได้รับคูปอง"
            R->>Q: ส่งข้อมูลผู้ได้รับ
            Q->>D: บันทึก (กันซ้ำด้วย UNIQUE)
        end
    end
```

**สิ่งที่ Lua Script ทำในครั้งเดียว**

```
1. ผู้ใช้นี้เคยรับแล้ว?   → ใช่: ตอบ "รับไปแล้ว"
2. สต็อกเหลือไหม?        → ไม่เหลือ: ตอบ "สิทธิ์เต็ม"
3. ตัดสต็อก 1 + บันทึกผู้ใช้ + ส่งเข้า Queue → ตอบ "ได้รับคูปอง"
```

---

## 5. สรุป: ทำไมเป้าหมายทั้ง 2 ข้อสำเร็จ

| เป้าหมาย | ทำได้เพราะ |
|---|---|
| **DB ไม่ล่ม** | ผู้ใช้ 50,000 คนไม่มีใครแตะ DB โดยตรง Redis รับ Load แทน และ DB รับเพียง ~100 รายการผ่าน Queue โดยแยกจากระบบหลัก |
| **ไม่แจกเกิน 100** | Redis ทำงานทีละคำสั่ง (Single-thread) Lua จึงเช็คและตัดสต็อกพร้อมกันแบบ Atomic และสต็อกไม่มีทางติดลบ |
| **1 User 1 สิทธิ์** | Lua เช็คชื่อผู้ใช้ก่อนตัดสต็อก และ DB มี `UNIQUE(campaign, user)` เป็นชั้นที่สอง |
| **กดซ้ำ / Retry ปลอดภัย** | ยิงซ้ำกี่ครั้งก็ได้ผลเดิม ("รับไปแล้ว" + รหัสเดิม) |

**ด่านป้องกันหลายชั้น:** ปุ่ม Disable ฝั่งหน้าเว็บ → WAF กัน Bot → Rate Limit → Fail Fast → Redis Atomic → DB Constraint
