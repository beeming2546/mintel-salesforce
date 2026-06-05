# Mintel — User Manual

## 👤 For: Sales Agents

### How to Create a Booking

1. Click **App Launcher** (9 dots top-left)
2. Search **"Bookings"**
3. Click **New**
4. Fill in:
   - **Customer**: Search and select
   - **Flight**: Search flight number
   - **Status**: Usually start with PENDING
   - **Total Amount**: In Thai Baht
5. Click **Save**

### How Status Works

| Status | Meaning | When to Use |
|---|---|---|
| PENDING | Initial state | Customer browsing |
| HELD | Temporarily reserved | 15-min hold during payment |
| CONFIRMED | Paid & confirmed | After successful payment |
| CANCELLED | Customer cancelled | Always add reason |
| EXPIRED | Hold expired | Auto by system |

### Adding a Payment

1. Open the booking
2. Click **Related** tab
3. Find **Payments** section → **New**
4. Fill:
   - Amount (matches booking)
   - Currency: THB
   - Payment Method
   - **Idempotency Key**: Use format `req-YYYY-MM-DD-XXXX`
5. Save → Total Paid updates automatically

### Common Errors

| Error | Reason | Solution |
|---|---|---|
| "ที่นั่งเต็ม" | Flight has 0 seats | Choose different flight |
| "duplicate value" | Idempotency Key already exists | Use new unique key |
| "Total Amount must be > 0" | Negative or zero amount | Enter positive number |
| "Cancellation Reason required" | Cancelled without reason | Fill reason field |

## 📊 Reports

- **Bookings by Status**: See breakdown by status
- **Revenue by Customer**: Top customers by spend
- **Flight Utilization**: Available seats per flight

## 🆘 Support

Contact: [your-email]