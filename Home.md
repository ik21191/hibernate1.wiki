_**Cascading**_ : Cascading is about deletion of one object from the database causing deletion of other (dependent) objects.

If we write cascade = “all” then changes at parent class object will be effected to child class object too, if we write cascade = “all” then all operations like insert, delete, update at parent object will be effected to child object also.

default value of cascade =”none” means no operations will be transfers to the child class

_**Lazy Loading**_ : Say you have a parent and that parent has a collection of children. Hibernate now can "lazy-load" the children, which means that it does not actually load all the children when loading the parent. Instead, it loads them when requested to do so. You can either request this explicitly or, and this is far more common, hibernate will load them automatically when you try to access a child.

Lazy-loading can help improve the performance significantly since often you won't need the children and so they will not be loaded.

Any dereference of parent.getChildren() will cause Hibernate to load all the children in the collection in one db query. Unless you used the very special "extra lazy" lazy loading hint. Or unless you cache the collection in second level cache and the associated children are not also cached.

Bydefault lazy loading is true.Lazy loading means when the select query is executed it will not hit the database. It will wait for getter function i.e when we required then ,it will fetch from the datbase. for example: You are a parent who has a kid with a lot of toys. But the current issue is whenever you call him (we assume you have a boy), he comes to you with all his toys as well. Now this is an issue since you do not want him carrying around his toys all the time. So being the rationale parent, you go right ahead and define the toys of the child as LAZY. Now whenever you call him, he just comes to you without his toys.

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