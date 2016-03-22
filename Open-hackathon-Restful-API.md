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
* [Template API](#template-api)
  * [Query template by id](#query-template-by-id)
  * [Search Template](#search-template)
* [Other API](#other-api)
  * [Health Check](#health-check)
  * [Query Server Time](#query-server-time)
* [Seek for Help](#seek-for-help) 


<!-- toc stop -->

# Instructions
Open Hackathon API均为RESTFul API, 输入(post/put)和输出均为json格式。几点重要说明：

* Endpoint Base: http://hacking.kaiyuanshe.cn:15000/
* `token` header: 需要用户身份票据的接口，即要求用户已登录(比如登出或者报名),这类接口需要再Header里传入`token`,其值和有效期通过[登录接口](#/api/user/login)可以获取.如果接口(比如运行状态检查接口`/health`和活动批量查询接口`/api/hackathon/list`)不需要用户信息，那么无需传入`token`.
* `hackathon_name`: 活动名称对于开放黑客松平台来说是很重要的一个参数，所以它获得了和`token`类似的待遇。凡事涉及某个hackathon的时候，比如查询某个hackathon的详情，比如报名某次hackathon，都需要在Header里传入`hackathon_name`, 其值可通过[hackathon列表查询接口](#/api/hackathon/list)获取。同`token`类似，该字段非必需。
* 服务器只会返回HTTP code 200。即使出错，不管是服务器错误(比如500异常)或者客户端错误(404,401等)，返回的HTTP状态码依然是200，但同时会在HTTP body里面，以JSON格式返回真实状态码，比如：
```json
{
    "error": {
        "message": "hackathon name invalid",
        "code": 400,
        "friendly_message": "The browser (or proxy) sent a request that this server could not understand."
    }
}
```
* 接口持续更新中，文档可能失去同步，请以实际返回为准，有问题可以查看[源代码](https://github.com/msopentechcn/open-hackathon)或者[寻求帮助](#seek-for-help).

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

# Template API

### Query template by id

``` GET /api/template?id=<string:id>```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|ObjectId|query|Required|id of the template

##### Response
Parameter|Type|Description
---|---|---
creator|OjbectId|creator of the template
provider|int|`0` for docker, `1` for Azure VM
url|string|public url for downloading

##### Response Sample
```json
{
    "create_time": 1458634250243,
    "creator": "56d7dfdaa4a852ee819d509e",
    "description": "\u8749\u77e5\u4f01\u4e1a\u95e8\u6237\u7cfb\u7edf,\u4e13\u5411\u4f01\u4e1a\u8425\u9500\u4f7f\u7528\u7684\u4f01\u4e1a\u95e8\u6237\u7cfb\u7edf",
    "id": "56f103bcd769d51028549c76",
    "local_path": "/home/junbo/github/juniwang/open-hackathon/open-hackathon-server/src/hackathon/static/upload/template/20160322/chanzhi.js",
    "name": "chanzhi",
    "provider": 0,
    "status": 0,
    "update_time": 1458634250244,
    "url": "http://localhost:15000/static/upload/template/20160322/chanzhi.js",
    "virtual_environment_count": 1
}
```

### Search Template

```GET /api/template/list```

##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
name|string|query|optional|sub string of template name
description|string|query|optional|sub string of template description
status|int|query|optional|status of template

##### Item in Response list
Parameter|Type|Description
---|---|---
creator|OjbectId|creator of the template
provider|int|`0` for docker, `1` for Azure VM
url|string|public url for downloading

##### Response Sample
```json
[
    {
        "create_time": 1458634250243, 
        "creator": "56d7dfdaa4a852ee819d509e", 
        "description": "\u8749\u77e5\u4f01\u4e1a\u95e8\u6237\u7cfb\u7edf,\u4e13\u5411\u4f01\u4e1a\u8425\u9500\u4f7f\u7528\u7684\u4f01\u4e1a\u95e8\u6237\u7cfb\u7edf", 
        "id": "56f103bcd769d51028549c76", 
        "local_path": "/home/junbo/github/juniwang/open-hackathon/open-hackathon-server/src/hackathon/static/upload/template/20160322/chanzhi.js", 
        "name": "chanzhi", 
        "provider": 0, 
        "status": 0, 
        "update_time": 1458634250244, 
        "url": "http://localhost:15000/static/upload/template/20160322/chanzhi.js", 
        "virtual_environment_count": 1
    }, 
    {
        "create_time": 1458634250243, 
        "creator": "56d7dfdaa4a852ee819d509e", 
        "description": "All in one docker-based template for AMPCamp6", 
        "id": "56f103c2d769d51028549c77", 
        "local_path": "/home/junbo/github/juniwang/open-hackathon/open-hackathon-server/src/hackathon/static/upload/template/20160322/AMPCamp6.js", 
        "name": "AMPCamp6", 
        "provider": 0, 
        "status": 0, 
        "update_time": 1458634250244, 
        "url": "http://localhost:15000/static/upload/template/20160322/AMPCamp6.js", 
        "virtual_environment_count": 1
    }
]
```

# Other API

### Health Check

```GET /``` or ```GET /health```

##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
q|string|query|Optional|`all` or specific item such as `guacamole`.

##### Response
Parameter|Type|Description
---|---|---
status|string|`ok`,`warning`or`error`
start_time|date|time the Open hackathon server started at
report_time|date|time the report was generated
up|timespan|how long the OHP server keep running

##### Response Sample:
```json
{
    "status": "ok",
    "report_time": "2016-03-22 07:33:19.865507",
    "guacamole": {
        "status": "ok"
    },
    "start_time": "2016-03-15 07:03:20.960192",
    "storage": {
        "status": "ok",
        "description": "You can use Azure resources now."
    },
    "up": "7 days 0 hours 29 minutes",
    "mysql": {
        "status": "ok",
        "version": "1.0.8"
    }
}
```

### Query Server Time

```GET /api/currenttime``` 

##### Response Sample:
```json
{
    "currenttime": 1458634431592
}
```

# Seek for help
Any question, please log issue on [Issue Tracker](https://github.com/msopentechcn/open-hackathon/issues) or [Contact Us](mailto:msopentechdevsh@microsoft.com)
