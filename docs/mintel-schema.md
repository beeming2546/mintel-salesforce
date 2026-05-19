# Mintel Database Schema

> **Purpose**: Quick reference for data modeling and Salesforce object mapping.  
> **Source of Truth**: `docs/mintel_system_design.md` (full design + edge cases).  
> **Total Tables**: 23 tables across 6 logical groups.

---

## 📊 ER Diagram (High-level)

```mermaid
erDiagram
    CUSTOMERS ||--o| MEMBERS : "is"
    CUSTOMERS ||--o{ BOOKINGS : "places"
    BOOKINGS ||--|{ PASSENGERS : "contains"
    BOOKINGS ||--|{ BOOKING_ITEMS : "has"
    BOOKINGS ||--o{ PAYMENTS : "paid by"
    BOOKINGS ||--o{ REFUNDS : "may have"
    BOOKING_ITEMS }o--|| FLIGHTS : "for"
    BOOKING_ITEMS }o--|| FLIGHT_SEATS : "occupies"
    BOOKING_ITEMS ||--o| TICKETS : "issues"
    BOOKING_ITEMS ||--o{ BAGGAGE : "carries"
    BOOKING_ITEMS ||--o| CHECK_INS : "checks in"
    FLIGHTS }o--|| ROUTES : "follows"
    FLIGHTS }o--|| AIRCRAFT : "uses"
    FLIGHTS ||--|{ FLIGHT_SEATS : "has"
    ROUTES }o--|| AIRPORTS : "endpoints"
    AIRCRAFT }o--|| SEAT_CONFIGURATIONS : "has"
    PROMOTIONS ||--o{ PROMOTION_USAGE : "used in"
    PROMOTIONS ||--o{ PROMOTION_ROUTES : "valid for"
    CUSTOMERS ||--o{ NOTIFICATIONS : "receives"
```

> 💡 หากต้องการดู ER Diagram ฉบับสมบูรณ์ → ดู `docs/mintel_system_design.md` Section 5

---

## 🗂️ Table Groups (23 tables)

### Group 1 — Users & Membership (2 tables)

| Table | Purpose | Key Fields |
|---|---|---|
| `customers` | ลูกค้าทั่วไป | `customer_id`, `email`, `phone`, `passport_number`, `nationality` |
| `members` | สมาชิกสะสมไมล์ | `member_id`, `customer_id`, `tier`, `points_balance`, `tier_expires_at` |

**→ Salesforce Mapping (preview)**:
- `customers` → **Account** (B2C person account) + **Contact**
- `members` → Custom Object `Loyalty_Member__c` (linked via Lookup)

---

### Group 2 — Flights & Seats (8 tables)

| Table | Purpose | Key Fields |
|---|---|---|
| `airports` | สนามบินทั้งหมด | `airport_id`, `iata_code`, `name`, `country`, `timezone` |
| `aircraft` | เครื่องบินแต่ละลำ | `aircraft_id`, `registration`, `model`, `seat_config_id` |
| `seat_configurations` | ผังที่นั่งของรุ่น | `seat_config_id`, `aircraft_model`, `layout_description` |
| `seats` | ที่นั่งตามผัง | `seat_id`, `seat_number`, `is_window`, `has_extra_legroom` |
| `seat_classes` | ชั้นโดยสาร | `class_id`, `name` (ECONOMY, BUSINESS, FIRST), `priority` |
| `routes` | เส้นทางบิน | `route_id`, `origin_airport_id`, `destination_airport_id`, `distance_km` |
| `flights` | เที่ยวบินรายเที่ยว | `flight_id`, `flight_number`, `route_id`, `scheduled_departure`, `status` |
| `flight_seats` | ที่นั่งของเที่ยวบิน | `flight_seat_id`, `flight_id`, `seat_id`, `status`, `held_until` |

**Design Highlight**:
- แยก `seats` (ผังของรุ่น) จาก `flight_seats` (ที่นั่งของเที่ยวบิน) → **ลด redundancy** + รองรับ Dynamic Pricing
- `flight_seats.held_until` = กันที่นั่ง 15 นาทีระหว่างชำระเงิน → **กัน Race Condition**

**→ Salesforce Mapping (preview)**:
- `flights` → Custom Object `Flight__c`
- `airports`, `routes` → Custom Object หรือ Picklist
- `flight_seats` → Custom Object `Flight_Seat__c`

---

### Group 3 — Bookings & Tickets (6 tables)

| Table | Purpose | Key Fields |
|---|---|---|
| `bookings` | การจองหลัก | `booking_id`, `pnr`, `customer_id`, `total_amount`, `status`, `correlation_id` |
| `passengers` | ผู้โดยสารใน booking | `passenger_id`, `booking_id`, `name`, `passport_number` |
| `booking_items` | ขา/seat ในการจอง | `item_id`, `booking_id`, `flight_id`, `passenger_id`, `flight_seat_id` |
| `tickets` | E-Ticket ออกหลังจ่าย | `ticket_id`, `booking_item_id`, `ticket_number`, `issued_at` |
| `baggage` | สัมภาระ | `baggage_id`, `booking_item_id`, `weight_kg`, `tag_number` |
| `check_ins` | การเช็คอิน | `check_in_id`, `booking_item_id`, `checked_in_at`, `boarding_pass_url` |

**Design Highlight**:
- `booking_items` = junction table รองรับ **Multi-leg** (จองไป-กลับ + หลายผู้โดยสาร ใน booking เดียว)
- `bookings.pnr` = 6-char unique reference (e.g., "AB12CD")
- `bookings.correlation_id` = trace ทุก event ตั้งแต่ booking → notification → audit

**→ Salesforce Mapping (preview)**:
- `bookings` → **Opportunity** (track sales) + Custom Object `Booking__c`
- `passengers` → Junction Object `Booking_Passenger__c`
- `tickets` → Custom Object `Ticket__c`
- `check_ins` → ผ่าน external DCS API (อาจไม่ sync)

---

### Group 4 — Payments & Refunds (3 tables)

| Table | Purpose | Key Fields |
|---|---|---|
| `payment_methods` | วิธีชำระเงิน | `method_id`, `name` (CREDIT_CARD, PROMPTPAY, QR), `is_active` |
| `payments` | การชำระเงิน | `payment_id`, `booking_id`, `amount`, `gateway_transaction_id`, `idempotency_key`, `status` |
| `refunds` | การคืนเงิน | `refund_id`, `payment_id`, `amount`, `reason`, `processed_at` |

**Design Highlight**:
- `payments.idempotency_key` UNIQUE → **กัน Double Charge** (เครือข่ายขาดแล้ว retry)
- แยก `payments` กับ `refunds` → audit trail ครบ ไม่ overwrite ข้อมูลเดิม

**→ Salesforce Mapping (preview)**:
- `payments` → Custom Object `Payment__c` (linked to Opportunity)
- `refunds` → Custom Object `Refund__c`

---

### Group 5 — Promotions & Festivals (4 tables)

| Table | Purpose | Key Fields |
|---|---|---|
| `festivals` | เทศกาล | `festival_id`, `name` (สงกรานต์, ลอยกระทง), `start_date`, `end_date` |
| `promotions` | โปรโมชั่น | `promotion_id`, `code`, `discount_type`, `discount_value`, `usage_limit` |
| `promotion_routes` | โปรเฉพาะเส้นทาง | `promotion_id`, `route_id` (junction N:N) |
| `promotion_usage` | การใช้โปรของลูกค้า | `usage_id`, `promotion_id`, `customer_id`, `booking_id`, `used_at` |

**Design Highlight**:
- ผูก `promotions` กับ `festivals` → โปรเทศกาลเฉพาะช่วง
- `promotion_routes` (N:N) → โปรสงกรานต์ BKK-CNX แต่ไม่รวม BKK-HKT ได้
- `promotion_usage` track per customer → **กัน Promo Abuse** (1 คน 1 ครั้ง)

**→ Salesforce Mapping (preview)**:
- `promotions` → **Campaign** (Standard Object)
- `festivals` → Custom Object `Festival__c` หรือ Campaign Type
- `promotion_usage` → Campaign Member

---

### Group 6 — Support (2 tables)

| Table | Purpose | Key Fields |
|---|---|---|
| `notifications` | การแจ้งเตือน | `notification_id`, `customer_id`, `channel` (EMAIL/SMS/LINE), `status`, `retry_count` |
| `audit_logs` | log ทุก action | `log_id`, `correlation_id`, `actor`, `action`, `entity`, `timestamp` |

**Design Highlight**:
- `notifications` มี retry mechanism + **Outbox Pattern** → guarantee delivery
- `audit_logs.correlation_id` → trace flow ของ 1 booking ครบทุก service

**→ Salesforce Mapping (preview)**:
- `notifications` → Platform Event + LINE/Email integration
- `audit_logs` → Salesforce Field History Tracking + custom logging

---

## 🔑 Key Relationships Summary

| Relationship | Type | Notes |
|---|---|---|
| `customers` ↔ `members` | 1 : 0..1 | Optional loyalty membership |
| `customers` → `bookings` | 1 : N | ลูกค้า 1 คน จองได้หลายครั้ง |
| `bookings` → `booking_items` | 1 : N | Multi-leg flights |
| `bookings` → `payments` | 1 : N | อาจ deposit + final payment |
| `flights` → `flight_seats` | 1 : N | 1 flight = 100-300 seats |
| `routes` ↔ `airports` | N : 2 | origin + destination |
| `aircraft` → `seat_configurations` | N : 1 | aircraft รุ่นเดียวกัน config เดียวกัน |
| `promotions` ↔ `routes` | N : N | via `promotion_routes` |

---

## 🎯 Salesforce Mapping (Quick Reference)

| Mintel | Salesforce | Type | Reason |
|---|---|---|---|
| `customers` | Account + Contact | Standard | B2C: 1 person = 1 Account |
| `members` | `Loyalty_Member__c` | Custom | Salesforce Loyalty Cloud (ถ้ามี license) |
| `bookings` | Opportunity + `Booking__c` | Hybrid | Opp = sales pipeline, Booking__c = detail |
| `passengers` | `Booking_Passenger__c` | Custom | Junction object |
| `flights` | `Flight__c` | Custom | |
| `flight_seats` | `Flight_Seat__c` | Custom | |
| `payments` | `Payment__c` | Custom | linked to Opportunity |
| `refunds` | `Refund__c` | Custom | |
| `promotions` | Campaign | Standard | Marketing Cloud built-in |
| `promotion_usage` | Campaign Member | Standard | |
| `notifications` | Platform Event + Connect X | Hybrid | M-Intelligence's product |
| `audit_logs` | Field History + Big Object | Standard | for compliance |

> 📝 **Week 2 จะทำ Mapping Doc แบบ detailed** ใน `docs/salesforce-mapping.md`

---

## ⚠️ Edge Cases ที่ Schema รองรับ

(Reference: `docs/mintel_system_design.md` Section 10)

| # | Edge Case | Schema Solution |
|---|---|---|
| 1 | Race Condition (จองที่นั่งเดียวกัน) | `flight_seats.held_until` + Pessimistic Lock |
| 2 | Double Charge | `payments.idempotency_key` UNIQUE |
| 3 | Flight Cancellation | `flights.status = CANCELLED` → cascade refund |
| 4 | Promo Abuse | `promotion_usage` track per customer |
| 5 | Time Zone | `TIMESTAMP WITH TIMEZONE` ทุก field |
| 6 | Flash Sale 100K users | Read replica + Redis cache `flight_seats` |
| 7 | PDPA (Right to be Forgotten) | `customers.anonymized_at` แทน DELETE |

---

## 📚 Glossary (Schema-specific)

| Term | Meaning |
|---|---|
| **PNR** | Passenger Name Record (booking reference 6 ตัว) |
| **PK** | Primary Key |
| **FK** | Foreign Key |
| **UK** | Unique Key |
| **IATA Code** | รหัสสนามบิน 3 ตัว (BKK, HKT, CNX) |
| **ICAO Code** | รหัสสนามบิน 4 ตัว (VTBS) |
| **DCS** | Departure Control System (ระบบเช็คอินที่สนามบิน) |
| **Idempotency Key** | UUID ที่ทำซ้ำได้ผลเหมือนเดิม → กัน double charge |
| **Correlation ID** | UUID trace ทุก event ของ 1 booking |
| **Hold Mechanism** | กันที่นั่ง 15 นาทีระหว่างจ่ายเงิน |
| **Outbox Pattern** | บันทึก event ใน DB ก่อน publish → guarantee delivery |
