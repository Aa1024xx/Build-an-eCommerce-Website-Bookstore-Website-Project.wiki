## Implement Authentication for Admin ##
1. Implement checkLogin() in UserDAO + Unit Test
2. Create Login JSP
3. Create AdminLoginServlet
4. Update UserServices class
5. Update Admin Header JSP
6. Create AdminLogoutServlet
7. Create AdminLoginFilter

 + Admin Login Form Design <br/>
![Admin Login Form Design](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/Implement%20Authentication%20for%20Admin/Admin%20Login%20Form%20Design.png)<br/>
 + Activity Diagram: Admin Login <br/>
![Admin Login Activity Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/Implement%20Authentication%20for%20Admin/Admin%20Login%20Activity%20Diagram.png) <br/>
 + Activity Sequence: Admin Login <br/>
![Admin Login Activity Sequence](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/Implement%20Authentication%20for%20Admin/Admin%20Login%20Sequence%20Diagram.png) <br/>
 + Activity Diagram: Admin Logout <br/>
![Admin Logout Activity Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/Implement%20Authentication%20for%20Admin/Admin%20Logout%20Activity%20Diagram.png)<br/>

### Working with HttpSession ###
 + Get a HttpSession object:
     - HttpSession session = request.getSession();
 + Store an attribute:
     - session.setAttribute(name, value)
 + Read an attribute:
     - object value = session.getAttribute(name);
 + Remove an attribute:
     - session.removeAttribute(name);

### Implement AdminLoginFilter ###
 + Understand Filter
 + What Filters Can Do
     - Authentication and Authorization
     - Logging and Auditing
     - Data Compression 
     - Image Conversion
     - Localization
     - Transformation of Response
     - ...