# RESTful Client

## Client application description
### Overview
---

The client is command line tool for fast implementation and moderation purposes. Same client can start the API and control it.

The client handles all the data sent from the API. It handles all the currency calculations needed to handle database control. The client also parses the data so the database and the API gets correct data. 

Correct currency calculations are provided in the application. Your applications can also use this as a calculator.


---

### Functional requirements
---

Example use case for creating an user and adding money to its wallet. First the client will get API endpoints 
from the Entry point and navigate to the right URIs. 
If the API resource uris change, the client can still navigate to correct resources.

![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/diagrams/create_user_cmd.png)

---

## Client design
### GUI layout

---

Client is a command line tool. You can use different calls to modify the database.
The client sends HTTP requests based on wanted action and returns the results. It is fully tied to
all API resources.


:pencil2: *Add your diagrams here*
---

### Screen workflow

---

Workflow diagram of command line tool to control the API.
User can send different command line arguments and they are then send to the API.
Responses and errors will be shown to the user if they are to occur.

![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/diagrams/client_diagram.png)

---

## Client implementation

---

The api can be controlled with a set of commands.

After installing the package, user can use the following commands:

- tracker --help    |    Get help for API startup

- query_users --help    |    How to query the database

- add_categories --help    |   Get help for adding categories to the user

- create_user --help    |   Create user help

- delete_user --help    |   Delete user help

### Pictures of the Client

![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/tracker_cmd.PNG)

![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/user_collection_cmd.PNG)

![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/query_users_cmd.PNG)

![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/delete_user_not_exists.PNG)

![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/user_wallet_cmd.PNG)

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 