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
 + connect <schema> <br/>
 + show tables<br/> 
Here is an example.<br/>

<pre name = "code">
    
mysql> CREATE DATABASE bookstoredb;
Query OK, 1 row affected (0.02 sec)

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| bookstoredb        |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)

mysql> CONNECT bookstoredb;
Connection id:    15
Current database: bookstoredb

mysql> show tables;
Empty set (0.00 sec)

mysql> CREATE TABLE users (
    -> user_id int(11) not null,
    -> email varchar(30) not null,
    -> password varchar(16) not null,
    -> full_name varchar(30) not null);
Query OK, 0 rows affected, 1 warning (0.05 sec)

mysql> show tables;
+-----------------------+
| Tables_in_bookstoredb |
+-----------------------+
| users                 |
+-----------------------+
1 row in set (0.00 sec)

mysql> desc users;
+-----------+-------------+------+-----+---------+-------+
| Field     | Type        | Null | Key | Default | Extra |
+-----------+-------------+------+-----+---------+-------+
| user_id   | int         | NO   |     | NULL    |       |
| email     | varchar(30) | NO   |     | NULL    |       |
| password  | varchar(16) | NO   |     | NULL    |       |
| full_name | varchar(30) | NO   |     | NULL    |       |
+-----------+-------------+------+-----+---------+-------+
4 rows in set (0.01 sec)

mysql> show tables;
+-----------------------+
| Tables_in_bookstoredb |
+-----------------------+
| category              |
| users                 |
+-----------------------+
2 rows in set (0.00 sec)

mysql> desc category;
+-------------+-------------+------+-----+---------+-------+
| Field       | Type        | Null | Key | Default | Extra |
+-------------+-------------+------+-----+---------+-------+
| category_id | int         | NO   |     | NULL    |       |
| name        | varchar(30) | NO   |     | NULL    |       |
+-------------+-------------+------+-----+---------+-------+
2 rows in set (0.00 sec)

</pre>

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
> PK: Primary Key <br/>
> UQ: Unique <br/>
> AI: Automatic Increment<br/>

### Create the rest tables using MySQL Workbench ###
> Alter table <br/>
> Foreign Key <br/>