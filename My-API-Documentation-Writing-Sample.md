# IoT Device Management API Documentation

**Domain:** Software Networking / IoT  
**Version:** 1.1  
**Last Updated:** April 18, 2025  
**Base URL:** `https://api.iotnetwork.com/v1`

---

## 1. Overview

The IoT Device Management API enables secure and scalable management of devices in an IoT network.

**Common Use Cases**

- Remotely register and configure edge devices
- Fetch device health and telemetry data
- Update firmware or operational parameters
- Manage the device lifecycle from provisioning to decommissioning

---

## 2. Authentication

* This API uses Bearer Token Authentication.
* All requests require an `Authorization` header with a valid token.


## 3. How to Get an Access Token (OAuth2-Compatible)

You need to generate a bearer token before accessing any functionality of the API.


**Token Endpoint** 
 
`https://auth.iotnetwork.com/token`


### Request (Using client credentials grant)

`POST /token`

`Host: auth.iotnetwork.com`

`Content-Type: application/x-www-form-urlencoded`

`grant_type=client_credentials&`

`client_id=YOUR_CLIENT_ID&`

`client_secret=YOUR_CLIENT_SECRET`


### Response

`{`
  
`"access_token": "your_token_here",`

  `"token_type": "Bearer",`

  `"expires_in": 3600`

`}`

## 4. API Endpoints


### Register a Device

`POST /devices`

Registers a new IoT device with metadata and configuration parameters.


**Request Headers**

`Authorization: Bearer <your-access-token>`

`Content-Type: application/json`


**Request Body**

`{`
  
  `"deviceId": "sensor-001",`
  
  `"type": "temperature-sensor",`
  
  `"location": "Plant 2 - Zone A",`
  
  `"config": {`
              `"samplingRate": "5s",`
              `"threshold": 75`
            `}`

`}`


**Response (201 Created)**

`"message": "Device registered successfully",`

`"deviceId": "sensor-001"`


### List All Devices

`GET /devices`


**Request Headers**

`Authorization: Bearer <your-access-token>`


**Response (200 OK)**
 
`{`
    `"deviceId": "sensor-001",`
    `"type": "temperature-sensor",`
    `"status": "active"`
`},`

`{`
    `"deviceId": "actuator-002",`
    `"type": "valve-controller",`
    `"status": "offline"`
`}`


### Get Device Details


**Example Request**

`GET /devices/sensor-001`

`Authorization: Bearer <your-access-token>`


**Response**

`{`
  
   `"deviceId": "sensor-001",`
   
   `"type": "temperature-sensor",`
   
   `"location": "Plant 2 - Zone A",`
  
   `"status": "active",`
  
   `"config": {`
               `"samplingRate": "5s",`
               `"threshold": 75`
             `}`

`}`


### Update Device Configuration

`PUT /devices/{id}`


**Request Headers**

`Authorization: Bearer <your-access-token>`

`Content-Type: application/json`


**Request Body**
 
`{`
  
`"config": {`
            `"samplingRate": "10s",`
            `"threshold": 80`
          `}`

`}`


**Response**

`{`
 `"message": "Configuration updated"`
`}`


### Delete a Device

`DELETE /devices/{id}`

`Deactivates and removes a device from the registry.`


**Request Example**

`DELETE /devices/sensor-001`

`Authorization: Bearer <your-access-token>`


**Response**

`{`
  `"message": "Device deleted"`
`}`


## 5. Error Codes

Status Code | Description
-- | --
200 | OK
201 | Created
400 | Bad Request (e.g., missing fields)
401 | Unauthorized (invalid/missing token)
404 | Device Not Found
500 | Internal Server Error


## 6. Code Samples

### cURL

`curl -X GET https://api.iotnetwork.com/v1/devices -H "Authorization: Bearer your_token_here"`


### Python (using requests)

`import requests`

`headers = {"Authorization": "Bearer your_token_here"}`

`res = requests.get("https://api.iotnetwork.com/v1/devices", headers=headers)`

`print(res.json())`


## 7. Rate Limits & Support

* Rate Limit: 1000 requests per day per token
* Support: Contact [support@iotnetwork.com](mailto:support@iotnetwork.com)