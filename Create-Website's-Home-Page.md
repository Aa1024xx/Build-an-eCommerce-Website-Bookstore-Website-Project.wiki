## Create Website's Home Page ##
### Task List ###
1. Create home page(index.jsp)
2. Create home page servlet(HomeServlet.java)
3. Create header(header.jsp)
4. Create footer(footer.jsp)

This is a draft of the website homepage.<br/>
![website home page](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/tree/master/images/create%20website%20home%20page)<br/>
Its header:<br/>
![header](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/create%20website%20home%20page/header.png)<br/>
Its footer:<br/>
![footer](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/create%20website%20home%20page/footer.png)<br/>

Code of index.jsp <br/>
<pre name = "code">
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>SUAH BOOKS - ONLINE BOOKSTORE</title>
</head>
<body>
	<jsp:directive.include file="header.jsp"/>
    <div align='center'>
        <h3>This is main content:</h3>
        <h2>New Books:</h2>
        <h2>Best-Selling Books:</h2>
        <h2>Most-favored Books:</h2>
    </div>
    <jsp:directive.include file="footer.jsp"/>
</body>
</html>
</pre> 

Code of login.jsp <br/>
<pre name = "code">
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Login</title>
</head>
<body>
	<jsp:directive.include file="header.jsp"/>
    <div align='center'>
        <h2>Please login:</h2>
        <form >
        Email:<input type="text" size="10"><br/>
        Password: <input type="password" size="10"/>
        <input type="submit" value="Login"/>
        </form>
    </div>
    <jsp:directive.include file="footer.jsp"/>
</body>
</html>
</pre> 

Code of header.jsp <br/>
<pre name = "code">
<div align='center'>
		<div>
		    <img src="images/grids.png"/>
		</div>
		
		<div>
		<input type="text" name="keyword" size="50" />
		<input type="button" value="Search"/>
		
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
		<a href="Login">Sign In</a>
		<a href="register">Register</a>
		<a href="view_cart">Cart</a>
		</div>
</div>
</pre> 

Code of footer.jsp <br/>
<pre name = "code">
 <div align='center'>
        <h4>Copyright(C) 2020 by SUAH Co.,Ltd</h4>
        <a href="about">About Us</a>
        <a href="contact">Contact Us</a>
        <a href="policy">Privacy Policy</a>
        <a href="shipping">Shipping & Delivery</a>
</div>
</pre> 

The output:<br/>
The website homepage<br/>
![homepage](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/create%20website%20home%20page/home%20page.png)
The login page<br/>
![login](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/create%20website%20home%20page/login%20page.png)