# Bus POS API
This contains the API Documentation for the API's that are needed for the mobile. Before you start developing, make sure to install the [server side application](https://github.com/johnenrick/pos_core/wiki/Getting-Started). In this documentation, it is assumed that the server isde application is install in htdocs of xampp. All the request uses ***POST*** method.

#### API Link Composition
http::/localhost/pos_core/api/api/**{request_link}**?token=**API_token**


## Authentication
The system uses [Token Based Authentication](https://www.google.com.ph/search?q=what+is+token+based+authentication&oq=what+is+token+based+authentication&aqs=chrome..69i57.6743j0j7&sourceid=chrome&ie=UTF-8) by [tymondesigns](https://github.com/tymondesigns/jwt-auth). Be sure to understand the concept of Token Based Authentication before proceeding.
### Log In
Request an Token from the server. It will respond a token which will be use in every request. The token has only 2hours to *live*. Which means it must be refreshed at least 5 minutes before it expires.

**Request Link**: authentication/create

**Request Parameter**
 - username
 - password

**Response**

Result|Type|Description|Remarks
---|---|---|---
Success|String|Token|
Fail| Request Error| Invalid Credentials|401

### Refreshing Token
Refresh the token to keep the user logged in

**Request Link**: authentication/refresh

**Request Parameter**
 none

**Response**

Result|Type|Description|Remarks
---|---|---|---
Success|String|Token|
Fail| Request Error| Authentication Fail|

### Log Out
Kill the token or invalidate the token

**Request Link**: authentication/destroy

**Request Parameter**
 none

**Response**

Result|Type|Description|Remarks
---|---|---|---
Success|Boolean| True or False| It doesnt matter. It will be invalidated
Fail| Request Error| Authentication Fail|

### Get User Information
Get information of users

**Request Link**: authentication/user

**Request Parameter**
 none

**Response**

Result|Type|Description|Remarks
---|---|---|---
Success|Boolean| Object| An object containing the basic information of the current user logged in
Fail| Request Error| Authentication Fail|


## Bus Trip
### Retrieving Bus Trip
Retrieve the list of bus trips

**Request Link**: bus_trip/rerieve

**Request Parameter**

 Column|Type|Remarks
 ---|---|---
ID|Number|ID of the Bus Trip

**Response**

Result|Type|Description|Remarks
---|---|---|---
Success|Boolean| True or False| It doesnt matter. It will be invalidated
Fail| Request Error| Authentication Fail|

### Starting a Bus Trip
### Ending a  Bus Trip
## Bus Trip Ticket
### Issuing a Ticket