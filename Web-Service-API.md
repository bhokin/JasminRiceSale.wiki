# Overview

The service provided the authentication that allow users to buy jasmine rice.

# Common Components
### Common request headers  
```
Authentication: bearer access token
Content-type: application/json
```

### Response status codes  
|Status code|Description| 
|:----------|-----------| 
|200 (OK) | The request succeeded.|  
|201 (Created) | The request succeeded, and a new resource was created as a result.|  
|202 (Accepted) | The request has been received but not yet acted upon.|  
|400 (Bad Request) | The server cannot or will not process the request due to something that is perceived to be a client error.| 
|401 (Unauthorized) | The client must authenticate itself to get the requested response.|
|403 (Forbidden) | The client does not have access rights to the content.|
|404 (Not Found) | The server can not find the requested resource.|
|500 (Internal Server Error) | The server has encountered a situation it does not know how to handle.|

# Jasmine rice sale API

### Get all jasmine rice sale  
- **Request:** `GET /api/all-jasmine-rice-sale/`   
- **Header:** 
```
Content-type: application/json
``` 
- **Response:** status code `200` with a list of rice sales JSON object.  
- **Response body:**  
```json
[    
    {
        "id": 1, 
        "weight_kg": 53, 
        "cost": 1643, 
        "time": "135143", 
        "customer_id": 25
    }, 
    {
        "id": 2, 
        "weight_kg": 40, 
        "cost": 1240, 
        "time": "180604", 
        "customer_id": 3
    }, 
    ...
]
```

### Get jasmine rice sale by id  
- **Request:** `GET /api/jasmine-rice-sale/{id}/`  
- **Parameter:** 
```
(int) id: identifier number of rice sale. 
``` 
- **Header:** 
```
Content-type: application/json
``` 
- **Response:** status code `200` with a rice sale JSON object of input id.  
- **Response body:**  
```json
{
    "id": 10, 
    "weight_kg": 20, 
    "cost": 620, 
    "time": "072842", 
    "customer_id": 47 
}
```

### Buy jasmine rice sale
This API required authentication.  
- **Request:** `POST /api/buy-jasmine-rice/` 
- **Parameter:** 
```
(int) weight_kg: weight of rice in kilogram. 
```
- **Header:** 
```
Authentication: Bearer 
Content-type: application/json
``` 
- **Response:** status code `200` with an empty JSON object.  
- **Response body:**  
```json
{}
```

