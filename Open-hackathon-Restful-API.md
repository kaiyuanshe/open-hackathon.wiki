Welcome to the Open Hackathon Platform Restful API!


<!-- toc -->
* [Hackathon API list](#hackathon-api-list)

  * [/api/hackathon](#hackathon-operation)
  * [/api/hackathon/list](#get-hackathon-list)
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
### get hackathon list
``` api url :/api/hackathon/list ```

| Method        | Description          | Required  |
| ------------- |:-------------:| -----:|
| GET     | get hackathon list | user_id and status are optional in args |

Reponse
```json 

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

