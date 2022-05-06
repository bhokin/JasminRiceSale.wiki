# Overview

The service provided the authentication that allow users to buy jasmine rice.

# Common Components
### Common request headers  
```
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

# Authentication

# jasmine rice sale

### Get all jasmine rice sale  
- HTTP request: `GET /all-jasmine-rice-sale/`   
- Response body:  
```json
{
        "id"=10, 
        "weight_kg"=20, 
        "cost"=620, 
        "time"=072842, 
        "customer_id"=47
}
``` 


