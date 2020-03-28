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