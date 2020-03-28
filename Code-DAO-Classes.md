## Code DAO Classes ##
### Class Design for DAO ###
![Coding DAO Classes](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/DAO%20picture1.png)
> Code GenericDAO interface<br/>
> Code JpaDAO class<br/>
> Code UserDAO class<br/>
> Code UserDAOTest with Unit<br/>

#### Code GenericDAO Interface ####
<pre name = "code" class="java">
package com.bookstore.dao;

import java.util.List;

public interface GenericDAO<T> {
	
	public T create(T t);
	
	public T update(T t);
	
	public T get(Object id);
	
	public void delete(Object id);
	
	public List<T> listAll();
	
	public long count();
	
}
</pre> 

#### Code JpaDAO class ####
<pre name = "code" class="java">
package com.bookstore.dao;

import javax.persistence.EntityManager;

public class JpaDAO <T> {
	protected EntityManager entityManager;

	public JpaDAO(EntityManager entityManager) {
		super();
		this.entityManager = entityManager;
	}
	
	public T create(T t) {
		entityManager.getTransaction().begin();
		
		entityManager.persist(t);
		entityManager.flush();
		entityManager.refresh(t);
		
		entityManager.getTransaction().commit();
		
		return t;
	}
	
}  
	
}
</pre> 

#### Code UserDAO Class ####
<pre name = "code" class="java">
package com.bookstore.dao;

import java.util.List;

import javax.persistence.EntityManager;

import com.bookstore.entity.Users;

public class UserDAO extends JpaDAO<Users> implements GenericDAO<Users> {

	public UserDAO(EntityManager entityManager) {
		super(entityManager);
		// TODO Auto-generated constructor stub
	}

	public Users create(Users user) {
		return super.create(user);
	}
	@Override
	public Users update(Users t) {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public Users get(Object id) {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public void delete(Object id) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public List<Users> listAll() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public long count() {
		// TODO Auto-generated method stub
		return 0;
	}
	
}
</pre> 

#### Introduction to JUnit ####
[JUnit HomePage](https://junit.org/junit5/)<br/>
[JUnit Tutorial for beginner with Eclipse](https://www.codejava.net/testing/junit-tutorial-for-beginner-with-eclipse)<br/>
 + JUnit is one of the most popular unit testing framework for Java development
 + Unit testing is important in Test Driven Development
 + All IDEs and build tools include support for JUnit
 + JUnit is the default testing library in Eclipse
 + Assertion methods in JUnit
     - assertEquals(expectedValue, actualValue)
     - assertNotEquals(unexpectedValue, actualValue)
     - assertFalse(condition)
     - assertTrue(condition) 
     - assertNull(object)
     - assertNotNull(object)