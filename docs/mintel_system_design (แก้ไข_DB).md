# ระบบขายตั๋วเครื่องบิน Mintel Airlines

## เอกสารการออกแบบระบบ (System Design Document)

---

## สารบัญ

1. [ภาพรวมระบบ](#1-ภาพรวมระบบ)
2. [โครงสร้างระบบ (System Architecture)](#2-โครงสร้างระบบ-system-architecture)
3. [ระบบย่อยที่เกี่ยวข้อง (Related Subsystems)](#3-ระบบย่อยที่เกี่ยวข้อง)
4. [Flowchart ขั้นตอนการจองตั๋ว](#4-flowchart-ขั้นตอนการจองตั๋ว)
5. [Database Schema (ER Diagram)](#5-database-schema)
6. [คำอธิบายตารางในฐานข้อมูล](#6-คำอธิบายตารางในฐานข้อมูล)
7. [เหตุผลการออกแบบ (Design Rationale)](#7-เหตุผลการออกแบบ)
8. [Indexes และ Performance](#8-indexes-และ-performance)
9. [ความปลอดภัยและการตรวจสอบ](#9-ความปลอดภัยและการตรวจสอบ)

---

## 1. ภาพรวมระบบ

ระบบขายตั๋วเครื่องบินของสายการบิน **Mintel** เป็นระบบที่รองรับ:

- เที่ยวบินทั้ง **ในประเทศ (Domestic)** และ **ต่างประเทศ (International)**
- โปรโมชั่นตามเทศกาลต่างๆ เช่น สงกรานต์, ลอยกระทง, ปีใหม่, ตรุษจีน
- ระบบสมาชิกสะสมไมล์ (Loyalty Program)
- ช่องทางการชำระเงินหลากหลาย (บัตรเครดิต, PromptPay, QR, โอนเงิน)
- การจองหลายผู้โดยสารในการทำรายการเดียว
- Multi-channel: Web, Mobile, ตัวแทนจำหน่าย

ระบบออกแบบเป็น **Microservices Architecture** เพื่อให้สามารถปรับขยาย พัฒนา และดูแลรักษาได้อย่างอิสระ

---

## 2. โครงสร้างระบบ (System Architecture)

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Admin[[Admin / Staff Portal]]
        Mobile[[Mobile App<br/>iOS/Android]]
        Web[[Web Application]]
    end

    Gateway[[API Gateway<br/>Authentication • Rate Limiting • Routing]]

    subgraph Services["Core Services"]
        direction TB
        Member[[Member / Loyalty Service]]
        Promo[[Promotion Service]]
        Search[[Flight & Search Service]]
        Payment[[Payment Service]]
        Booking[[Booking Service]]
        Notify[[Notification Service]]
        Checkin[[Check-in Service]]
    end

    subgraph Data["Data Layer"]
        DB[(PostgreSQL<br/>Main Database)]
        Cache[(Redis Cache)]
        Elastic[(Log Storage<br/>Elasticsearch)]
        Queue[[Kafka<br/>Message Queue]]
    end

    subgraph External["External Integrations"]
        PG[[Payment Gateway<br/>2C2P, Omise, Stripe]]
        SMS[[Email/SMS<br/>Twilio, SendGrid]]
        DCS[[Airport DCS<br/>Check-in System]]
    end

    Audit[[Audit & Logging Service]]

    %% การเชื่อมต่อตามรูปภาพ
    Web & Mobile & Admin --> Gateway
    Gateway --> Member & Promo & Search & Payment & Booking & Notify & Checkin

    Member & Promo & Search & Payment & Booking --> DB
    Search --> Cache
    
    Payment --> PG
    Notify --> SMS
    Booking --> DCS
    Checkin --> DCS
    
    Notify --> Queue
    Queue --> Audit
    Audit --> Elastic

    %% การตั้งค่าสีตามรูปภาพ
    classDef blueService fill:#81BEF7,stroke:#084B8A,color:#000
    classDef redData fill:#F8CECC,stroke:#B85450,color:#000
    
    class Admin,Mobile,Web,Gateway,Member,Promo,Search,Payment,Booking,Notify,Checkin,Queue,PG,SMS,DCS,Audit blueService
    class DB,Cache,Elastic redData
```

### คำอธิบายแต่ละชั้น

**Client Layer** — ช่องทางที่ผู้ใช้เข้าถึงระบบ ได้แก่ เว็บแอป, แอปมือถือ และ Portal สำหรับเจ้าหน้าที่

**API Gateway** — จุดเข้าระบบเดียว (Single Entry Point) ทำหน้าที่ตรวจสอบ Token, จำกัดอัตราการเรียก API, และเลือกเส้นทางส่งไปยังบริการที่เกี่ยวข้อง

**Core Services** — ไมโครเซอร์วิสที่รับผิดชอบแต่ละ Domain แยกจากกัน

**Data Layer** — PostgreSQL เป็นฐานข้อมูลหลัก, Redis สำหรับ Cache (เช่น ผลการค้นหาเที่ยวบิน, จำนวนที่นั่งที่ว่าง), Kafka สำหรับการส่ง Event ระหว่างเซอร์วิส และ Log Storage (Elasticsearch) สำหรับจัดเก็บข้อมูลประวัติการทำงาน (Log) ปริมาณมหาศาล เพื่อให้สามารถค้นหาและตรวจสอบย้อนหลังได้อย่างรวดเร็ว โดยไม่กระทบประสิทธิภาพของฐานข้อมูลหลัก

**External Integrations** — เชื่อมต่อระบบภายนอก เช่น Payment Gateway สำหรับชำระเงิน, ผู้ให้บริการ SMS/Email สำหรับแจ้งเตือน และระบบ DCS ของสนามบินสำหรับการเช็คอิน

---

## 3. ระบบย่อยที่เกี่ยวข้อง

| ระบบย่อย | หน้าที่หลัก |
|---|---|
| **Booking Service** | จัดการการจอง สร้าง PNR (Passenger Name Record) จัดการสถานะการจอง |
| **Flight & Search Service** | ค้นหาเที่ยวบิน เช็คที่นั่งว่าง คำนวณราคา |
| **Payment Service** | ประมวลผลการชำระเงิน เชื่อมต่อ Payment Gateway การคืนเงิน |
| **Promotion Service** | ตรวจสอบและคำนวณส่วนลด จัดการแคมเปญตามเทศกาล |
| **Member Service** | สมาชิก สะสมไมล์ ระดับสมาชิก (Silver/Gold/Platinum) |
| **Notification Service** | ส่งอีเมล/SMS ยืนยันการจอง แจ้งเตือนการเปลี่ยนแปลงเที่ยวบิน |
| **Check-in Service** | เช็คอินออนไลน์ ออก Boarding Pass (เชื่อมกับระบบสนามบิน) |
| **Audit & Logging Service** | บันทึกการกระทำของผู้ใช้และระบบ เพื่อตรวจสอบย้อนหลัง |


---

## 4. Flowchart ขั้นตอนการจองตั๋ว

```mermaid
flowchart TD
    Start([เริ่มต้น]) --> Search[1. ค้นหาเที่ยวบิน<br/>ต้นทาง • ปลายทาง • วันที่ • จำนวนผู้โดยสาร]
    Search --> Display[2. แสดงและเลือกเที่ยวบิน<br/>เลือกชั้นโดยสารและราคา]
    Display --> Seat[3. เลือกที่นั่ง<br/>จากแผนผังที่นั่งของเครื่อง]
    Seat --> Passenger[4. กรอกข้อมูลผู้โดยสาร<br/>ชื่อ • สัญชาติ • เลขหนังสือเดินทาง]
    Passenger --> Extra[5. บริการเสริม<br/>สัมภาระ • อาหาร]
    Extra --> Promo{ใส่โค้ด<br/>โปรโมชั่น?}
    Promo -- ใช่ --> ValidatePromo[ตรวจสอบโปรโมชั่น<br/>วันหมดอายุ • เงื่อนไข • จำนวนคงเหลือ]
    ValidatePromo --> ValidPromo{โปรโมชั่น<br/>ใช้ได้?}
    ValidPromo -- ใช่ --> ApplyDiscount[คำนวณส่วนลด]
    ValidPromo -- ไม่ใช่ --> ShowError1[แจ้งโค้ดไม่ถูกต้อง]
    ShowError1 --> Promo
    ApplyDiscount --> Summary
    Promo -- ไม่ --> Summary[6. สรุปยอดและเลือกวิธีชำระ<br/>บัตรเครดิต • PromptPay • QR]
    Summary --> Hold[7. ล็อกที่นั่งชั่วคราว<br/>15 นาที]
    Hold --> Pay[8. ดำเนินการชำระเงิน<br/>ส่งคำขอไปยัง Payment Gateway]
    Pay --> PayResult{ชำระเงิน<br/>สำเร็จ?}
    PayResult -- ไม่ --> ReleaseSeat[ปล่อยที่นั่ง<br/>กลับไปลองใหม่]
    ReleaseSeat --> Summary
    PayResult -- ใช่ --> CreatePNR[9. สร้าง PNR และ E-Ticket<br/>ออกหมายเลขจองและตั๋ว]
    CreatePNR --> AddPoints[10. สะสมไมล์ให้สมาชิก<br/>ถ้าเป็นสมาชิก]
    AddPoints --> Notify[11. แจ้งเตือนผู้โดยสาร<br/>Email + SMS]
    Notify --> UpdateInventory[12. อัปเดตสถานะที่นั่ง]
    UpdateInventory --> End([จบ])
    Note["<div style='text-align:left'><b>หมายเหตุ</b><br/>1. Audit & Logging Service: ทำงานเบื้องหลังขนานไปกับทุกขั้นตอน เพื่อบันทึกประวัติการทำรายการและเหตุการณ์สำคัญลงในระบบ Log Storage <br/>2. Check-in Service: เป็นกระบวนการที่เกิดขึ้นหลังจากสิ้นสุดขั้นตอนการจอง Post-Booking โดยระบบจะเปิดให้ใช้งาน 24 ชั่วโมงก่อนการเดินทาง เพื่อดำเนินการออก Boarding Pass ให้กับผู้โดยสาร</div>"]

    classDef startEnd fill:#D3D1C7,stroke:#444441,color:#2C2C2A
    classDef process fill:#B5D4F4,stroke:#185FA5,color:#042C53
    classDef decision fill:#FAC775,stroke:#854F0B,color:#412402
    classDef error fill:#F7C1C1,stroke:#A32D2D,color:#501313

    class Start,End startEnd
    class Search,Display,Seat,Passenger,Extra,Summary,Hold,Pay,CreatePNR,AddPoints,Notify,UpdateInventory,ApplyDiscount,ValidatePromo process
    class Promo,ValidPromo,PayResult decision
    class ShowError1,ReleaseSeat error
    classDef note fill:none,stroke:none,color:#FF0000,font-size:14px
    class Note note
```

### จุดสำคัญในขั้นตอน

- **ขั้นที่ 7 (Hold Seat)** — ระบบจะล็อกที่นั่งไว้ชั่วคราวประมาณ 15 นาที เพื่อป้องกันการจองซ้อนระหว่างที่ผู้โดยสารกำลังชำระเงิน หากชำระไม่สำเร็จภายในเวลา ที่นั่งจะถูกปล่อยกลับไปให้คนอื่นจองได้
- **การตรวจสอบโปรโมชั่น** — ตรวจ 3 ส่วน: วันที่ใช้ได้, จำนวนคงเหลือ, และเงื่อนไข (เช่น เฉพาะเส้นทางบางเส้น, ขั้นต่ำการซื้อ)
- **Idempotency ของการชำระเงิน** — ใช้ `transaction_reference` เพื่อป้องกันการตัดเงินซ้ำในกรณีที่ผู้ใช้กดส่งหลายครั้ง

---

## 5. Database Schema

```mermaid
erDiagram
    CUSTOMERS ||--o| MEMBERS : "is"
    CUSTOMERS ||--o{ BOOKINGS : "places"
    BOOKINGS ||--|{ PASSENGERS : "contains"
    BOOKINGS ||--|{ BOOKING_ITEMS : "has"
    BOOKINGS ||--o{ PAYMENTS : "paid by"
    BOOKINGS ||--o{ REFUNDS : "may have"
    BOOKING_ITEMS }o--|| FLIGHTS : "for"
    BOOKING_ITEMS }o--|| PASSENGERS : "for"
    BOOKING_ITEMS }o--|| FLIGHT_SEATS : "occupies"
    BOOKING_ITEMS ||--o| TICKETS : "issues"
    BOOKING_ITEMS ||--o{ BAGGAGE : "carries"
    BOOKING_ITEMS ||--o| CHECK_INS : "checks in"
    BOOKING_ITEMS }o--o| PROMOTION_USAGE : "applies"
    FLIGHTS }o--|| ROUTES : "follows"
    FLIGHTS }o--|| AIRCRAFT : "uses"
    FLIGHTS ||--|{ FLIGHT_SEATS : "has"
    ROUTES }o--|| AIRPORTS : "from"
    ROUTES }o--|| AIRPORTS : "to"
    AIRCRAFT }o--|| SEAT_CONFIGURATIONS : "has"
    SEAT_CONFIGURATIONS ||--|{ SEATS : "defines"
    FLIGHT_SEATS }o--|| SEATS : "is"
    SEATS }o--|| SEAT_CLASSES : "in class"
    PROMOTIONS }o--o| FESTIVALS : "tied to"
    PROMOTIONS ||--o{ PROMOTION_ROUTES : "valid for"
    PROMOTION_ROUTES }o--|| ROUTES : ""
    PROMOTIONS ||--o{ PROMOTION_USAGE : "used in"
    PAYMENTS }o--|| PAYMENT_METHODS : "uses"
    CUSTOMERS ||--o{ NOTIFICATIONS : "receives"

    CUSTOMERS {
        bigint customer_id PK
        string email UK
        string password_hash
        string phone
        string first_name
        string last_name
        date date_of_birth
        string nationality
        string passport_number
        timestamp created_at
        timestamp updated_at
    }
    MEMBERS {
        bigint member_id PK
        bigint customer_id FK
        string member_number UK
        string tier
        int points_balance
        timestamp tier_expires_at
        timestamp joined_at
    }
    AIRPORTS {
        int airport_id PK
        string iata_code UK
        string icao_code
        string name
        string city
        string country
        string timezone
        boolean is_domestic_hub
    }
    AIRCRAFT {
        int aircraft_id PK
        string registration UK
        string model
        int seat_config_id FK
        int total_seats
        string status
    }
    SEAT_CONFIGURATIONS {
        int seat_config_id PK
        string aircraft_model
        string layout_description
    }
    SEAT_CLASSES {
        int class_id PK
        string name
        string code
        int priority
    }
    SEATS {
        int seat_id PK
        int seat_config_id FK
        int class_id FK
        string seat_number
        boolean is_window
        boolean is_aisle
        boolean is_emergency_exit
        boolean has_extra_legroom
    }
    ROUTES {
        int route_id PK
        int origin_airport_id FK
        int destination_airport_id FK
        int distance_km
        string flight_type
    }
    FLIGHTS {
        bigint flight_id PK
        string flight_number
        int route_id FK
        int aircraft_id FK
        timestamp scheduled_departure
        timestamp scheduled_arrival
        timestamp actual_departure
        timestamp actual_arrival
        string status
        string gate
        string terminal
    }
    FLIGHT_SEATS {
        bigint flight_seat_id PK
        bigint flight_id FK
        int seat_id FK
        decimal base_price
        string status
        timestamp held_until
    }
    BOOKINGS {
        bigint booking_id PK
        string pnr UK
        bigint customer_id FK
        timestamp booking_date
        decimal total_amount
        string currency
        string status
        string payment_status
        timestamp expires_at
    }
    PASSENGERS {
        bigint passenger_id PK
        bigint booking_id FK
        string title
        string first_name
        string last_name
        date date_of_birth
        string passport_number
        string nationality
        string passenger_type
    }
    BOOKING_ITEMS {
        bigint item_id PK
        bigint booking_id FK
        bigint flight_id FK
        bigint passenger_id FK
        bigint flight_seat_id FK
        decimal price
        decimal discount
        bigint promotion_usage_id FK
    }
    TICKETS {
        bigint ticket_id PK
        string ticket_number UK
        bigint item_id FK
        timestamp issued_at
        string qr_code
        string status
    }
    BAGGAGE {
        bigint baggage_id PK
        bigint item_id FK
        string type
        decimal weight_kg
        decimal extra_price
    }
    CHECK_INS {
        bigint checkin_id PK
        bigint item_id FK
        string check_in_method
        string status
        timestamp checkin_time
        timestamp boarding_time
        int sequence_number
        string boarding_pass_qr
        bigint final_seat_id FK
    }
    PAYMENT_METHODS {
        int method_id PK
        string code
        string name
        string type
    }
    PAYMENTS {
        bigint payment_id PK
        bigint booking_id FK
        decimal amount
        string currency
        int method_id FK
        string transaction_ref UK
        string gateway_response
        string status
        timestamp paid_at
    }
    REFUNDS {
        bigint refund_id PK
        bigint booking_id FK
        bigint payment_id FK
        decimal amount
        string reason
        string status
        timestamp requested_at
        timestamp processed_at
    }
    FESTIVALS {
        int festival_id PK
        string name
        string description
        date start_date
        date end_date
        string region
    }
    PROMOTIONS {
        bigint promotion_id PK
        string code UK
        string name
        int festival_id FK
        string discount_type
        decimal discount_value
        decimal min_purchase
        decimal max_discount
        timestamp valid_from
        timestamp valid_until
        int usage_limit
        int used_count
        string applicable_class
        string flight_type_filter
    }
    PROMOTION_ROUTES {
        bigint promotion_id FK
        int route_id FK
    }
    PROMOTION_USAGE {
        bigint usage_id PK
        bigint promotion_id FK
        bigint booking_id FK
        bigint customer_id FK
        decimal discount_amount
        timestamp used_at
    }
    NOTIFICATIONS {
        bigint notification_id PK
        bigint customer_id FK
        string type
        string channel
        string content
        string status
        string priority
        string correlation_id
        int retry_count
        timestamp last_attempted_at
        text error_message
        timestamp scheduled_at
        timestamp sent_at
        timestamp read_at
    }
    EVENT_OUTBOX {
        bigint event_id PK
        string aggregate_type
        bigint aggregate_id
        string event_type
        jsonb payload
        string status
        int retry_count
        timestamp created_at
        timestamp published_at
    }
    AUDIT_LOGS {
        bigint log_id PK
        string entity_type
        bigint entity_id
        string action
        bigint user_id
        string user_type
        string ip_address
        jsonb details
        string correlation_id
        timestamp created_at
    }
```

---

## 6. คำอธิบายตารางในฐานข้อมูล

### 6.1 กลุ่มผู้ใช้และสมาชิก

#### `customers`
เก็บข้อมูลลูกค้าทุกคน รวมทั้งคนที่ไม่ได้สมัครสมาชิก (Guest checkout) `password_hash` ใช้ bcrypt หรือ argon2 เก็บข้อมูลส่วนตัวเช่นเลขหนังสือเดินทางสำหรับใช้ในการจองครั้งถัดไป

#### `members`
เก็บข้อมูลสมาชิกสะสมไมล์โดยเฉพาะ แยกออกจาก `customers` เพราะไม่ใช่ทุกลูกค้าจะเป็นสมาชิก ใช้ความสัมพันธ์ 1:1 (Optional) โดย:
- `tier`: ระดับสมาชิก (SILVER, GOLD, PLATINUM)
- `points_balance`: ไมล์สะสมปัจจุบัน
- `tier_expires_at`: วันหมดอายุของระดับสมาชิก

### 6.2 กลุ่มเที่ยวบินและที่นั่ง

#### `airports`
ข้อมูลสนามบินทั่วโลก ใช้ `iata_code` (เช่น BKK, DMK, NRT) และ `icao_code` `is_domestic_hub` เป็น flag สำหรับสนามบินภายในประเทศไทยที่ Mintel ใช้เป็น hub

#### `aircraft`
เครื่องบินแต่ละลำของสายการบิน อ้างอิง `seat_configurations` เพื่อบอกว่าเครื่องบินรุ่นนี้มีรูปแบบที่นั่งอย่างไร

#### `seat_configurations` + `seats`
แยกเป็น 2 ตารางเพราะเครื่องบินรุ่นเดียวกันมีผังที่นั่งเหมือนกัน เก็บผังที่นั่งครั้งเดียวต่อรุ่น `seats` เก็บคุณสมบัติของแต่ละที่นั่ง (ที่นั่งติดทางเดิน, ติดหน้าต่าง, มีพื้นที่วางขามากกว่าปกติ, ที่นั่งฉุกเฉิน)

#### `seat_classes`
ชั้นโดยสาร: Economy, Premium Economy, Business, First Class — `priority` ใช้สำหรับการเช็คอินและ Boarding ตามลำดับ

#### `routes`
เส้นทางการบิน ระหว่างสนามบินต้นทางและปลายทาง `flight_type` ระบุ DOMESTIC หรือ INTERNATIONAL ซึ่งมีผลต่อการคำนวณภาษีและกฎหมาย

#### `flights`
เที่ยวบินจริงในแต่ละวัน (ไม่ใช่แค่ schedule) ระบุเครื่องบินที่ใช้ เวลาออก เวลาถึง และสถานะ (SCHEDULED, BOARDING, DEPARTED, ARRIVED, CANCELLED, DELAYED)

#### `flight_seats`
ตารางสำคัญที่เก็บ **ที่นั่งของเที่ยวบินแต่ละเที่ยว** เพราะที่นั่งเดียวกันในเครื่องบินเดียวกันจะมีสถานะต่างกันในแต่ละเที่ยว มีฟิลด์:
- `status`: AVAILABLE, HELD (ล็อกชั่วคราว), BOOKED, BLOCKED
- `held_until`: เวลาหมดอายุการล็อกที่นั่ง (สำหรับการจองชั่วคราว)
- `base_price`: ราคาที่นั่ง (อาจต่างกันตามฤดูกาล Dynamic Pricing)

### 6.3 กลุ่มการจอง

#### `bookings`
ตารางการจองหลัก `pnr` (Passenger Name Record) เป็นรหัสจอง 6 หลักที่ผู้โดยสารใช้อ้างอิง สถานะการจอง (PENDING, CONFIRMED, CANCELLED, COMPLETED) แยกจากสถานะการชำระเงิน `expires_at` ใช้กับการจองที่ยังไม่ได้ชำระ

#### `passengers`
ผู้โดยสารในแต่ละการจอง 1 booking สามารถมีหลายผู้โดยสารได้ `passenger_type`: ADULT, CHILD, INFANT (เพราะราคาต่างกัน)

#### `booking_items`
**ตารางเชื่อมโยงสำคัญ** ที่เชื่อม Booking + Flight + Passenger + Seat เข้าด้วยกัน 1 record = 1 ผู้โดยสาร 1 เที่ยวบิน 1 ที่นั่ง — ออกแบบแบบนี้เพื่อรองรับ:
- การเดินทางหลายเที่ยว (Multi-leg) เช่น BKK → NRT → SFO
- ไป-กลับ (Round trip)
- หลายผู้โดยสารในรายการจองเดียว แต่ละคนนั่งคนละที่

#### `tickets`
E-Ticket ที่ออกให้แต่ละ booking_item มี `ticket_number` ตามมาตรฐาน IATA และ `qr_code` สำหรับสแกนเข้าสนามบิน

#### `baggage`
สัมภาระเสริม (Carry-on รวมในตั๋วแล้ว แต่ Checked Baggage อาจซื้อเพิ่ม)

#### `check_ins`
ข้อมูลการเช็คอินที่จัดการโดย Check-in Service (เปิดใช้งาน 24 ชม.ก่อนเดินทาง) มีฟิลด์สำคัญ:
- `check_in_method`: ช่องทางที่เช็คอิน (ONLINE, MOBILE, KIOSK, COUNTER) — รองรับการเช็คอินหลากหลายช่องทาง
- `status`: สถานะหลังเช็คอิน (CHECKED_IN, BOARDED, NO_SHOW)
- `checkin_time`: เวลาที่ทำการเช็คอิน
- `boarding_time`: เวลาที่ขึ้นเครื่องจริง (ต่างจาก checkin_time เพราะอาจห่างกันหลายชั่วโมง)
- `sequence_number`: ลำดับการเช็คอิน ใช้สำหรับการ Boarding ตามลำดับ
- `final_seat_id`: ที่นั่งสุดท้าย (อาจเปลี่ยนตอนเช็คอินได้ เช่น Self-service kiosk หรือเจ้าหน้าที่ย้ายที่นั่ง)
- `boarding_pass_qr`: QR Code สำหรับสแกนเข้าประตูขึ้นเครื่อง

หมายเหตุ: ช่วงเวลาเปิดเช็คอินคำนวณจาก `flights.scheduled_departure - 24 hours` (สำหรับเที่ยวบินทั่วไป) หากต้องการกำหนดช่วงเวลาเปิดเช็คอินที่ต่างกันตามเส้นทาง สามารถเพิ่ม `check_in_window_hours` ในตาราง `routes` ได้ภายหลัง

### 6.4 กลุ่มการชำระเงิน

#### `payment_methods`
รายการช่องทางชำระเงินที่รับ (Credit Card, PromptPay, QR, Bank Transfer)

#### `payments`
ธุรกรรมการชำระเงิน แยกจาก `bookings` เพราะ:
- 1 booking อาจมีหลาย payment (เช่น ชำระบางส่วน หรือชำระล้มเหลวต้องลองใหม่)
- เก็บ `transaction_ref` เพื่อ idempotency
- `gateway_response` เก็บ JSON response จาก Payment Gateway

#### `refunds`
การคืนเงิน อ้างอิงทั้ง booking และ payment เดิม เพื่อ trace ได้

### 6.5 กลุ่มโปรโมชั่น (สำคัญสำหรับเทศกาล)

#### `festivals`
เทศกาลต่างๆ เช่น สงกรานต์, ลอยกระทง, ปีใหม่, ตรุษจีน, วาเลนไทน์ มี `start_date`/`end_date` และ `region` (THAILAND, GLOBAL, CHINA ฯลฯ)

#### `promotions`
แคมเปญโปรโมชั่นแต่ละแคมเปญ ออกแบบให้ยืดหยุ่นมาก:
- `code`: รหัสโปรโมชั่น (เช่น SONGKRAN2026, NEWYEAR50)
- `festival_id`: ผูกกับเทศกาล (Optional — โปรโมชั่นทั่วไปไม่ต้องผูก)
- `discount_type`: PERCENTAGE หรือ FIXED
- `discount_value`: ตัวเลขส่วนลด
- `min_purchase` / `max_discount`: เงื่อนไขขั้นต่ำและเพดานส่วนลด
- `usage_limit` / `used_count`: จำกัดจำนวนคนใช้
- `applicable_class`: เฉพาะชั้นโดยสารบางชั้น (ALL, ECONOMY, BUSINESS)
- `flight_type_filter`: ALL, DOMESTIC, INTERNATIONAL

#### `promotion_routes`
ตาราง **Many-to-Many** ระหว่าง promotion กับ route เพราะโปรโมชั่นบางตัวใช้ได้เฉพาะบางเส้นทาง (เช่น โปรไหว้พระธาตุ ใช้ได้เฉพาะ BKK-CNX)

#### `promotion_usage`
บันทึกการใช้โปรโมชั่น เพื่อ:
- ตรวจว่าลูกค้าใช้โปรเดียวกันซ้ำหรือไม่ (กรณีกำหนด 1 คน 1 ครั้ง)
- รายงานการใช้โปรโมชั่นว่ามีคนใช้กี่คน คุ้มค่าหรือไม่

### 6.6 กลุ่มสนับสนุน

#### `notifications`
การแจ้งเตือนทุกประเภท (BOOKING_CONFIRMATION, PAYMENT_SUCCESS, FLIGHT_CHANGE, FLIGHT_DELAY, CHECK_IN_REMINDER, PROMOTION_OFFER) ผ่านช่องทาง EMAIL, SMS, PUSH

ออกแบบให้รองรับการทำงานแบบ Async ผ่าน Kafka Queue โดยมีฟิลด์สำคัญเพิ่มเติม:
- `priority`: HIGH (เช็คอิน, การชำระเงิน), NORMAL (ยืนยันการจอง), LOW (โปรโมชั่น) — ใช้จัดลำดับการประมวลผล
- `correlation_id`: ID สำหรับ trace event ผ่าน Kafka จับคู่กับ log ใน Elasticsearch ได้
- `retry_count`: จำนวนครั้งที่พยายามส่ง (สำหรับการ retry อัตโนมัติเมื่อส่งล้มเหลว)
- `last_attempted_at`: เวลาที่พยายามส่งครั้งล่าสุด
- `error_message`: ข้อความ error เมื่อส่งไม่สำเร็จ ใช้สำหรับ debug
- `scheduled_at`: เวลาที่กำหนดให้ส่ง (สำหรับการแจ้งเตือนล่วงหน้า เช่น เตือนเช็คอิน 24 ชม.ก่อนบิน)
- `status`: PENDING, QUEUED, SENT, FAILED, READ — แยกสถานะการส่งและการอ่าน

### 6.7 กลุ่ม Audit และ Event Reliability

#### `audit_logs`
บันทึก **Business Audit** ที่สำคัญและต้องการความถูกต้องสูง (ACID) เก็บใน PostgreSQL เพื่อรองรับการ query ร่วมกับข้อมูลอื่น เช่น
- การยกเลิก booking, การคืนเงิน
- การออก/ยกเลิก ticket
- การเปลี่ยนแปลงข้อมูลผู้โดยสาร
- การกระทำของเจ้าหน้าที่ (staff actions)

ฟิลด์สำคัญ:
- `entity_type` + `entity_id`: ระบุว่าเป็น log ของ entity ไหน (booking, payment, customer)
- `action`: CREATE, UPDATE, DELETE, CANCEL, REFUND
- `user_type`: CUSTOMER, STAFF, SYSTEM
- `details` (JSONB): เก็บข้อมูลก่อนและหลังการเปลี่ยนแปลง
- `correlation_id`: เชื่อมโยงกับ log ที่ละเอียดกว่าใน Elasticsearch

ส่วน **Application/System Logs** ที่มีปริมาณมหาศาล (user activity, API logs, search logs) ให้เก็บใน Elasticsearch แทน — ดูรายละเอียดในหัวข้อ 7.8

#### `event_outbox`
ตารางสำหรับ **Outbox Pattern** เพื่อรับประกันว่า event ที่ publish ไปยัง Kafka จะไม่หายแม้ระบบล่ม

หลักการทำงาน:
1. เมื่อมี business operation (เช่น confirm booking) ระบบจะ INSERT ทั้ง `bookings` และ `event_outbox` ใน **transaction เดียวกัน**
2. Background Worker จะอ่าน record ที่ `status = 'PENDING'` แล้ว publish ไป Kafka
3. เมื่อสำเร็จจะ UPDATE เป็น `status = 'PUBLISHED'` พร้อม `published_at`
4. หากล้มเหลว จะเพิ่ม `retry_count` และลองใหม่

ฟิลด์สำคัญ:
- `aggregate_type` + `aggregate_id`: ระบุว่าเป็น event ของ entity อะไร (เช่น "booking" + 12345)
- `event_type`: ประเภท event (BOOKING_CONFIRMED, PAYMENT_COMPLETED, FLIGHT_DELAYED)
- `payload` (JSONB): ข้อมูลของ event
- `status`: PENDING, PUBLISHED, FAILED

---

## 7. เหตุผลการออกแบบ (Design Rationale)

### 7.1 แยก `customers` กับ `members`
ลูกค้าทุกคนไม่ได้เป็นสมาชิก แต่สมาชิกทุกคนเป็นลูกค้า การแยกตารางทำให้:
- Query ลูกค้าทั่วไปไม่ต้อง join กับ members
- เพิ่มฟิลด์ของสมาชิก (เช่น tier, points) โดยไม่กระทบลูกค้าทั่วไป
- รองรับการลบสมาชิกได้โดยไม่ลบลูกค้า

### 7.2 แยก `seats` กับ `flight_seats`
- `seats` = ผังที่นั่งของรุ่นเครื่องบิน (Static)
- `flight_seats` = สถานะที่นั่งในเที่ยวบินจริง (Dynamic)

ทำให้ไม่ต้องสร้างที่นั่งซ้ำในแต่ละเที่ยว และสามารถ override ราคาเฉพาะเที่ยวบินได้

### 7.3 ใช้ `booking_items` เป็นตารางเชื่อม
แทนที่จะเก็บ flight_id, seat_id, passenger_id ใน bookings ตรงๆ ทำให้รองรับ:
- 1 booking → หลาย flights (เช่น ไป-กลับ, ต่อเครื่อง)
- 1 booking → หลาย passengers
- ราคาแต่ละที่นั่งแต่ละผู้โดยสารต่างกันได้

### 7.4 แยก `bookings.status` และ `payment_status`
- `status` = สถานะการจอง (PENDING, CONFIRMED, CANCELLED)
- `payment_status` = สถานะการชำระเงิน (UNPAID, PAID, REFUNDED, PARTIAL)

เช่น booking ที่ CONFIRMED แต่ payment_status = REFUNDED แสดงว่าจองสำเร็จแล้วยกเลิกและคืนเงิน

### 7.5 Hold mechanism ผ่าน `flight_seats.held_until`
ป้องกัน Race Condition ตอนหลายคนพยายามจองที่นั่งเดียวกัน โดย:
1. ตรวจสอบ `status = 'AVAILABLE'`
2. UPDATE เป็น `status = 'HELD'`, `held_until = NOW() + 15 minutes` แบบ atomic
3. มี Background Job ตรวจ HELD ที่หมดเวลา แล้วปล่อยกลับเป็น AVAILABLE

### 7.6 รองรับ Multi-currency
เก็บ `currency` ในทุกตารางที่มีเงิน (bookings, payments, refunds, promotions) เพราะลูกค้าต่างประเทศอาจชำระเป็น USD, JPY, EUR

### 7.7 รองรับโปรโมชั่นเทศกาลที่ซับซ้อน
- แยกตาราง `festivals` ออกมา ทำให้สามารถรายงานยอดขายตามเทศกาลได้
- `promotion_routes` เป็น Many-to-Many ทำให้โปรเดียวใช้ได้หลายเส้นทางหรือเฉพาะบางเส้นทาง
- `promotion_usage` ทำให้กำหนด "1 คน 1 ครั้ง" ได้

### 7.8 Hybrid Audit Storage (PostgreSQL + Elasticsearch)
แยกการจัดเก็บ Audit/Log ออกเป็น 2 ที่ตามลักษณะการใช้งาน:

| ประเภท | ที่เก็บ | เหตุผล |
|---|---|---|
| **Business Audit** (ยกเลิก booking, คืนเงิน, ออกตั๋ว) | PostgreSQL `audit_logs` | ต้องการ ACID, query ร่วมกับ relation data, มี retention ระยะยาว, อาจต้องใช้เป็นหลักฐานทางกฎหมาย |
| **Application Logs** (user activity, API logs, errors) | Elasticsearch | ปริมาณมหาศาล (ล้าน records/วัน), ต้องการ full-text search, time-series query, สามารถลบข้อมูลเก่าได้ |

**Flow การทำงาน** (ตามที่ปรากฏใน System Architecture):
1. Service ต่างๆ publish event ไปยัง Kafka
2. Audit & Logging Service consume event จาก Kafka
3. Audit Service เขียน:
   - Business audit สำคัญ → INSERT ลง PostgreSQL `audit_logs`
   - Application/system logs → ส่งต่อไปยัง Elasticsearch

**ตัวอย่าง Document Schema ใน Elasticsearch:**
```json
{
  "timestamp": "2026-05-03T10:30:00Z",
  "service": "booking-service",
  "level": "INFO",
  "event_type": "BOOKING_CREATED",
  "correlation_id": "abc-123",
  "user_id": 1234,
  "entity_type": "booking",
  "entity_id": 5678,
  "details": { "pnr": "ABC123", "total": 5400 },
  "ip_address": "1.2.3.4"
}
```

`correlation_id` เป็นกุญแจสำคัญในการเชื่อม log ระหว่าง 2 ระบบ — สามารถ query หาทุก log ที่เกี่ยวกับ business action เดียวได้

### 7.9 Outbox Pattern สำหรับ Event Reliability
เพราะการส่ง event ผ่าน Kafka เป็นแบบ async หากระบบล่มระหว่างการ publish event อาจหาย ทำให้ Notification ไม่ถูกส่ง หรือ Audit log ไม่ถูกบันทึก

แก้ปัญหาด้วย **Outbox Pattern** ผ่านตาราง `event_outbox`:

```sql
-- ตอน confirm booking ทำใน transaction เดียว
BEGIN;
  UPDATE bookings SET status = 'CONFIRMED' WHERE booking_id = 123;
  INSERT INTO event_outbox (aggregate_type, aggregate_id, event_type, payload)
  VALUES ('booking', 123, 'BOOKING_CONFIRMED', '{"pnr":"ABC123",...}');
COMMIT;

-- Background worker อ่านและ publish
SELECT * FROM event_outbox WHERE status = 'PENDING' LIMIT 100;
-- Publish to Kafka, then:
UPDATE event_outbox SET status = 'PUBLISHED', published_at = NOW() WHERE event_id = ?;
```

ผลลัพธ์: การ INSERT booking และ event เกิดพร้อมกันใน transaction เดียว — ถ้า commit สำเร็จ event จะถูก publish แน่นอน (รับประกัน At-Least-Once Delivery)

---

## 8. Indexes และ Performance

### Indexes ที่สำคัญ

| ตาราง | Index | เหตุผล |
|---|---|---|
| `flights` | `(route_id, scheduled_departure)` | ค้นหาเที่ยวบินตามเส้นทางและวันที่ |
| `flights` | `flight_number` | อ้างอิงด้วยรหัสเที่ยวบิน |
| `flight_seats` | `(flight_id, status)` | นับที่ว่างของเที่ยวบิน |
| `flight_seats` | `held_until` | Background job ปล่อยที่นั่งที่หมดเวลา |
| `bookings` | `pnr` (UNIQUE) | ค้นหา booking ด้วย PNR |
| `bookings` | `(customer_id, booking_date DESC)` | ดูประวัติการจองของลูกค้า |
| `passengers` | `booking_id` | ดึงผู้โดยสารทั้งหมดในการจอง |
| `payments` | `transaction_ref` (UNIQUE) | Idempotency |
| `promotions` | `code` (UNIQUE) | ค้นหาด้วยรหัสโปรโมชั่น |
| `promotions` | `(valid_from, valid_until)` | กรองโปรที่ยังใช้ได้ |
| `promotion_usage` | `(promotion_id, customer_id)` | ตรวจการใช้ซ้ำ |
| `check_ins` | `item_id` (UNIQUE) | 1 booking_item เช็คอินได้ครั้งเดียว |
| `check_ins` | `(status, checkin_time)` | รายงานสถานะการเช็คอินรายเที่ยวบิน |
| `notifications` | `(status, scheduled_at)` | Worker ดึงงานที่รอส่งและถึงเวลา |
| `notifications` | `correlation_id` | trace ข้าม Elasticsearch |
| `event_outbox` | `(status, created_at)` | Worker ดึง event ที่ pending ตามลำดับ |
| `audit_logs` | `(entity_type, entity_id)` | ดูประวัติการเปลี่ยนแปลงของ entity |
| `audit_logs` | `correlation_id` | จับคู่กับ application log ใน Elasticsearch |

### Caching Strategy (Redis)

- **Flight Search Results** — Cache 5 นาที (ค้นหาเที่ยวบินซ้ำๆ ในเส้นทางเดิม)
- **Seat Map** — Cache 30 วินาที (ที่นั่งว่างเปลี่ยนเร็ว)
- **Promotion validation** — Cache 1 นาที
- **Airport / Aircraft data** — Cache 24 ชั่วโมง (เปลี่ยนน้อย)

### Partitioning Strategy

ตาราง `flights` และ `bookings` มีข้อมูลเยอะ ใช้การแบ่งตาม `scheduled_departure` หรือ `booking_date` เป็นรายเดือน เพื่อให้ Query เที่ยวบิน/การจองในช่วงเวลาเร็วขึ้น และข้อมูลเก่าย้ายไป Archive ได้

---

## 9. ความปลอดภัยและการตรวจสอบ

### Encryption
- **At rest**: เข้ารหัสข้อมูลส่วนบุคคล เช่น `passport_number`, `phone` ด้วย AES-256
- **In transit**: ใช้ TLS 1.3 ทุกการเชื่อมต่อ
- **Password**: bcrypt หรือ argon2 (ห้ามเก็บ plain text)

### PCI-DSS Compliance
- **ไม่เก็บเลขบัตรเครดิต** ในฐานข้อมูลของเรา ใช้ Tokenization จาก Payment Gateway
- เก็บได้เฉพาะ 4 ตัวสุดท้ายของบัตร และ token

### Audit Logging (Hybrid Strategy)
ใช้แนวทางผสมเพื่อจัดการ audit/log ตามลักษณะการใช้งาน (รายละเอียดเต็มอยู่ในหัวข้อ 7.8)

**PostgreSQL `audit_logs`** — เก็บ Business Audit สำคัญ:

```
audit_logs (
  log_id BIGINT PK,
  entity_type VARCHAR,    -- 'booking', 'payment', 'customer'
  entity_id BIGINT,
  action VARCHAR,         -- 'CREATE', 'UPDATE', 'DELETE', 'CANCEL', 'REFUND'
  user_id BIGINT,
  user_type VARCHAR,      -- 'CUSTOMER', 'STAFF', 'SYSTEM'
  ip_address INET,
  details JSONB,          -- ข้อมูลก่อน/หลังการเปลี่ยนแปลง
  correlation_id VARCHAR, -- เชื่อมกับ Elasticsearch log
  created_at TIMESTAMP
)
```

**Elasticsearch (Log Storage)** — เก็บ Application/System Logs:
- User activity (search, view, click)
- API request/response logs
- Performance metrics และ error logs
- การส่ง notification (debug)

ทั้ง 2 ระบบใช้ `correlation_id` ร่วมกันเพื่อ trace event เดียวกันได้ข้ามระบบ

### Soft Delete
ตารางสำคัญใช้ `deleted_at` (Soft Delete) แทน DELETE จริงๆ เพื่อให้สามารถกู้คืนและตรวจสอบย้อนหลังได้

---

## สรุป

ระบบขายตั๋วเครื่องบิน Mintel ออกแบบให้:

1. **ขยายได้** — Microservices แยกตามโดเมน 8 services รวม Check-in และ Audit
2. **เร็ว** — Caching ผ่าน Redis และ Indexes ที่เหมาะสม
3. **ปลอดภัย** — Encryption, PCI-DSS, Hybrid Audit (PostgreSQL + Elasticsearch)
4. **ยืดหยุ่นกับโปรโมชั่น** — รองรับเทศกาล หลายเส้นทาง หลายชั้นโดยสาร
5. **รองรับการเดินทางซับซ้อน** — Multi-leg, ไป-กลับ, หลายผู้โดยสาร
6. **ป้องกันการจองซ้อน** — Hold mechanism ผ่าน `flight_seats.held_until`
7. **เชื่อถือได้กับ Async Events** — Outbox Pattern + Notification retry mechanism
8. **Traceable** — `correlation_id` ทุก event ตั้งแต่ booking → notification → audit log
