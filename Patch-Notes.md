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


# Patch Notes for 11/21/2016

**CreateTable.jar**
*  Switched UUID from "ON DELETE NO ACTION" to "ON DELETE CASCADE" so that deleting a UUID would delete its entries in the other tables.

**WebDataEntry**
* The web page has a new look!  CSS and Bootstrap have been implemented to give the web application a more fluid and appealing design.
* Added dropdown menus similar to combo boxes from the Swing Application.
* Added algorithm for eliminating duplicates from the dropdown selection menu in O(1) time in case of large sets of data.
* Further fleshed out the web application by adding hyperlinks to view all data currently in the table.  Will eventually add on delete capability, as well as viewing data by certain criteria. 

# Patch Notes for 2/24/2017

* Entries are dynamically updated in the combo boxes upon insertion/deletion/modification.
* New functionality has been added to the Insert/Modify/Deletion radio buttons.
  * Delete now removes all fields except for the one to manually enter the UUID.
  * Modify has all fields enabled except for the one to randomly generate UUID.
  * “Randomly Generate” is automatically selected for Insert, while “Enter here:” Radio button is automatically selected for Modify/Delete.
  * Combo boxes are cleared when switching from Insert or Modify to Delete, and also upon submission of data.
* “Export to .csv” button added to “View Database” tab.  This creates a csv file in the projet’s main directory that can be opened in Excel and modified as the user wishes without affecting the database.
