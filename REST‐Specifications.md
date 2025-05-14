
# API Endpoints

This is the reference for the API Endpoints of MapMates Backend.
Request ▶️ and Response ◀️ Bodies are documented under each specification. <br> The \'*\' stands for optional.


## Users Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /users | POST | username\<string\>, password\<string\> | Body | 201 | User (*) | Add new user |
| /users | POST | username\<string\>, password\<string\> | Body | 409 | Error: reason\<string\> | User already exists |
| /users | POST | username\<string\>, password\<string\> | Body | 400 | Error: reason\<string\> | Username cannot be empty |
| /users/{userId} | GET | userId\<long\> | Path | 200 | User (*) | Retrieve user profile |
| /users/{userId} | GET | userId\<long\> | Path | 404 | Error: reason\<string\> | User not found |
| /users/{userId} | PUT | User | Body | 204 |  | Update user profile |
| /users/{userId} | PUT | User | Body | 404 | Error: reason\<string\> | User not found |
| /users/{userId} | PUT | User | Body | 409 | Error: reason\<string\> | Username already taken |
| /users/{userId} | PUT | User | Body | 400 | Error: reason\<string\> | Username cannot be empty |
| /users/{userId} | DELETE | userId\<long\> | Path | 204 |  | Delete user |
| /users/{userId} | DELETE | userId\<long\> | Path | 409 | Error: reason\<string\> | Foreign key violation, userId referenced on table "roadtrip" |

**▶️ Request Body User:**    
username\<string\>,  
firstName\<string\>,  
lastName\<string\>,  
password\<string\>,  
*phoneNumber\<string\>,  
*mail\<string\>,  
*receiveNotifications\<boolean\>  

**Response Body User ◀️:**   
userId\<long\>,  
username\<string\>,    
firstName\<string\>, 
lastName\<string\>,  
password\<string\>,  
phoneNumber\<string\>, 
mail\<string\>,  
receiveNotifications\<boolean\>, 
token\<string\>,  
status\<UserStatus\>,  
receiveNotifications\<boolean\>,
creationDate\<Date\>,  
userPreferences

---

## Authentication Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /auth/login | POST | username\<string\>, password\<string\> | Body | 200 | User (*) | User login |
| /auth/logout | POST | token\<string\> | Header | 204 |  | User logout |


**Response Body User ◀️:**  
userId\<long\>,  
username\<string\>,    
firstName\<string\>, 
lastName\<string\>,  
password\<string\>,  
phoneNumber\<string\>, 
mail\<string\>,  
receiveNotifications\<boolean\>, 
token\<string\>,  
status\<UserStatus\>,  
receiveNotifications\<boolean\>,
creationDate\<Date\>,  
userPreferences

---

## Roadtrips Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips | POST | Roadtrip data | Body | 201 | Roadtrip (*) | Create a new roadtrip |
| /roadtrips | GET | token\<string\> | Header | 200 | List\<Roadtrip\> | Retrieve all roadtrips a user is owner/member/invited |
| /roadtrips/{roadtripId} | GET | roadtripId\<long\> | Path | 200 | Roadtrip (*) | Retrieve a specific roadtrip a user is owner/member |
| /roadtrips/{roadtripId} | DELETE | roadtripId\<long\> | Path | 204 |  | Delete a roadtrip (user must be owner) |
| /roadtrips/{roadtripId} | PUT | Roadtrip data | Body | 204 |  | Update a roadtrip (user must be owner) |

**▶️ Request Body Roadtrip:**  
name\<string\>,  
*description\<string\>  


**Response Body Roadtrip ◀️:**  
roadtripId\<long\>,  
ownerId\<long>\,  
invitationStatus\<InvitationStatus\>  
name\<string\>,  
description\<string\>  

---

## RoadtripSettings Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtripId}/settings | GET | roadtripId\<long\> | Path | 200 | RoadtripSettings (*) | Retrieve settings for roadtrip (owner & members) |
| /roadtrips/{roadtripId}/settings | GET | roadtripId\<long\> | Path | 403 | Error: reason\<string\> | Only the roadtrip owner/member can access the settings  |
| /roadtrips/{roadtripId}/settings | GET | roadtripId\<long\> | Path | 404 | Error: reason\<string\> | Roadtrip not found  |
| /roadtrips/{roadtripId}/settings | PUT| RoadtripSettings | Path | 204 |  | Update roadtrip (only owner) |


**RequestBody RoadtripSettings ◀️:**  
basemapType\<BasemapType\>,  
decisionProcess\<DecisionProcess\>,  
boundingBox\<GeoJSON\>,  
startDate\<Date\>,  
endDate\<Date\>

**Response Body RoadtripSettings ◀️:**  
roadtripSettingsId\<long\>,  
roadtripId\<long\>,  
basemapType\<BasemapType\>,  
decisionProcess\<DecisionProcess\>,  
boundingBox\<GeoJSON\>,  
startDate\<Date\>,  
endDate\<Date\>

---

## Roadtrip Members Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtripId}/members | POST | username\<String\> | Body | 201 | RoadtripMember | Invite user to Roadtrip / create RoadtripMember |
| /roadtrips/{roadtripId}/members | GET | | | 200 | List\<User\> | List<RoadtripMember> |
| /roadtrips/{roadtripId}/members/{userId} | DELETE | userId\<long\> | Path | 204 |  | Remove user from roadtrip |
| /roadtrips/{roadtripId}/members/{userId} | PUT | userId\<long\> | Body | 200 | | Accept or decline invitation (Owner or Invited User) |

**▶️ Request Body RoadtripMember:**  
username\<String\>

**Response Body RoadtripMember ◀️:**  
userId\<long\>,  
roadtripId\<long\>,  
invitationStatus\<InvitationStatus\>  

---

## POIs Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtripId}/pois | GET | | | 200 | List\<POI\> | Retrieve all POIs for a roadtrip |
| /roadtrips/{roadtripId}/pois | POST | POI data | Body | 201 | POI (*) | Add a POI to roadtrip |
| /roadtrips/{roadtripId}/pois/{poiId} | PUT | POI data | Body | 204 |  | Update a POI |
| /roadtrips/{roadtripId}/pois/{poiId} | DELETE | poiId\<long\> | Path | 204 |  | Delete a POI |
| /roadtrips/{roadtripId}/pois/{poiId}/comments | POST | Comment data | Body | 201 | Comment (*) | Add comment to POI |
| /roadtrips/{roadtripId}/pois/{poiId}/comments/{commentId} | DELETE |  | Path | 204 |  | Delete comment to POI |
| /roadtrips/{roadtripId}/pois/{poiId}/votes | PUT | Vote data | Body | 204 |  | Vote for a POI |

**▶️ Request Body PointOfInterest:**
```json
[
    {
        "name" : "<String>",
        "coordinate" :
        { "type" : "Point",
          "coordinate": ["<float>", "<float>"]
        },
        "description" : "<String>",
        "category" : "<PoiCategory>",
        "priority" : "<PoiPriority>"
    }
]
```

**▶️ Response Body PointOfInterest:**
```json
[
    {
     "poiId": "<Long>",
     "name": "<String>",
     "coordinate": {
        "type": "Point",
        "coordinates": [
          "<Float>",
          "<Float>"
        ],
        "crs": {
                "type": "name",
                "properties": {
                        "name": "EPSG:4326"
                  }
                }
      },
      "description": "<String>",
      "category": "<PoiCategory>",
      "priority": "<Priority>",
      "creatorId": "<Long>",
      "status": "<PoiStatus>",
      "eligibleVoteCount": "<Integer>",
      "upvotes": "ArrayList<Long>",
      "downvotes": "ArrayList<Long>"
    }
]
```

**▶️ Request Body Votes:**  
```json
{
    "vote": "<String>" 
}
```
"upvote" or "downvote"  
**▶️ Request Body Comment:**
```json
{  
      "comment": "<String>"  
}
```
---

## Routes Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtripId}/routes | POST | Route data | Body | 201 | Route (*) | Add a route to roadtrip |
| /roadtrips/{roadtripId}/routes | GET | | | 200 | List\<Route\> | Retrieve all routes for a roadtrip |
| /roadtrips/{roadtripId}/routes | DELETE | | | 204 |  | Delete all routes for a roadtrip |
| /roadtrips/{roadtripId}/routes/{routeId} | PUT | | | 204 | Route | update a route identified by the id's |

  
**▶️ Post Request Body for Routes:**  
```json
{
    "startId": "<Long>",
    "endId": "<Long>",
    "travelMode": "<TravelMode>"
}
```
**▶️ Response Body Routes:**  

```json
[
    {
        "routeId": "<Long>",
        "startId": "<Long>",
        "endId": "<Long>",
        "route": "<LineString>",
        "distance": "<Float>",
        "travelTime": "<Float>",
        "travelMode": "<TravelMode>",
        "status": "<AcceptanceStatus>"
    }
]
```
---

## Checklist Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtripId}/checklist | GET | | | 200 | Checklist (*) | Retrieve checklist for roadtrip |
| /roadtrips/{roadtripId}/checklist | POST | Checklist data | Body | 201 | Checklist (*) | Add items to checklist |
| /roadtrips/{roadtripId}/checklist/{checklistItemId} | PUT | checklistItemId\<long\> | Path | 204 |  | Update checklist item |  
| /roadtrips/{roadtripId}/checklist/{checklistItemId} | DELETE | checklistItemId\<long\> | Path | 204 |  | Delete checklist item |  

**▶️ Request Body Checklist:**  
     name\<string\>,  
     *isCompleted\<bool\>,  
     *assignedUser\<string\>,  
     priority \<priority\>,  
     category\<ChecklistCategory\>  


**Response Body Checklist ◀️:**  
     checklistElementId\<long\>,  
     name\<string\>,  
     isCompleted\<bool\>,  
     assignedUser\<string\>,  
     priority\<Priority\>,  
     category\<ChecklistCategory\>  


***

## Emergency Contacts

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /users/{userId}/emergency-contacts | GET | | | 200 | List\<EmergencyContacts\> (*) | Retrieve emergency contacts of this user |
| /users/{userId}/emergency-contacts | POST | Emergency Contact data | Body | 201 | EmergencyContact| Add contacts |
| /users/{userId}/emergency-contacts{contactId} | PUT | contactId\<long\> | Path | 204 |  | Update emergency contact|  
| /users/{userId}/emergency-contacts{contactId} | DELETE | contactId\<long\> | Path | 204 |  | Delete emergency contact |  

**▶️ Request Body Emergency Contact:**  
     *firstName\<string\>,  
     *lastName\<string\>,  
     *phoneNumber\<string\>  


**Response Body Checklist ◀️:**   
  
     contactId\<Long\>,  

     firstName\<string\>,    
     lastName\<string\>,  
     phoneNumber\<string\>

***

***

***
