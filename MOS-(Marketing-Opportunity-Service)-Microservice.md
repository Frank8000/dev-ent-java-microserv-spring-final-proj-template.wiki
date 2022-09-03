Welcome to the dev-ent-java-microserv-spring-final-proj-template wiki!


# Introduction

we obtain a database of wealthy parents, and information about their children.  The Service provides insight on opportunities to pitch products to the children, using proprietary algorithms, with relaxed ethical and privacy considerations.




# REST API for this microservice: 

## Methods


### PrintAllHeirs

Prints a list of all heirs of all the wealthy parents in the user_info table.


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



### AddHeir

Add an heir and his/her personal information to the database.


**URL**

AddHeir


**The request type**

POST

**URL Params**

Required:

None

Optional:

None

**Data Params**


  firstName, lastName, parent_id, age, asset, income, hobby, gambling: each one is a key-value pair in JSON format.


**Success Response:**

Code: 200

**Error Response:**

Typically SQL error messages.

Code: 401 UNAUTHORIZED

**Sample Call:**

curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"firstName\": \"Adria\", \"lastName\": \"Frenzifuegel\", \"parent_id\": 2, \"age\": 22, \"asset\": 5000000, \"income\": 20,  \"hobby\": \"Baseball\", \"gambling\": \"Yes\"   }" "http://localhost:8080/addHeir"


**Notes:**

None

