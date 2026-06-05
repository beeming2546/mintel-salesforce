# Mintel Architecture Diagram

## Data Model
\```mermaid
erDiagram
    Account ||--o{ Booking : "has bookings"
    Flight ||--o{ Booking : "scheduled on"
    Booking ||--|{ Payment : "has payments"
    
    Account {
        Id Id
        String Name
    }
    
    Booking {
        Id Id PK
        String PNR "Auto: MNT-XXXX"
        Picklist Status
        Currency Total_Amount
        Currency Total_Paid "Roll-up"
        DateTime Confirmed_At
        DateTime Cancelled_At
    }
    
    Flight {
        Id Id PK
        String Flight_Number
        String Origin_Airport
        String Destination_Airport
        Integer Total_Seats
        Integer Available_Seats
    }
    
    Payment {
        Id Id PK
        String Payment_Number "Auto: PAY-XXXX"
        Currency Amount
        Picklist Status
        String Idempotency_Key "Unique"
    }
\```

## Automation Flow
\```mermaid
flowchart TD
    A[User saves Booking] --> B{Before Trigger}
    B -->|Status=CONFIRMED| C{Check Available Seats}
    C -->|> 0| D[Validation Rules]
    C -->|= 0| E[❌ Error: ที่นั่งเต็ม]
    D --> F[Save Record]
    F --> G{After Trigger}
    G --> H[Reduce Available Seats]
    F --> I{Flow Decision}
    I -->|CONFIRMED| J[Set Confirmed At]
    I -->|CANCELLED| K[Set Cancelled At]
\```