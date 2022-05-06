# Overview

The service provided the authentication that allow users to buy jasmine rice.

# Common Components
### Common request headers  
```
Authentication: Bearer access token
Content-type: application/json
```

### Response status codes  
|Status code|Description| 
|:----------|-----------| 
|200 (OK) | The request succeeded.|  
|400 (Bad Request) | The server cannot or will not process the request due to something that is perceived to be a client error.| 
|401 (Unauthorized) | The client must authenticate itself to get the requested response.|
|403 (Forbidden) | The client does not have access rights to the content.|
|404 (Not Found) | The server can not find the requested resource.|
|500 (Internal Server Error) | The server has encountered a situation it does not know how to handle.|

# jasmine rice sale

### Get all jasmine rice sale  
- **Request:** `GET /api/all-jasmine-rice-sale/`   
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
- **Parameter:** (int) id
- **Request:** `GET /api/jasmine-rice-sale/{id}/`  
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
- **Parameter:** (int) id  
- **Header:** 
```
Authentication: Bearer 
Content-type: application/json
```
- **Request:** `GET /api/buy-jasmine-rice/`  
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

