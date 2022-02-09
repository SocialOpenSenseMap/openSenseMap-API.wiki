# 0 Preface  

This is the API documentation for ...  
The following endpoints will be covered
  
[1. Getting all notification rules of a user](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/Notifcation-Rules#11-get-notification-rules)  
[2. Getting a single notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/Notifcation-Rules#12-get-notification-rule)  
[3. Posting a new notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/Notifcation-Rules#13-post-notification-rule)  
[4. Editing a notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/Notifcation-Rules#14-put-notification-rule)  
[5. Deleting a notification rule](https://github.com/SocialOpenSenseMap/openSenseMap-API/wiki/Notifcation-Rules#15-del-notification-rule)  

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
          <rules>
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

## 1.4 PUT notification rule

## 1.5 DEL notification rule

---

# 1 Notification Connectors

## 1.1 GET notification connectors

## 1.2 POST notification connector

## 1.3 PUT notification connector

## 1.4 DEL notification connector