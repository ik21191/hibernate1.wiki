## **Hibernate Table Per Hierarchy using xml file**

By this inheritance strategy, we can map the whole hierarchy by single table only. Here, an extra column (also known as </strong>discriminator</strong>column) is created in the table to identify the class.

Payment<br/>
CreditCard extends Payment<br/>
Cheque extends Payment<br/>