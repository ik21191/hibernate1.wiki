_**Where to annotate mapping on field or getter method**_

if you apply the annotation to the field, the jpa provider directly sets the field. If you annotate the getter, the JPA provider uses the accessor methods.

I prefer field access for a couple of reasons:
* You do not need to provide getters and setters for all properties, so this actually enhances encapsulation.
* I prefer to have the information grouped at the beginning of a class on the fields because I thinks it is more readable

Mapping reference: https://www.thoughts-on-java.org/ultimate-guide-association-mappings-jpa-hibernate/

https://www.concretepage.com/hibernate/hibernate-bidirectional-mapping-example-with-jointable-annotation

_**ACID property**_ : https://www.geeksforgeeks.org/acid-properties-in-dbms/

_**Inheritance Mapping**_: https://www.javatpoint.com/table-per-subclass