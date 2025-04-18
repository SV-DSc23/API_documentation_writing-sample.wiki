
**Domain:** Software networking / IoT  
**Version:** 01.00.0  
**Last Updated:** April 18, 2025  
**Base URL:** `https://api.iotnetwork.com/v1`


## 1. Overview

> The IoT device management API enables secure and scalable management of devices in an IoT network.

**Common Use Cases**

* Remotely register and configure edge devices
* Fetch device health and telemetry data
* Update firmware or operational parameters
* Manage the device lifecycle from provisioning to decommissioning


## 2. Getting started

### API Key and Secret

> To access the IoT device management API, you need to generate an API key and secret from your user dashboard. This key pair is tied to your user account and grants access based on your assigned role permissions. These credentials are used to obtain an OAuth 2.0 bearer token for authorized API access.

> Generating a new API key invalidates the previous API key.


### Prerequisites

To use this feature, you must have:
* A registered account with the IoT device management platform
* Appropriate user role permissions to generate API credentials.


### Instructions

1. Log in to your IoT Device Management dashboard.
2. Click **username** in the top-right corner.
3. Select **API Access** from the dropdown menu.
4. Click **Generate API Key**.
>  Note: If you already have an active key, then the button displays **Generate New API Key**.
5. Make a note of the key and secret as you will not be able to retrieve them again after you close the page.


### Using the API key and secret

> Use the generated key and secret to request an access token as shown in the next section.


## 3. Authentication

* This API uses bearer token authentication.
* All requests must include an authorization header with a valid bearer token.


## 4. Getting an access token (OAuth2-Compatible)

> You need to generate a bearer token before accessing any functionality of the API.


**Token Endpoint** 
 
`https://auth.iotnetwork.com/token`


### Request (using client credentials grant)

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

## 5. API Endpoints


### Registering a device

`POST /devices`

> Registers a new IoT device with metadata and configuration parameters.


**Request headers**

`Authorization: Bearer <your_token_here>`

`Content-Type: application/json`


**Request body**

`{`
  
  `"deviceId": "sensor-001",`
  
  `"type": "temperature-sensor",`
  
  `"location": "Plant 2 - Zone A",`
  
  `"config": {`
              `"samplingRate": "5s",`
              `"threshold": 75`
            `}`

`}`


**Response (201 created)**

`"message": "Device registered successfully",`

`"deviceId": "sensor-001"`


### Listing all devices

`GET /devices`


**Request headers**

`Authorization: Bearer <your_token_here>`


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


### Getting device details


**Example request**

`GET /devices/sensor-001`

`Authorization: Bearer <your_token_here>`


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


### Update device configuration

`PUT /devices/{id}`


**Request headers**

`Authorization: Bearer <your_token_here>`

`Content-Type: application/json`


**Request body**
 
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


### Delete a device

`DELETE /devices/{id}`

> Deactivates and removes the specified device from the registry.


**Request example**

`DELETE /devices/sensor-001`

`Authorization: Bearer <your_token_here>`


**Response**

`{`
  `"message": "Device deleted"`
`}`


## 6. Error codes

Status Code | Description
-- | --
200 | OK
201 | Created
400 | Bad Request (e.g., missing fields)
401 | Unauthorized (invalid/missing token)
404 | Device Not Found
500 | Internal Server Error


## 7. Code samples

### cURL

`curl -X GET https://api.iotnetwork.com/v1/devices -H "Authorization: Bearer your_token_here"`


### Python (using requests)

`import requests`

`headers = {"Authorization": "Bearer your_token_here"}`

`res = requests.get("https://api.iotnetwork.com/v1/devices", headers=headers)`

`print(res.json())`


## 8. Rate limits and support

* Rate Limit: 1000 requests per day per token
* Support: contact [support@iotnetwork.com](mailto:support@iotnetwork.com)