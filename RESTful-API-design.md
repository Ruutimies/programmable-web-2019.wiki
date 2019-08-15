# RESTful API design

## Resources and relations

---


:pencil2: *This table might serve you as a guide*

|  Resource name       | Resource url | Resource description |
|:-------------------: |:------------:|:--------------------:|
|API Swagger doc       |  /api/doc    |Swagger documentation |
|API Entry point      |     /api/         | API entry point |
|Users|/api/users/|Users controls|
|Wallet|/api/user/user/money/ | Wallet resources|
|Categories| /api/categories/user/ | Users wallet categories |


![](https://github.com/Ruutimies/programmable-web-2019/blob/master/docs/diagrams/sequencer.png)

---

## Uniform interface

---

___

:pencil2: *This table might serve you as a guide*

|         | **GET**|**PUT**|**PATCH**|**POST**|**DELETE**|
|:------: |:------:|:-----:|:-------:|:------:|:--------:|
|API Entry point|x||||| 
|Users|x|||x|x|  
|Wallet|x|||x||  
|Categories|x||x|x|| 

~~:pencil2: *Do not forget to include the sequence diagram*~~

---

## API design
---

### Link to the Swagger documentation on pythonanywhere

http://alamolo.pythonanywhere.com/api/doc

---


## REST conformance

---

### Resources

The Web API has 3 main objects and every one of them has their own address, or uri.

Users are located at /api/users/

wallet items are located at /api/user/money

categories are located at /api/user/categories/

### Methods

- POST:  Create models and objects

- GET: Query wanted resources

- DELETE: Delete models

- PATCH: Partially modify object

### Mimetype

- application/json

### Statelessness

When API gets a call, it will validate the data and send it forward to the database back end.

### Connectedness

All of the resources are connected.

- Creating a user will give you uris for wallet and categories resources

- Errors have links to original resource

- API has a starting point where it provides all the resources. This is a good place to start navigating.

---




## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
