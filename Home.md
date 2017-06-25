Welcome to the php_robo_MVC wiki!

this robot worked in create access and controller for server-side mvc programming. for example, create all table class (call it access) and access base do all mysql operation, such as select all, select by, insert, update, delete and etc...
the controller detect the action sent by user and detect REQUEST METHOD (GET, POST, PUT, DELETE, ...) and do specified something.

request method work job:
GET: select data
POST: insert data
PUT: update data
DELETE: delete data
from the database

for create access classes (mysql table class) use LOOK method request, but send user and pass for do this...

mvc layers:
control: control the sent action and method, validate sent data, and etc...
model: access base when access classes extends this class, lang class and database class.
+ index.php page

class diagram: https://app.genmymodel.com/edit/_f3-0kD07EeelTP4YnW3V3w