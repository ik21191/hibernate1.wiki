_**Cascading**_ : Cascading is about deletion of one object from the database causing deletion of other (dependent) objects.

If we write cascade = “all” then changes at parent class object will be effected to child class object too, if we write cascade = “all” then all operations like insert, delete, update at parent object will be effected to child object also.

default value of cascade =”none” means no operations will be transfers to the child class

_**Lazy Loading**_ : Say you have a parent and that parent has a collection of children. Hibernate now can "lazy-load" the children, which means that it does not actually load all the children when loading the parent. Instead, it loads them when requested to do so. You can either request this explicitly or, and this is far more common, hibernate will load them automatically when you try to access a child.

Lazy-loading can help improve the performance significantly since often you won't need the children and so they will not be loaded.

Any dereference of parent.getChildren() will cause Hibernate to load all the children in the collection in one db query. Unless you used the very special "extra lazy" lazy loading hint. Or unless you cache the collection in second level cache and the associated children are not also cached.

Lazy fetching decides whether to load child objects while loading the Parent Object. You need to do this setting respective hibernate mapping file of the parent class.  Lazy = true (means not to load child) By default the lazy loading of the child objects is true.

This make sure that the child objects are not loaded unless they are explicitly invoked in the application by calling getChild() method on parent.In this case hibernate issues a fresh database call to load the child when getChild() is actully called on the Parent object.

But in some cases you do need to load the child objects when parent is loaded. Just make the lazy=false and hibernate will load the child when parent is loaded from the database.

Example : If you have a TABLE ? EMPLOYEE mapped to Employee object and contains set of Address objects. Parent Class : Employee class, Child class : Address Class

```java
public class Employee { 
private Set address = new HashSet(); // contains set of child Address objects 
public Set getAddress () { 
return address; 
} 
public void setAddresss(Set address) { 
this. address = address; 
} 
} 
```

In the Employee.hbm.xml file

```xml
<set name="address" inverse="true" cascade="delete" lazy="false"> 
<key column="a_id" /> 
<one-to-many class="beans Address"/> 
</set> 
```

In the above configuration. If lazy="false" : - when you load the Employee object that time child object Address is also loaded and set to setAddresss() method. If you call employee.getAdress() then loaded data returns.No fresh database call.

## **Hibernate Table Per Hierarchy using xml file**

By this inheritance strategy, we can map the whole hierarchy by single table only. Here, an extra column (also known as </strong>discriminator</strong>column) is created in the table to identify the class.

Payment<br/>
CreditCard extends Payment<br/>
Cheque extends Payment<br/>

Number of tables for **_Many-To-One_** and **_One-To-Many_** relation<br/>

**_Many-To-One_** : In this type of mapping two tables will be created One for Owner and another one for Owned object. The Owner table contains one extra column to store primary key of the Owned table, We can set this column as not-null=true in case Owned object is null. 

When we insert value in Owner table first the Owned object will be saved and the primary key of the Owned object is used by the Owner table to reference Owned object in the extra column provided for the Owned object in Owner table.

**_One-To-Many_** : Two tables are create in this type mapping too, but the extra column is created in the child table to store the primary key(parent reference) for Owner. First the the values will be inserted in the Owner table and the primary key of the Owner table is used in the Owned table.

_**First Level Caching**_ : Using get() or load() method the object is stored in the First Level Cache so calling second time get() or load() method for the key(identifier) the database is not hit and the object obtained from session cache. But using Query interface the the database is hit for the same key.

_**Reference**_ : https://www.dynatrace.com/news/blog/understanding-caching-in-hibernate-part-one-the-session-cache/

When to use HQL or Criteria Queries
There are lots of different reasons and a ton of opinions on which is better HQL or Criteria Queries. Assuming that you are using Named Queries for your HQL performance is similar in both. Here is a list of why you may prefer one over the other.

* Criteria queries are ideal for dynamic queries. It is very simple to add restrictions and ordering as well as pagination.

* HQL is ideal for static queries especially if you are using named queries as they underlying SQL is generated when your session factory starts.

* JPA does not support Criteria queries, so if you need portability use HQL queries.

* There is a difference in terms of performance between HQL and criteriaQuery, every time you fire a query using a criteria query, it creates a new alias for the table name which does not reflect in the last queried cache for any DB. This leads to an overhead of compiling the generated SQL, taking more time to execute, but not as much as you may think.

* HQL can perform both select and non-select operations. Criteria can only select data, you can not perform non-select operations using criteria queries.

* HQL does not support pagination, but pagination can be achieved with Criteria.
* Criteria is safe from SQL injection. HQL is vulnerable to SQL injection as your queries are either fixed or parametrized. 

## Optimistic Lock:
https://allaroundjava.com/hibernate-optimistic-locking/<br/>
https://www.baeldung.com/jpa-optimistic-locking