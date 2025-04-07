
# API Endpoints

## Users Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /users | POST | username\<string\>, password\<string\> | Body | 201 | User (*) | Add new user |
| /users | POST | username\<string\>, password\<string\> | Body | 409 | Error: reason\<string\> | User already exists |
| /users/{id} | GET | id\<long\> | Path | 200 | User (*) | Retrieve user profile |
| /users/{id} | GET | id\<long\> | Path | 404 | Error: reason\<string\> | User not found |
| /users/{id} | PUT | User | Body | 204 |  | Update user profile |
| /users/{id} | PUT | User | Body | 404 | Error: reason\<string\> | User not found |
| /users/{id} | DELETE | id\<long\> | Path | 204 |  | Delete user |

---

## Authentication Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /auth/login | POST | username\<string\>, password\<string\> | Body | 200 | User (*) | User login |
| /auth/logout | POST | token\<string\> | Header | 204 |  | User logout |

---

## Roadtrips Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips | POST | Roadtrip data | Body | 201 | Roadtrip (*) | Create a new roadtrip |
| /roadtrips | GET | token\<string\> | Header | 200 | List\<Roadtrip\> | Retrieve all roadtrips of user |
| /roadtrips/{roadtrip_id} | GET | roadtrip_id\<long\> | Path | 200 | Roadtrip (*) | Retrieve a specific roadtrip |
| /roadtrips/{roadtrip_id} | DELETE | roadtrip_id\<long\> | Path | 204 |  | Delete a roadtrip |
| /roadtrips/{roadtrip_id} | PUT | Roadtrip data | Body | 204 |  | Update a roadtrip |
| /roadtrips/last_change | GET | roadtrip_id\<long\> | Path | 200 | dict{checklist:,map:} | Retrieve last modification times |

---

## Roadtrip Members Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtrip_id}/members | POST | user_id\<long\> | Body | 201 | Member added | Invite user to Roadtrip / create RoadtripMember |
| /roadtrips/{roadtrip_id}/members | GET | | | 200 | List\<User\> | Retrieve all members of a roadtrip |
| /roadtrips/{roadtrip_id}/members/{user_id} | DELETE | user_id\<long\> | Path | 204 |  | Remove user from roadtrip |
| /roadtrips/{roadtrip_id}/members/{user_id} | PUT | user_id\<long\> | Body | 200 |  | Accept or decline invitation |

---

## POIs Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtrip_id}/pois | GET | | | 200 | List\<POI\> | Retrieve all POIs for a roadtrip |
| /roadtrips/{roadtrip_id}/pois | POST | POI data | Body | 201 | POI (*) | Add a POI to roadtrip |
| /roadtrips/{roadtrip_id}/pois/{poi_id} | PUT | POI data | Body | 204 |  | Update a POI |
| /roadtrips/{roadtrip_id}/pois/{poi_id} | DELETE | poi_id\<long\> | Path | 204 |  | Delete a POI |
| /roadtrips/{roadtrip_id}/pois/{poi_id}/comments | POST | Comment data | Body | 201 | Comment (*) | Add comment to POI |
| /roadtrips/{roadtrip_id}/pois/{poi_id}/comments/{comment_id} | DELETE | comment_id\<long\> | Path | 204 |  | Delete comment to POI |
| /roadtrips/{roadtrip_id}/pois/{poi_id}/votes | PUT | Vote data | Body | 204 |  | Vote for a POI |

---
Ein Standart Body für POIs sollte etwa so aussehen (OGC GeoJson konformer Standart:)
[
    {
      "poiId": 1,
      "name": "Grossmünster",
      "coordinate": {
        "type": "Point",
        "coordinates": [
          8.5434,
          47.3700
        ]
      },
      "description": "Berühmte Kirche und Wahrzeichen von Zürich.",
      "category": "SIGHTSEEING",
      "priority": "HIGH",
      "creatorId": 101,
      "status": "APPROVED",
      "upvotes": 85,
      "downvotes": 2,
      "eligibleVoteCount": 90,
      "id": "a1"
    }
  ]

## Routes Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtrip_id}/routes | POST | Route data | Body | 201 | Route (*) | Add a route to roadtrip |
| /roadtrips/{roadtrip_id}/routes | GET | | | 200 | List\<Route\> | Retrieve all routes for a roadtrip |
| /roadtrips/{roadtrip_id}/routes | DELETE | | | 204 |  | Delete all routes for a roadtrip |

---

## Checklist Table

| Mapping | Method | Parameter | Type | Code | Response | Description |
|---------|--------|-----------|------|------|----------|-------------|
| /roadtrips/{roadtrip_id}/checklist | GET | | | 200 | Checklist (*) | Retrieve checklist for roadtrip |
| /roadtrips/{roadtrip_id}/checklist | POST | Checklist data | Body | 201 | Checklist (*) | Add items to checklist |
| /roadtrips/{roadtrip_id}/checklist/{checklistitem_id} | PUT | checklistitem_id\<long\> | Path | 204 |  | Update checklist item |