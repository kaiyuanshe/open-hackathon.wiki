Welcome to the Open Hackathon Platform Restful API!


<!-- toc -->
* [调用说明](#instructions)
* [Hackathon API list](#hackathon-api-list)

  * [/api/hackathon](#hackathon-operation)
  * [/api/hackathon/list](#get-hackathon-list)
  * [/api/hackathon/stat](#get-hackathon-statics-user-info)
  * [/api/user/hackathon](#User-Operation-on-Hackathon)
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

# 调用说明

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
### get hackathon list
``` api url :/api/hackathon/list ```

| Method        | Description          | Required  |
| ------------- |:-------------:| -----:|
| GET     | get hackathon list | user_id and status are optional in args |
function:       
     if user_id in args ： return all hactahons      
     if user_id not in args : to get all hackathons and  registration info           
     status is a filter to get hackathos
Reponse
```json 
[{
    "archive_time": null,
    "basic_info": {
        "auto_approve": false,
        "banners": "https://hackathon.blob.core.chinacloudapi.cn/images/ASADA/52f832fe-20150519153320.jpg",
        "location": "asasdsad",
        "max_enrollment": "1",
        "organizer_description": "",
        "organizer_image": "",
        "organizer_name": "",
        "organizer_url": "",
        "organizers": [{
            "organizer_description": "asasdsadad",
            "organizer_image": "https://www.google.com/images/srpr/logo11w.png",
            "organizer_name": "ASDSAD",
            "organizer_url": "http://google.com"
        }],
        "pre_allocate_enabled": false,
        "pre_allocate_number": 1,
        "recycle_enabled": false,
        "wall_time": ""
    },
    "create_time": 1430789602000,
    "creator_id": null,
    "description": "test2-description",
    "display_name": "test2-display_name",
    "event_end_time": null,
    "event_start_time": null,
    "extra_info": {},
    "id": 9,
    "judge_end_time": null,
    "judge_start_time": null,
    "name": "test2-hackathon",
    "registration": {
        "address": null,
        "age": null,
        "career": null,
        "career_type": null,
        "create_time": 1432253040000,
        "deleted": 0,
        "description": null,
        "email": null,
        "gender": null,
        "hackathon_id": 9,
        "id": 4,
        "phone": null,
        "qq": null,
        "real_name": "test_4",
        "skype": null,
        "status": null,
        "team_name": "test_team_4",
        "update_time": null,
        "user_id": 8,
        "wechat": null,
        "weibo": null
    },
    "registration_end_time": null,
    "registration_start_time": null,
    "status": 2,
    "update_time": 1430789632000
},{
    "archive_time": null,
    "basic_info": {},
    "create_time": 1432028935000,
    "creator_id": 3,
    "description": null,
    "display_name": "dsadsfsfasda",
    "event_end_time": null,
    "event_start_time": null,
    "extra_info": {},
    "id": 43,
    "judge_end_time": null,
    "judge_start_time": null,
    "name": "adsasdasdasd",
    "registration": {
        "address": null,
        "age": null,
        "career": null,
        "career_type": null,
        "create_time": 1432253040000,
        "deleted": 0,
        "description": null,
        "email": null,
        "gender": null,
        "hackathon_id": 9,
        "id": 4,
        "phone": null,
        "qq": null,
        "real_name": "test_4",
        "skype": null,
        "status": null,
        "team_name": "test_team_4",
        "update_time": null,
        "user_id": 8,
        "wechat": null,
        "weibo": null
    },
    "registration_end_time": null,
    "registration_start_time": null,
    "status": 0,
    "update_time": 1432028935000
}]
```

### get hackathon statics user info
``` api url : /api/hackathon/stat ```

| Method        | Description          | Required  |
| ------------- |:-------------:| -----:|
| GET     | get the real-time hackathon user info | hackathon_name in headers |
Reponse:
```json
{
    "hid": 9, 
    "offline": 0, 
    "online": 0, 
    "total": 0
}
```

### User Operation on Hackathon
``` api url : /api/user/hackathon ```  
             
| Method        | Description          | Required  |
| ------------- |:-------------:| -----:|
| GET     | get details after user login, contains registration experiment and hackathon info  | token and hackathon_name are both in headers |
| POST    | user registe to a hackathon  | token and hackathon_name are both in headers|
| GET     | user update himself registration info | token and hackathon_name are both in headers|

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

