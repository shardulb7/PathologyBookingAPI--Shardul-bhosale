# PathologyBookingAPI--Shardul-bhosale

# Pathology Booking API

A RESTful ASP.NET Core Web API for a Pathology Lab Booking System.

This project allows patients to:
- View available diagnostic tests
- Get smart package recommendations
- Compare individual test prices vs package prices
- Confirm pathology bookings

Built using:
- ASP.NET Core Web API (.NET 8)
- Swagger/OpenAPI
- In-Memory Data
- REST Architecture

---

# Features

## 1. Test Master API
Manage and retrieve available pathology tests.

### Sample Tests
- CBC
- Lipid Profile
- Serum Creatinine
- Liver Function Test
- Thyroid Profile

---

## 2. Package Recommendation Engine

The system intelligently:
- Detects overlapping tests
- Suggests best matching packages
- Calculates savings
- Recommends package only if:

Savings >= 10%

---

## 3. Booking API

Patients can:
- Select tests
- Choose recommended package
- Confirm booking


# API Endpoints

## Root Endpoint

GET /

Response:

Pathology Booking API Running

---

# Test APIs

## Get All Tests

GET /api/test

---

# Package APIs

## Get All Packages

GET /api/package

---

# Booking APIs

## Suggest Packages

POST /api/booking/suggest

### Request Body

```json
{
  "patientId": 1,
  "testIds": [1, 2, 3]
}
