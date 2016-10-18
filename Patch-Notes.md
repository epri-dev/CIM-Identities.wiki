# Patch Notes for 10/18/2016

###  New File!  CreateTable.jar

**CreateTable.jar:**
* 	Creates the Database called CIMIdentity and creates the following tables:
    * 	IdentifiedObject
    * 	Identity
    * 	Name
    * 	NameType
    *	NameTypeAuthority
* 	It requires only that you already have PostgreSQL installed and that you know the password.  Also need Java to run the application.

**DataEntry.jar:**
* 	Added password authentication instead of hardcoding password into the code, eliminating the need to use NetBeans and write any code yourself.
    * 	Original documentation explaining the creation is still helpful in case the end-user wants to make any custom changes.
* 	Changed it from the original so that the Combo Boxes were sorted alphabetically.
* 	Replaced all System.out.println methods with ShowMessageDialog methods to display messages to user.

_Future functionality to consider implementing:_
* 	Having the ability to both add and remove data in the same application would be a nice feature (eliminates the need to use SQL for both).
* 	Creating an additional app for viewing the data all in one table would also be nice (again eliminating the need to use SQL to query the data).
* 	Creating a program that would take existing data from an old database and transmit it to the new one.




