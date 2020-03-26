## Create Database ##
 + Create MySQL schema: BookstoreDB<br/>
 + Create 7 tables: Users, Category, Book, Customer, Review, BookOrder & OrderDetail</br>
 + Use 3 different ways:<br/>
  MySQL Command Line Client<br/>
  Run Script in MySQL Workbench<br/>
  Use MySQL Workbench's Table Design feature<br/>

### Create Schema 'bookstoredb' ###
Open MySQL Command Line Client<br/>
Connect to the server<br/>
Type: create database 'bookstoredb'<br/>
Use some commands:<br/>
 + show databases<br/>
 + connect <schema><br/>
 + show tables<br/> 

### Create Table 'Category' by Running Script in MySQL Workbench ###
Open MySQL Workbench<br/>
Connect to the server<br/>
Open a new Query tab<br/>
Run the script<br/>

<pre name = "code" >
   use bookstoredb;
   CREATE TABLE `category`(
   `category_id` int(11) NOT NULL,
   `name` varchar(30) NOT NULL
   )
</pre> 

### Alter Tables in MySQL Workbench ###
To set PK, UQ and AI<br/>
> PK: Primary Key;<br/>
> UQ: Unique;<br/>
> AI: Automatic Increment<br/>