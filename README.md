#  INYA AI AIRLINES – Knowledge Base

This repository contains the **knowledge base for INYA AI AIRLINES**. It stores all structured data required for flight booking, cancellations, and status checks.

It includes **airports, flights, fare rules, bookings, and cabin classes** in JSON format.

Deployed for API usage and WhatsApp integration.

---

##  Features

* Stores details of all **airports** with codes, cities, and names
* Maintains **flights** with schedules, fares, stops, and duration
* Stores **bookings** with passenger details, PNR, fare, and status
* Stores **fare rules and cabin class policies** (cancellation, baggage, seat selection, meal)
* Easy integration with Node.js / Express.js APIs
* Provides JSON data for WhatsApp booking notifications

---

## 📂 Project Structure

```
airports.json          # List of airports with codes, cities, and names
flights.json           # Available flights with schedules, fares, and stops
booking.json           # Confirmed bookings with passenger info, PNR, fare, and status
fare_rules.json        # Cancellation and refund rules
README.md              # Project documentation
```

---

##  JSON Data Examples

### 1️⃣ Cabin Classes & Policies (cabin_classes.json)

```json
{
  "Economy": {
    "cancellation_policy": {
      "gt_72_hours": { "fee_per_passenger": 2000, "is_refundable": true },
      "24_to_72_hours": { "fee_per_passenger": 3500, "is_refundable": true },
      "lt_24_hours": { "fee_per_passenger": 5000, "is_refundable": false }
    },
    "change_fee_per_passenger": 2500,
    "checked_baggage_allowance": "15kg",
    "seat_selection_fee": 500,
    "meal_included": false
  },
  "Business": {
    "cancellation_policy": {
      "gt_72_hours": { "fee_per_passenger": 0, "is_refundable": true },
      "24_to_72_hours": { "fee_per_passenger": 1000, "is_refundable": true },
      "lt_24_hours": { "fee_per_passenger": 2000, "is_refundable": true }
    },
    "change_fee_per_passenger": 1000,
    "checked_baggage_allowance": "40kg",
    "seat_selection_fee": 0,
    "meal_included": true
  }
}
```

---

### 2️⃣ Flights (flights.json)

```json
[
  {
    "flight_id": "SL-101",
    "airline_name": "INYA AI AIRLINES",
    "origin_iata": "DEL",
    "destination_iata": "BOM",
    "departure_time_local": "06:00",
    "arrival_time_local": "08:15",
    "duration_minutes": 135,
    "stops": 0,
    "available_fares": [
      { "fare_family": "Economy", "base_fare_inr": 4500 },
      { "fare_family": "Business", "base_fare_inr": 8500 }
    ]
  },
  {
    "flight_id": "SL-102",
    "airline_name": "INYA AI AIRLINES",
    "origin_iata": "DEL",
    "destination_iata": "BOM",
    "departure_time_local": "12:30",
    "arrival_time_local": "14:45",
    "duration_minutes": 135,
    "stops": 0,
    "available_fares": [
      { "fare_family": "Economy", "base_fare_inr": 5200 },
      { "fare_family": "Business", "base_fare_inr": 9500 }
    ]
  }
]
```

---

### 3️⃣ Bookings (booking.json)

```json
[
  {
    "pnr": "ZX1AB2",
    "last_name": "Sharma",
    "contact_phone": "+919876543210",
    "flight_id": "SL-103",
    "origin_iata": "DEL",
    "destination_iata": "BOM",
    "depart_date": "2025-10-12",
    "cabin_class": "Flexi",
    "fare_family": "Saver",
    "pax_adults": 2,
    "pax_children": 0,
    "total_fare": 11800,
    "status_code": "Scheduled",
    "status_last_updated": "2025-09-26T14:05:00+05:30"
  },
  {
    "pnr": "AB9XY1",
    "last_name": "Verma",
    "contact_phone": "+919812345678",
    "flight_id": "SL-101",
    "origin_iata": "BLR",
    "destination_iata": "MAA",
    "depart_date": "2025-10-15",
    "cabin_class": "Premium",
    "fare_family": "Flexi",
    "pax_adults": 1,
    "pax_children": 1,
    "total_fare": 14200,
    "status_code": "Delayed",
    "status_last_updated": "2025-09-26T15:20:00+05:30"
  }
]
```

---

### 4️⃣ Airports (airports.json)

```json
[
  { "iata_code": "DEL", "city": "New Delhi", "airport_name": "Indira Gandhi International Airport", "country": "India" },
  { "iata_code": "BOM", "city": "Mumbai", "airport_name": "Chhatrapati Shivaji Maharaj International Airport", "country": "India" },
  { "iata_code": "BLR", "city": "Bengaluru", "airport_name": "Kempegowda International Airport Bengaluru", "country": "India" },
  { "iata_code": "MAA", "city": "Chennai", "airport_name": "Chennai International Airport", "country": "India" }
]
```

---

##  Tech Stack

* JSON-based knowledge base
* Node.js / Express.js APIs read this data for bookings, cancellations, and status checks
* Used in WhatsApp message notifications for passenger bookings

---

##  Author

Built by Vishal (Pixel Pirates Team) for INYA AI AIRLINES Hackathon 

---
