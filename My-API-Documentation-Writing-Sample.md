# IoT Device Management API Documentation

**Domain:** Software Networking / IoT  
**Version:** 1.1  
**Base URL:** `https://api.iotnetwork.com/v1`

---

## 1. Overview

This RESTful API enables secure and scalable management of IoT devices.  
Common use cases:
- Register and configure edge devices
- Fetch device health and telemetry
- Update firmware/configs
- Manage device lifecycle

---

## 2. Authentication

Use Bearer token in the header:

---

Authorization: Bearer

## 3. Get Access Token (OAuth2-Compatible)

```http
POST /token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET


**Response:**
{
  "access_token": "your_token_here",
  "token_type": "Bearer",
  "expires_in": 3600
}

## 4. API Endpoints

**Register a Device**

POST /devices

{
  "deviceId": "sensor-001",
  "type": "temperature-sensor",
  "location": "Plant 2 - Zone A",
  "config": {
    "samplingRate": "5s",
    "threshold": 75
  }
}

**Status code: 201 Created**

{
  "message": "Device registered successfully",
  "deviceId": "sensor-001"
}

**List All Devices**

GET /devices

**Status code: 200 OK**

[
  {
    "deviceId": "sensor-001",
    "type": "temperature-sensor",
    "status": "active"
  },
  {
    "deviceId": "actuator-002",
    "type": "valve-controller",
    "status": "offline"
  }
]

**Get Device Details**

GET /devices/{id}

**Status code: 200 OK**

{
  "deviceId": "sensor-001",
  "type": "temperature-sensor",
  "location": "Plant 2 - Zone A",
  "status": "active",
  "config": {
    "samplingRate": "5s",
    "threshold": 75
  }
}

**Update Configuration**

PUT /devices/{id}

Request:

{
  "config": {
    "samplingRate": "10s",
    "threshold": 80
  }
}

**Status code: 200 OK**

{
  "message": "Configuration updated"
}

**Delete a Device**

DELETE /devices/{id}

**Status code: 200 OK**
***


{
  "message": "Device deleted"
}

## 5. Error Codes

Status
Description
200
OK
201
Created
400
Bad Request
401
Unauthorized
404
Not Found
500
Internal Server Error


## 6. Code Samples

**cURL**

curl -X GET https://api.iotnetwork.com/v1/devices \
  -H "Authorization: Bearer your_token_here"

**Python**

**import requests**

headers = {"Authorization": "Bearer your_token_here"}
res = requests.get("https://api.iotnetwork.com/v1/devices", headers=headers)
print(res.json())

## 7. Rate Limits & Support
	•	1000 requests/day per token
	•	Contact: support@iotnetwork.com

