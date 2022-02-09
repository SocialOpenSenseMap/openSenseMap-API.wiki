# 0 Preface  

This is the API documentation for ...  
The following endpoints will be covered
  
[1. Getting all notification rules of a user](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/API#11-get-notification-rules)  
[2. Getting a single notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/API#12-get-notification-rule)  
[3. Posting a new notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/API#13-post-notification-rule)  
[4. Editing a notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/API#14-put-notification-rule)  
[5. Deleting a notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/API#15-del-notification-rule)  

---

# 1 Notification Rules

## 1.1 GET notification rules

This will return all the notification rules attributed to the user making the request. The user will be identified by their accesstoken send through the header.

**Request**:
```  
GET /notification/notificationRule
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "message": "Rules successfully retrieved",
    "data": [
          <Rule>,
          ...
    ]
}
```

**Example Response**:
```  
HTTP 1.1 200 OK
{
    "message": "Rules successfully retrieved",
    "data": [
        {
            "_id": "62028b97f9002063602496c9",
            "box": "61f907f1bee3fb26e8ad4634",
            "name": "myRule",
            "activationThreshold": 2,
            "activationOperator": "over",
            "user": "61f907ddbee3fb26e8ad4633",
            "__v": 0,
            "connected": [
                "62028cd2f9002063602496d3"
            ],
            "active": true,
            "notificationChannel": [
                {
                    "channel": "email",
                    "email": "p_scha35@uni-muenster.de",
                    "_id": "62028b97f9002063602496ca"
                }
            ],
            "activationTrigger": "any",
            "sensors": [
                "61f907f1bee3fb26e8ad4637"
            ],
            "notifications": [
                {
                    "_id": "62029e1eb74a3a3c8825a3af",
                    "notificationRule": "62028cb0f9002063602496cf",
                    "notificationValue": 3,
                    "notificationTime": "2022-02-08T16:45:18.939Z"
                }
            ]
        }
    ]
}
```

## 1.2 GET notification rule

This will return a single notification rule specified in the parameters

**Request**:
```  
GET /notification/notificationRule/{boxId}/{notificationRuleId}
```  
+ Parameters
    + `boxId` (String) - id of the box of the rule
    + `notificationRuleId` (String) - id of the notitication rule

## 1.3 POST notification rule

This will create a new notification rule in the database. The notification service will listen to changes to the database and create a new channel accordingly. 

**Request**:
```  
POST /notification/notificationRule
{
    "sensors": [<ID>, ...],
    "box": <ID>,
    "name": <String>,
    "activationThreshold": <Number>,
    "activationOperator": <"equal"|"under"|"over"|"unusual">,
    "activationTrigger": <"any"|"all">,
    "active": <boolean>,
    "user": <String>,
    "notificationChannel": [<notificationChannel>, ...]
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "message": "Rule successfully created",
    "data": {
        ...
    }
}
```
**Example Request**:
```  
POST /notification/notificationRule
{
    "sensors": ["620270e37c88653830cc868d"],
    "box": "61f907f1bee3fb26e8ad4634",
    "name": "myRule",
    "activationThreshold": "2",
    "activationOperator": "over",
    "activationTrigger": "any",
    "active": true,
    "user": "Paula",
    "notificationChannel": [{
        "channel": "email", 
        "email": "fake@mail.com"
    }]
}
```

**Example Response**:
```  
HTTP 1.1 200 OK
{
    "message": "Rule successfully created",
    "data": {
        "__v": 0,
        "box": "61f907f1bee3fb26e8ad4634",
        "name": "myRule",
        "activationThreshold": 2,
        "activationOperator": "over",
        "user": {
            "name": "Max",
            "email": "fake@mail.com",
            "role": "user",
            "language": "en_US",
            "boxes": [
                "61f907f1bee3fb26e8ad4634"
            ],
            "emailIsConfirmed": false
        },
        "_id": "6203c65546594e23a4395b4b",
        "connected": [],
        "active": true,
        "notificationChannel": [
            {
                "channel": "email",
                "email": "fake@mail.com",
                "_id": "6203c65546594e23a4395b4c"
            }
        ],
        "activationTrigger": "any",
        "sensors": [
            "620270e37c88653830cc868d"
        ]
    }
}
```

## 1.4 PUT notification rule

This will update an existing notification rule in the database. The notification service will listen to changes to the database and update the corresponding channel accordingly. 

**Request**:
```  
PUT /notification/notificationRule/{notificationRuleId}
{
    "sensors": [<ID>, ...],
    "box": <ID>,
    "name": <String>,
    "activationThreshold": <Number>,
    "activationOperator": <"equal"|"under"|"over"|"unusual">,
    "activationTrigger": <"any"|"all">,
    "active": <boolean>,
    "user": <String>,
    "notificationChannel": [<notificationChannel>, ...]
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "message": "Ok",
    "data": {
        ...
    }
}
```
**Example Request**:
```  
PUT /notification/notificationRule/62028b97f9002063602496c9
{
    "sensors": ["620270e37c88653830cc868d"],
    "box": "61f907f1bee3fb26e8ad4634",
    "name": "myRule",
    "activationThreshold": "2",
    "activationOperator": "under",
    "activationTrigger": "any",
    "active": true,
    "user": "Paula",
    "notificationChannel": [{
        "channel": "email", 
        "email": "fake@mail.com"
    }]
}
```

**Example Response**:
```  
HTTP 1.1 200 OK
{
    "message": "Ok",
    "data": {
        "__v": 0,
        "box": "61f907f1bee3fb26e8ad4634",
        "name": "myRule",
        "activationThreshold": 2,
        "activationOperator": "over",
        "_id": "6203c65546594e23a4395b4b",
        "connected": [],
        "active": true,
        "notificationChannel": [
            {
                "channel": "email",
                "email": "fake@mail.com",
                "_id": "6203c65546594e23a4395b4c"
            }
        ],
        "activationTrigger": "any",
        "sensors": [
            "620270e37c88653830cc868d"
        ]
    }
}
```

## 1.5 DEL notification rule

This will create a new notification rule in the database. The notification service will listen to changes to the database and delete the corresponding channel accordingly. 

**Request**:
```  
DEL /notification/notificationRule/{notificationRuleId}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "message": "Ok",
    "msg": "Rule deleted with <Number> notifications and <Number> notification rule connectors"
}
```
**Example Request**:
```  
DEL /notification/notificationRule/62028b97f9002063602496c9
```

**Example Response**:
```  
HTTP 1.1 200 OK
{
    "message": "Ok",
    "msg": "Rule deleted with 3 notifications and 2 notification rule connectors"
}
```

---

# 1 Notification Connectors

## 1.1 GET notification connectors

This will return all the rule connectors attributed to the user making the request. The user will be identified by their accesstoken send through the header.

**Request**:
```  
GET /notification/notificationRule/connects
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "message": "Connectors successfully retrieved",
    "data": [
          <Connector>,
          ...
    ]
}
```

**Example Response**:
```  
HTTP 1.1 200 OK
{
    "message": "Connectors successfully retrieved",
    "data": [
        {
            "_id": "6203dbf951fad078c0754e60",
            "name": "connectorAB",
            "ruleA": "62028b97f9002063602496c9",
            "ruleB": "6203d74c51fad078c0754e5e",
            "connectionOperator": "or",
            "user": "61f907ddbee3fb26e8ad4633",
            "__v": 0,
            "active": true,
            "notifications": []
        }
    ]
}
```

## 1.2 POST notification connector

This will create a new connector for two notification rules in the database. The notification service will listen to changes to the database and create a new channel accordingly. 

**Request**:
```  
POST /notification/notificationRule/connect
{
    "name": <String>,
    "ruleA": <ID>,
    "ruleB": <ID>,
    "connectionOperator": <"and" | "or" | "xor">,
    "active": <Boolean>
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "message": "Connector successfully created",
    "data": {
        ...
    }
}
```
**Example Request**:
```  
POST /notification/notificationRule/connect
{
    "name": "connectorAB",
    "ruleA": "62028b97f9002063602496c9",
    "ruleB": "62028cb0f9002063602496cf",
    "connectionOperator": "or",
    "active": true
}
```

**Example Response**:
```  
HTTP 1.1 200 OK
{
    "message": "Connector successfully connected",
    "data": {
        "__v": 0,
        "name": "connectorAB",
        "ruleA": "62028b97f9002063602496c9",
        "ruleB": "62028cb0f9002063602496cf",
        "connectionOperator": "or",
        "user": {
            "name": "Max",
            "email": "fake@mail.com",
            "role": "user",
            "language": "en_US",
            "boxes": [
                "61f907f1bee3fb26e8ad4634"
            ],
            "emailIsConfirmed": false
        },
        "_id": "6203d7c551fad078c0754e5f",
        "active": true
    }
}
```

## 1.3 PUT notification connector

This will update an existing rule connector in the database. The notification service will listen to changes to the database and update the corresponding channel accordingly. 

**Request**:
```  
PUT /notification/notificationRule/connect/{connectorId}
{
    "name": <String>,
    "ruleA": <ID>,
    "ruleB": <ID>,
    "connectionOperator": <"and" | "or" | "xor">,
    "active": <Boolean>
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "message": "Ok",
    "data": {
        ...
    }
}
```
**Example Request**:
```  
PUT /notification/notificationRule/connect/62028cd2f9002063602496d3
{
    "name": "connectorAB",
    "ruleA": "62028b97f9002063602496c9",
    "ruleB": "62028cb0f9002063602496cf",
    "connectionOperator": "and",
    "active": true
}
```

**Example Response**:
```  
HTTP 1.1 200 OK
{
    "code": "Ok",
    "data": {
        "_id": "62028cd2f9002063602496d3",
        "name": "connectorAB",
        "ruleA": "62028b97f9002063602496c9",
        "ruleB": "62028cb0f9002063602496cf",
        "connectionOperator": "and",
        "user": "61f907ddbee3fb26e8ad4633",
        "__v": 0,
        "active": true
    }
}
```

## 1.4 DEL notification connector

This will delete an exxisting connector in the database. The notification service will listen to changes to the database and delete the corresponding channel accordingly. 

**Request**:
```  
DEL /notification/notificationRule/connect/{connectorId}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "code": "Ok",
    "msg": "Connector deleted"
}
```
**Example Request**:
```  
DEL /notification/notificationRule/connect/62028b97f9002063602496c9
```