Welcome to the Open Hackathon Platform Restful API!


<!-- toc -->
* [Hackathon API list](#hackathon-api-list)

  * [/api/hackathon](#hackathon-operation)
  * [/api/hackathon/list](#/api/hackathon/list)
  * [/api/hackathon/stat](#/api/hackathon/stat)
  * [/api/user/hackathon](#/api/user/hackathon)
  * [/api/user/hackathon/list](#/api/user/hackathon/list)
  * [/api/admin/hackathon/list](#/api/admin/hackathon/list)
  * [/api/hackathon/checkname](#/api/hackathon/checkname)

* [User API list](#user-api-list)
  * [/api/user/_<int:id_>](#user-operation)
  * [/api/user/login](#/api/user/login)
  * [/api/admin/register](#/api/admin/register)
  * [/api/admin/register/list](#/api/admin/register/list)
  * [/api/admin/register/checkemail](#/api/admin/register/checkemail)

* [Experiment API list](#Experiment-API-list)

  * [/api/user/experiment](#/api/user/experiment)
  * [/api/user/experiment/list](#/api/user/experiment/list)
  * [/api/default/preallocate](#/api/default/preallocate)
  * [/api/default/recycle](#/api/default/recycle)
* [Template API list](#Template-API-list)

  * [/api/hackathon/template](#/api/hackathon/template)
  * [/api/template/list](#/api/template/list)

<!-- toc stop -->


# Hackathon API list
### Hackathon operation
``` api url : /api/hackathon ```

| Method        | Description          |Requirement|
|:--------:|:-------------:|:-----|
| Get     | get the hackathon info|hackathon_name in headers |
| POST | creat a new hackathon|token in headers,json data in body  |
| PUT | modify a exist hackathon|token and hackathon both in headers,json data in body |
Reponse
```json
Get method :

Put Method:

POST Method:

```


# User API list
### User Operation
``` api url : /api/user/<int:id> ```

| Method        | Description          | Required  |
| ------------- |:-------------:| -----:|
| GET     | get the detail user info | id in args |
Response
```json
{
    "avatar_url": null, 
    "create_time": "2015-05-04 06:26:31", 
    "email": [
        {
            "create_time": 1430720791000, 
            "email": "v-bih@microsoft.com", 
            "id": 1, 
            "name": "mshubian", 
            "primary_email": 1, 
            "update_time": 1430720791000, 
            "user_id": 2, 
            "verified": 1
        }
    ], 
    "id": 2, 
    "last_login_time": "2015-05-04 06:26:31", 
    "name": "mshubian", 
    "nickname": "mshubian", 
    "online": 1
}
```

`POST /api/user/login`

**Example request**

```json
POST /api/user/login HTTP/1.1
Content-Type: application/json

{
    "provider": "github",
    "access_token": ""
}
```

**Response**

```json
Content-Type: application/json

{
    "id": 4,
    "name": "",
    "nickname": "",
    "email": "",
    "avatar_url": "",
    "token": "",
    "create_time": "",
    "last_login_time": "",
    "online": 1,
}
```
Json Parameters:
* "id"(int)
* "online"(int)      : `0: offline, 1: online`

## 1.2 User logout
`DELETE /api/user/login`

* **token required**

## 1.3 User experiment

### **1.3.1 User experiment list**

`GET /api/user/experiment/list`

* **token required**

* uid(required): user id

**Response**

```json
[
    {
        "status": 2, 
        "user_id": 1, 
        "hackathon_id": 1, 
        "last_heart_beat_time": 
        "2015-01-28 07:59:04", 
        "create_time": "2015-01-28 07:55:02", 
        "id": 2
    }
]

```
### **1.3.2 Get experiment**

`GET /api/user/experiment`

* **token required**

**Query Parameters:**

* id(required): experiment id 

**Response**

```json
HTTP/1.1 200 OK
Content-Type: application/json
{
    "create_time": "2015-01-26 04:13:33", 
    "expr_id": 5, 
    "guacamole_servers": [
        {
            "name": "Deploy", 
            "url": "http://localhost:8080/client.xhtml?id=c%2FDeploy"
        }, 
        {
            "name": "Dev", 
            "url": "http://localhost:8080/client.xhtml?id=c%2FDev"
        }
    ], 
    "guacamole_status": true, 
    "hackathon": "bigdata-realtime-analytics", 
    "last_heart_beat_time": "2015-01-26 04:13:33", 
    "public_urls": [
        {
            "name": "website", 
            "url": "http://localhost:10080"
        }
    ]
}
```

### **1.3.3 Post arguments**

`POST /api/user/experiment`

* **token required**

**Example request**

```json
Content-Type: application/json
{
    "hackathon": "bigdata-realtime-analytics",
    "cid": "ubuntu"
}
```
Json Parameters:
* "hackathon": hackathon's name
* "cid": template's name

**Response**

```json
{
    "expr_id": 10,
    "guacamole_servers": [
        {
            "url": "http://localhost:8080/client.xhtml?id=c%2FDeploy",
            "name": "Deploy"
        }, 
        {
            "url": "http://localhost:8080/client.xhtml?id=c%2FDev", 
            "name": "Dev"
        }
    ],
    "guacamole_status": true,
    "hackathon": "bigdata-realtime-analytics",
    "last_heart_beat_time": "2015-01-26 08:01:56",
    "public_urls": [
        {
            "url": "http://localhost:10080", 
            "name": "website"
        }
    ]
}
```
### **1.3.4 Delete experiment**

`DELETE /api/user/experiment`

* **token required**

**Query parameters**

* 'id': experiment id

**Response**

```
"OK"
```

### **1.3.5 Update experiment**

`PUT /api/user/experiment`

* **token required**

**Request**
```
{
    "id":""
}
```
**Json parameters**
* "id": experiment id

**Response**
```
"OK"
```

## 1.4 User hackathon
### 1.4.1 Get specified user hackahton

`GET /api/user/hackathon`

* **token required**

**Query parameter**

* uid: user id

**Response**

```json


[
    {
       "status": "",
       "name": "bigdata-realtime-analytics", 
       "start_time": "", 
       "create_time": "2015-01-26 06:45:11", 
       "sponsor": 1, 
       "id": 1, 
       "end_time": ""
     }
]
```

# 2. Register
## 2.1 List registers

`GET /api/register/list`

* **token required**

**Response**

```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "jstrom_api": "",
        "description": "", 
        "enabled": 1,
        "register_name": "xxzheng", 
        "email": "zhengxx@gmail.com",
        "create_time": "2015-01-22 08:51:47",
        "jstrom_mgmt_portal": "", 
        "id": 1, 
        "hackathon_id": 1
    },
    {
        "jstrom_api": "",
        "description": "", 
        "enabled": 1,
        "register_name": "ifhuang", 
        "email": "ifhuang@gmail.com",
        "create_time": "2015-01-23 08:51:47",
        "jstrom_mgmt_portal": "", 
        "id": 3, 
        "hackathon_id": 4
    }
]
```
Json Parameters:
* "id"(int)
* "enabled"(int)     : `0: disabled, 1: enabled`
* "hackathon_id"(int): `map to the relative hackathon's id`

# 3. Bulletin
## 3.1 Get bulletin contents

`GET /api/bulletin`

**Response**

```json
HTTP/1.1 200 OK
Content-Type: application/json
{
    "id": 1,
    "content": "",
    "create_name": "2015-01-22 08:51:47",
    "enabled": 1,
}
```
Json Parameters:
* "id"(int)
* "enabled"(int): `0: disabled, 1: enabled`

## 3.2 Issue announcement

`POST /api/bulletin`

* **token required**

```
In development
```

#Hackathon
## 4.1 Get hackathon list

`GET /api/hackathon/list`

**Response**

```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "status": "", 
        "name": "bigdata-realtime-analytics", 
        "start_time": "", 
        "create_time": "2015-01-26 06:45:11", 
        "sponsor": 1, 
        "id": 1, 
        "end_time": ""
     }
]
```

## 4.2 Operation on specified hackathon

### 4.2.1 Get specified hackathon

`GET /api/hackathon`

* **token required**

**Query parameter**

* hid: hackathon id

**Response**

```json
HTTP/1.1 200 OK
Content-Type: application/json
{
    "status": "", 
    "name": "bigdata-realtime-analytics", 
    "start_time": "", 
    "create_time": "2015-01-26 06:45:11", 
    "sponsor": 1, 
    "id": 1, 
    "end_time": ""
}
```

### 4.2.2 post on specified hackathon

`POST /api/hackathon`

* **token required**

```json
In development
```

## 4.3 Hackathon statistics

### 4.3.1 Get hackathon statistics info

`GET /api/hackathon/stat`

**Query parameter**

* hid: hackathon id

**Response**

```json
HTTP/1.1 200 OK
Content-Type: application/json

{
    "offline": 0, 
    "total": 1, 
    "id": 1, 
    "online": 1
}
```

### 4.3.1 Get hackathon templates

`GET /api/hackathon/template`

**Response**

```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "url": "",
        "provider": "docker", 
        "create_time": "",
        "id": 1, "name": "ubuntu"
    }, 
    {
        "url": "", 
        "provider": "docker", 
        "create_time": "", 
        "id": 2, 
        "name": "rails"
    }, 
    {
        "url": "", 
        "provider": "docker", 
        "create_time": "", 
        "id": 3, 
        "name": "mean"
    }, 
    {
        "url": "", 
        "provider": "docker", 
        "create_time": "", 
        "id": 4,
        "name": "python"
    }
]

```
# 5.Admin-site
##5.1 Registration managente
###5.1.1 get Register List
Request:      
GET `/api/admin/register/list?hackathon_id=<value>`                     
Response:      
```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "jstrom_api": "",
        "description": "", 
        "enabled": 1,
        "register_name": "xxzheng", 
        "email": "zhengxx@gmail.com",
        "create_time": "2015-01-22 08:51:47",
        "jstrom_mgmt_portal": "", 
        "id": 1, 
        "hackathon_id": 1
    },
    {
        "jstrom_api": "",
        "description": "", 
        "enabled": 1,
        "register_name": "ifhuang", 
        "email": "ifhuang@gmail.com",
        "create_time": "2015-01-23 08:51:47",
        "jstrom_mgmt_portal": "", 
        "id": 3, 
        "hackathon_id": 4
    }
]
```
###5.1.2 Get one register info
Request:      
GET `/api/admin/register?id=<value>`                     
Response:      
```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "jstrom_api": "",
        "description": "", 
        "enabled": 1,
        "register_name": "xxzheng", 
        "email": "zhengxx@gmail.com",
        "create_time": "2015-01-22 08:51:47",
        "jstrom_mgmt_portal": "", 
        "id": 1, 
        "hackathon_id": 1
    }
]
```
###5.1.3 create or update register
Request:      
POST `/api/admin/register`
@token required in request headers        
@hackathon_id required in request headers                

params:   
```json
    {
        "jstrom_api": "",
        "description": "", 
        "enabled": 1,
        "register_name": "xxzheng", 
        "email": "zhengxx@gmail.com",
        "create_time": "2015-01-22 08:51:47",
        "jstrom_mgmt_portal": "", 
        "hackathon_id": 1
    }
```                     
Response: 
```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "jstrom_api": "",
        "description": "", 
        "enabled": 1,
        "register_name": "xxzheng", 
        "email": "zhengxx@gmail.com",
        "create_time": "2015-01-22 08:51:47",
        "jstrom_mgmt_portal": "", 
        "id": 1, 
        "hackathon_id": 1
    }
] 
```
###5.1.4 Delete one register
Request:      
DELETE `/api/admin/register?id=<value>`  
@token required in request headers        
@hackathon_id required in request headers                          
Response:      
```json
HTTP/1.1 200 OK
```