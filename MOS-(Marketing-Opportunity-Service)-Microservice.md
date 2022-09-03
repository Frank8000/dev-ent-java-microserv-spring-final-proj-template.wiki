# Welcome to the dev-ent-java-microserv-spring-final-proj-template wiki!


# Introduction





# REST API for this microservice: 

## Methods


### PrintAllHeirs

Prints a list of all heirs of all the welthy parents in the user_info database.


**URL**

PrintAllHeirs


**The request type**

GET

**URL Params**

Required:

None

Optional:

None

**Data Params**

None 

**Success Response:**

Code: 200

**Error Response:**

Typically SQL error messages.

Code: 401 UNAUTHORIZED

**Sample Call:**

curl /$(URL)8080:PrintAllHeirs


**Notes:**

None


***




### PrintWealthyHeirs

Prints a list of all wealthy heirs of parents in user_info.


**URL**

PrintWealthyHeirs


**The request type**

GET

**URL Params**

Required:

None

Optional:

None

**Data Params**

None 

**Success Response:**

Code: 200

**Error Response:**

Typically SQL error messages.

Code: 401 UNAUTHORIZED

**Sample Call:**

curl /$(URL)8080:PrintWealthyHeirs


**Notes:**

None


***




### PrintGullibleHeirs

Prints a list of all gullible heirs of parents in user_info.


**URL**

PrintGullibleHeirs


**The request type**

GET

**URL Params**

Required:

None

Optional:

None

**Data Params**

None 

**Success Response:**

Code: 200

**Error Response:**

Typically SQL error messages.

Code: 401 UNAUTHORIZED

**Sample Call:**

curl /$(URL)8080:PrintGullibleHeirs


**Notes:**

None


***

