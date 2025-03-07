# Organic Certification Verification API - API Design Document

## Overview
The Organic Certification Verification API provides users with an easy way to verify organic food product certifications in India. This API fetches certification data from official sources such as Jaivik Bharat (FSSAI), APEDA, and PGS-India.

## API Endpoints

### **1. Verify Organic Certification**
#### **Endpoint:**
```
GET /verify-certification
```
#### **Query Parameters:**
| Parameter | Type   | Description                   |
| --------- | ------ | ----------------------------- |
| brand     | string | Brand name to verify          |
| product   | string | Product name to verify        |
| cert_id   | string | Certification ID to validate  |
| zip       | string | (Optional) Filter by location |

#### **Example Request:**
```
GET /verify-certification?brand=OrganicFarms&product=Turmeric
```
#### **Example Response:**
```json
{
  "brand": "Organic Farms India",
  "product": "Organic Turmeric",
  "certified": true,
  "certification_id": "FSSAI-12345",
  "certifying_agency": "Jaivik Bharat",
  "valid_until": "2026-01-01"
}
```

---

### **2. Search Certified Organic Brands**
#### **Endpoint:**
```
GET /search-brands
```
#### **Query Parameters:**
| Parameter | Type   | Description                                 |
| --------- | ------ | --------------------------------------------- |
| name      | string | Partial or full brand name                  |
| category  | string | (Optional) Product category (e.g., grains, dairy) |
| zip       | string | (Optional) Filter by location               |

#### **Example Request:**
```
GET /search-brands?name=Organic
```
#### **Example Response:**
```json
[
  {
    "brand": "Organic Farms India",
    "certifying_agency": "Jaivik Bharat",
    "certification_id": "FSSAI-12345"
  },
  {
    "brand": "Organic Foods Pvt Ltd",
    "certifying_agency": "APEDA",
    "certification_id": "APEDA-98765"
  }
]
```

---

### **3. List Certified Products**
#### **Endpoint:**
```
GET /certified-products
```
#### **Query Parameters:**
| Parameter | Type   | Description                                        |
| --------- | ------ | -------------------------------------------------- |
| category  | string | Product category (e.g., vegetables, dairy, grains) |
| zip       | string | (Optional) Filter by location                      |

#### **Example Request:**
```
GET /certified-products?category=grains
```
#### **Example Response:**
```json
[
  {
    "product": "Organic Wheat",
    "brand": "Nature’s Harvest",
    "certifying_agency": "PGS-India",
    "certification_id": "PGS-67890"
  },
  {
    "product": "Organic Rice",
    "brand": "Earth Foods",
    "certifying_agency": "Jaivik Bharat",
    "certification_id": "FSSAI-45678"
  }
]
```

---

### **4. Get Certification Details by ID**
#### **Endpoint:**
```
GET /certification-details
```
#### **Query Parameters:**
| Parameter | Type   | Description                          |
| --------- | ------ | ------------------------------------ |
| cert_id   | string | Certification ID to retrieve details |

#### **Example Request:**
```
GET /certification-details?cert_id=FSSAI-12345
```
#### **Example Response:**
```json
{
  "certification_id": "FSSAI-12345",
  "brand": "Organic Farms India",
  "product": "Organic Turmeric",
  "certifying_agency": "Jaivik Bharat",
  "valid_from": "2023-01-01",
  "valid_until": "2026-01-01"
}
```

---

### **5. Get Organic Stores by Location**
#### **Endpoint:**
```
GET /organic-stores
```
#### **Query Parameters:**
| Parameter | Type   | Description                      |
| --------- | ------ | -------------------------------- |
| zip       | string | ZIP code for store lookup        |
| city      | string | (Optional) City for store lookup |

#### **Example Request:**
```
GET /organic-stores?zip=110001
```
#### **Example Response:**
```json
[
  {
    "store_name": "Fresh Organic Market",
    "location": "Connaught Place, Delhi",
    "contact": "+91-9876543210"
  },
  {
    "store_name": "Green Fields Store",
    "location": "South Delhi",
    "contact": "+91-9988776655"
  }
]
```

## Next Steps
- Implement the **first API endpoint** `/verify-certification` with test data.
- Define authentication and API usage limits.
- Expand to additional endpoints based on user demand.

---

This document will evolve as we develop the API further.
