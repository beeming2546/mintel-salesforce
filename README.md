# Mintel × Salesforce Integration

Project ฝึกหัดสำหรับเตรียมงาน IT Consultant ที่ M-Intelligence

## เป้าหมาย
ใช้ระบบจองตั๋วเครื่องบิน Mintel (ที่ออกแบบไว้แล้ว) เป็น use case 
เพื่อเรียนรู้ Salesforce ecosystem + Claude Code workflow

## Roadmap
- [x] Week 1: Setup environment + onboard Mintel context
- [ ] Week 2: Salesforce foundation + object mapping
- [ ] Week 3: Build webhook integration
- [ ] Week 4: Edge cases + documentation

## Tech Stack
- **Backend (existing)**: Node.js, Express, PostgreSQL
- **CRM (new)**: Salesforce Sales Cloud + Service Cloud
- **Integration**: REST API, OAuth 2.0, LINE Messaging API
- **AI**: Claude Code (in VS Code)

## Author
Beem — IT Consultant @ M-Intelligence

# Mintel Airline Booking System on Salesforce

> Production-grade airline reservation system built on Salesforce Platform — featuring custom objects, automation, and enterprise-level edge case handling.

## 🎯 Project Overview

Mintel is an end-to-end airline booking system designed and implemented on Salesforce, demonstrating full-stack platform development from data modeling to deployment.

**Built by**: Beem (Thanakorn Sombatsathaporn)  
**Duration**: 4 weeks  
**Role**: Solo Developer/Consultant

## 🏗️ Architecture

​```
Customer (Account)
   └─ Booking__c (PNR auto-generated)
        ├─ Flight__c (Lookup)
        └─ Payment__c (Master-Detail)
             └─ Roll-up: Total Paid
​```
## ✨ Key Features

### Data Modeling
- 3 Custom Objects (Booking, Flight, Payment)
- Mixed relationships (Lookup + Master-Detail)
- Auto-generated PNR (MNT-XXXX format)

### Automation
- **Record-Triggered Flow**: Auto-set Confirmed At / Cancelled At
- **Apex Trigger**: Overbook prevention + Available Seats management
- **Roll-up Summary**: Real-time Total Paid calculation

### Data Integrity
- 4 Validation Rules (cross-field business logic)
- Unique Idempotency Key (Double Charge prevention)
- Field-Level Security

### Visualization
- 3 Reports (Bookings by Status, Revenue by Customer, Flight Utilization)
- 1 Dashboard (Mintel Overview)

## 🛡️ Edge Case Handling

| Scenario | Solution |
|---|---|
| Overbook (seats = 0) | Apex Before-Trigger validation |
| Double charge | Idempotency Key + Unique constraint |
| Race condition | Documented for FOR UPDATE implementation |
| PDPA compliance | Lookup design preserves audit trail |

## 🛠️ Tech Stack

- **Platform**: Salesforce (Developer Edition)
- **Languages**: Apex, SOQL
- **Tools**: Object Manager, Flow Builder, Developer Console
- **Patterns**: Bulkification, Defense in Depth, AAA Testing

## 📊 Metrics

- **Test Coverage**: 100% on BookingTrigger
- **Validation Rules**: 4
- **Flows**: 2 (Active)
- **Apex Classes**: 4

## 🎓 Key Learnings

1. **Flow First, Apex When Necessary** — Choose right tool for job
2. **Order of Execution** — Validation runs before After-Save Flow
3. **Bulkification** — Always query outside loops
4. **Edge Case Mindset** — Test what shouldn't happen

## 📚 Documentation

- [Technical Architecture](docs/technical-architecture.md)
- [User Manual](docs/user-manual.md)
- [Edge Case Results](docs/edge-cases-results.md)
- [Design Decisions](docs/design-decisions.md)

## 🚀 Future Improvements

- [ ] FOR UPDATE for race condition (Apex)
- [ ] PDPA anonymize Flow
- [ ] Multi-leg booking (junction object)
- [ ] Auto-refund flow

---

**Contact**: www.linkedin.com/in/Thanakorn-Sombatsathaporn 
**Project Type**: Self-directed learning + portfolio