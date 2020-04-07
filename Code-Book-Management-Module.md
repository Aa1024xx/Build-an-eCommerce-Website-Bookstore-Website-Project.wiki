## Code Book Management Module ##
Task List:
1. Code BookDAO + Unit tests
2. Implement Create Book feature
3. Implement List Books feature 
4. Implement Edit Book feature
5. Implement Delete Book feature

 + Book Management Use Case Diagram
 ![Book Management Use Case Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Book%20management%20use%20case%20diagram.png)<br/>
 + Table Book in Database
 ![Table Book in Database](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Table%20book%20in%20database.png)<br/>
 + BookDAO Class Diagram
 ![BookDAO Class Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/BookDAO%20class%20diagram.png)<br/>
 + Book Management Class Diagram
 ![Book Management Class Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Book%20management%20class%20diagram.png)<br/>

### Code BookDAO + Unit tests ###
 + Implement methods in BookDAO:
      - create()
      - update()
      - delete()
      - get()
      - listAll()
      - findByTitle(String)
      - count()
 + Use MySQL Workbench to check book's images
 + Database Design - Table book
 + Class Diagram

### Implement List Books feature ###
 + Update Admin's Header
 + Code ListBookServlet
 + Code BookServices
 + Code Book List Page (HTML + JSTL)

 + Book List Page Design 
 ![Book List Page Design](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Book%20List%20Page%20Design.png)<br/>
 + Sequence Diagram: List Book<br/>
 ![Sequence Diagram: List Book](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/List%20Book%20Sequence%20Diagram.png)<br/>

### Implement Create Book feature ###
 + Code NewBookServlet
 + Code Book Form Page (JSP)
 + Validate Input in Book Form (Javascript)
 + Code CreateBookServlet
 + Update BookServices Class

 + Book Form Page<br/>
 ![Book Form Page](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/New%20Book%20Form%20Design.png)<br/>
 + Activity Diagram : New Book<br/>
 ![Activity Diagram : New Book](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Display%20New%20Book%20Form%20Activity%20Diagram.png)<br/>
 + Sequence Diagram : New Book<br/>
 ![Sequence Diagram : New Book](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Display%20New%20Book%20Form%20Sequence%20Diagram.png)<br/>
 + Activity Diagram: Create Book <br/>
 ![Activity Diagram: Create Book](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Create%20Book%20Activity%20Diagram.png)<br/>
 + Sequence Diagram: Create Book <br/>
 ![Sequence Diagram: Create Book](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Create%20Book%20Sequence%20Diagram.png)<br/>

 + [How to use date picker](https://jqueryui.com/datepicker/)

 + Implement book thumbnail image
 + Code form validation
 + Code on the server side to save a book

### Implement Edit Book feature ###
 + Create EditBookServlet Class
 + Update Book Form Page (JSP)
 + Create UpdateBookServlet
 + Update BookServices Class

 + Edit Book Form Design<br/>
 ![Edit Book Form Design](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Edit%20%26%20Update%20Book/Edit%20Book%20Form%20Design.png)<br/>
 + Update Book Activity Diagram<br/>
 ![Update Book Activity Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Edit%20%26%20Update%20Book/Update%20Book%20Activity%20Diagram.png)<br/>
 + Edit Book Sequence Diagram<br/>
 ![Edit Book Sequence Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Edit%20%26%20Update%20Book/Edit%20Book%20Sequence%20Diagram.png)<br/>
 + Update Book Sequence Diagram<br/>
 ![Update Book Sequence Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Edit%20%26%20Update%20Book/Update%20Book%20Sequence%20Diagram.png)<br/>

<pre name="code">
  @MultipartConfig(
		fileSizeThreshold = 1024 * 10, // 10 kB
		maxFileSize = 1024 * 300, // 300 kB
		maxRequestSize = 1024 * 1024 // 1 MB
  )
   
  book_form.jsp
  enctype="multipart/form-data"
</pre>

### Implement Delete Book feature ###
 + Show Delete Confirmation Dialog
 + Create DeleteBookServlet 
 + Update BookServices Class
 + *Code OrderDAO Class*
 + *Code ReviewDAO Class*

 + Delete Book Confirmation Dialog
 ![Delete Book Confirmation Dialog](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Edit%20%26%20Update%20Book/Delete%20Book%20Confirmation%20Dialog.png)<br/>
 + Activity Diagram: Delete Book
 ![Activity Diagram: Delete Book](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Edit%20%26%20Update%20Book/Delete%20Book%20Activity%20Diagram.png)<br/>
 + Sequence Diagram: Delete Book
 ![Sequence Diagram: Delete Book](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/Edit%20%26%20Update%20Book/Delete%20Book%20Sequence%20Diagram.png)<br/>

### Understand List Books Feature in Front-End ###
 + List Books by Category
 + List Books in Home Page:
        - New Books - Most recently published books
        - Best-selling Books
        - Most-favored Books
 + Use Case Diagram
 ![Use Case Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/List%20Books%20in%20Category%20Feature/List%20Books%20Use%20Case%20Diagram.png)<br/>
 + List Books in Home Page Design
 ![List Books in Home Page Design](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/List%20Books%20in%20Category%20Feature/List%20Books%20in%20Home%20Page%20Design.png)<br/>
 + List Books in Category Design
 ![List Books in Category Design](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/List%20Books%20in%20Category%20Feature/List%20Books%20in%20Category%20Design.png)<br/>
 + Book in a Listing Page
 ![Book in a Listing Page](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/book%20management/List%20Books%20in%20Category%20Feature/Book%20in%20Listing%20Page%20Design.png)<br/>

### Implement List Books in Category Feature ###
 + Code listByCategory() method in BookDAO Class
 + Create ViewBooksByCategoryServlet Class
 + Update BookServices Class
 + Code List Books by Category Page (JSP)

### Implement List Books in Home Page ###
 + Implement listNewBooks() method in BookDAO + Write Unit test
 + Update HomeServlet
 + Update Home Page (index.jsp)
