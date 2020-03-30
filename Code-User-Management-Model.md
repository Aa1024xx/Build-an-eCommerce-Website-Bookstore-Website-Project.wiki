## Code User Management Model ##
### Task List: ###
1. Code UserDAO + Unit tests<br/>
2. Implement List Users feature<br/>
3. Implement Create Users feature<br/>
4. Implement Edit Users feature<br/>
5. Implement Delete Users feature<br/>

#### List Users feature ####
> Understand requirement and design for user management module
> Update User DAO class
> Understand JPA Query and Named Query
> Implement list user feature

##### Requirement and Design for User Management Module #####
 + User Management Use Cases<br/>
![User Management Use Cases](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/User%20Management%20Use%20Cases.png)<br/>
+ Database Design - Table users<br/>
![Table users](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/database%20design-table%20users.png)<br/>
+ Class Diagram<br/>
![Class Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/class%20diagram.png)<br/>

##### Update User DAO class #####


##### JPA Query & Name Query #####
 + JPA Query
     - A query that returns a single result
     - A query that returns a collection
 + JPA Named Query
     - Users.findAll

##### implement List Users feature #####
 + Code ListUsersServlet
 + Code UserService
 + Code Users List Page(HTML + JSTL)

 + List Users Sequence Diagram
![List Users Sequence Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/List%20Users%20Sequence%20Diagram.png)<br/>

 + Users List Page
![Users List Page](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/Users%20List%20Page.png)<br/>

 + Java Class Name Convention 
     - DAO Classes: <Entity>DAO
     - Service Classes: <Entity>Services
     - Serlet Classes: <Action><Entity>Servlet

 + URL Mapping Convention
     - Homepage(frontend): http://localhost:8080/bookstore/
     - Backend: http://localhost:8080/bookstore/admin
     - Listing Page: /list_<entity>
     - New Page: /new_<entity>; /<entity>_form.jsp

 + JSP Name Convention
     - Listing Page: <Entity>_list.jsp

[JSTL core](https://docs.oracle.com/javaee/5/jstl/1.1/docs/tlddocs/c/tld-summary.html)

##### implement Create Users feature #####
 + Code User From Page (JSP)
 + Validate Input in User Form (Javascript)
 + Code Servlet Class (CreateUserServlet)
 + Update UserServices Class
 + Code Message Page (JSP)

 + User Form Page
 ![User Form Page](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/user%20form%20page.png)<br/>
 + Activity Diagram: Create User
 ![Activity Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/activity%20diagram.png)<br/>
 + Sequence Diagram: Create User
 ![Sequence Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/sequence%20diagram.png)<br/>

##### implement Edit Users feature #####
 + Create EditUserServlet Class 
 + Update User Form Page (JSP)
 + Create UpdateUserServlet
 + Update UserServices Class

 + Edit User Form Design<br/>
![Edit User Form Design](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/Edit%20User%20Form%20Design.png)<br/>
 + Activity Diagram: Update User 
![Activity Diagram: Update User](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/Update%20User%20Activity%20Diagram.png)<br/>
 + Edit User Sequence Diagram
![Edit User Sequence Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/Edit%20User%20Sequence%20Diagram.png)<br/>
 + Update User Sequence Diagram
![Update User Sequence Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/user%20management%20model/Update%20User%20Sequence%20Diagram.png)<br/>

##### implement Delete Users feature #####
 + Show Delete Confirmation Dialog
 + Create DeleteUserServlet
 + Update UserServices Class

