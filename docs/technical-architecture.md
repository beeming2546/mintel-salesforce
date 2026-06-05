# Mintel — Technical Architecture

## 📦 Data Model

### Object Relationships

| Parent | Child | Type | Reason |
|---|---|---|---|
| Account | Booking__c | Lookup | Preserve booking history if customer deleted (audit) |
| Flight__c | Booking__c | Lookup | Flight exists independent of bookings |
| Booking__c | Payment__c | Master-Detail | Payment meaningless without booking + need roll-up |

### Field Inventory

#### Booking__c (13 fields)
- **PNR** (Auto Number: MNT-{0000})
- **Customer** (Lookup → Account)
- **Flight** (Lookup → Flight__c)
- **Status** (Picklist: PENDING/HELD/CONFIRMED/CANCELLED/EXPIRED)
- **Booking_Type** (Picklist: ONE_WAY/ROUND_TRIP/MULTI_CITY)
- **Total_Amount** (Currency)
- **Total_Paid** (Roll-up Summary)
- **Hold_Expires_At**, **Confirmed_At**, **Cancelled_At** (DateTime)
- **Cancellation_Reason** (Long Text)
- **Correlation_ID** (Text: distributed tracing)

#### Flight__c (8 fields)
- Flight_Number, Origin_Airport, Destination_Airport
- Departure_Time, Arrival_Time
- Total_Seats, Available_Seats
- Status, Aircraft_Type

#### Payment__c (7 fields)
- Payment_Number (Auto), Booking (Master-Detail)
- Amount, Currency, Payment_Method
- Status, Gateway_Transaction_ID
- **Idempotency_Key** (Unique — prevents double charge)

## 🔄 Automation Architecture

### Order of Execution
System Validation
Before Trigger (Overbook check) ⭐
Custom Validation Rules
Save record
After Trigger (Seat reduction) ⭐
After-Save Flow (Confirmed At, Cancelled At)
Roll-up Summary (Total Paid)
Commit to DB

### Flows
| Flow | Trigger | Action |
|---|---|---|
| Set Confirmed Date | Status = CONFIRMED | Auto-fill Confirmed_At |
| Check Status (Decision) | Any update | If CANCELLED → Cancelled_At |

### Apex Trigger: BookingTrigger
- **Before**: Validate Available_Seats > 0 (prevent overbook)
- **After**: Reduce Available_Seats on Flight

### Test Class
- BookingTriggerTest: 100% coverage
- Pattern: Arrange-Act-Assert

## 🛡️ Defense in Depth
Layer 1: Database (Unique constraints)
Layer 2: Validation Rules (4)
Layer 3: Apex Triggers (overbook)
Layer 4: Flow Automation (auto-fill)

## 🎨 UI Architecture
- Custom App: Sales App
- Tabs: Bookings, Flights, Payments (✈️ icon)
- Page Layout: 4 sections (Booking Info / Financial / Timeline / System)
- Dashboard: Mintel Overview (4 components)