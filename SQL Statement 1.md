SQL Statement:

price>50

SELECT \*  FROM products where price>50;

​

Edit the SQL Statement, and click "Run SQL" to see the result.



Number of Records: 7

ProductID	ProductName	SupplierID	CategoryID	Unit	Price

9	Mishi Kobe Niku	4	6	18 - 500 g pkgs.	97.00

18	Carnarvon Tigers	7	8	16 kg pkg.	62.50

20	Sir Rodneys Marmalade	8	3	30 gift boxes	81.00

29	Thüringer Rostbratwurst	12	6	50 bags x 30 sausgs.	123.79

38	Côte de Blaye	18	1	12 - 75 cl bottles	263.50

51	Manjimup Dried Apples	24	7	50 - 300 g pkgs.	53.00

59	Raclette Courdavault	28	4	5 kg pkg.	55.00







assignment



SQL Statement:

products where categoryid=5

SELECT \* FROM products where categoryid=5;

​

Edit the SQL Statement, and click "Run SQL" to see the result.



Result:

umber of Records: 7

ProductID	ProductName	SupplierID	CategoryID	Unit	Price

22	Gustafs Knäckebröd	9	5	24 - 500 g pkgs.	21.00

23	Tunnbröd	9	5	12 - 250 g pkgs.	9.00

42	Singaporean Hokkien Fried Mee	20	5	32 - 1 kg pkgs.	14.00

52	Filo Mix	24	5	16 - 2 kg boxes	7.00

56	Gnocchi di nonna Alice	26	5	24 - 250 g pkgs.	38.00

57	Ravioli Angelo	26	5	24 - 250 g pkgs.	19.50

64	Wimmers gute Semmelknödel	12	5	20 bags x 4 pieces	33.25



**exercise**

display all orders

display all customers

display categoryName, description from categories;



sql shell is a command line interface used to interact with postres Database

commands and querries.

use #\\l to list all databses

create a database by create database **database\_name;**

