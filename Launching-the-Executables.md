# Getting started
1. [Software Needed](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#software-needed)
2. [Overview](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#overview)
3. [Understanding CIM Identities](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#understanding-cim-identities)
4. [Creating the Database](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#creating-the-database)
5. [Creating Data Entry Form with Java](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#creating-a-data-entry-form-with-java)
  * [Adding Modification/Delete Capabilities to the Form](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#adding-modificationdelete-capabilities-to-the-form)
  *  [Database View](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#view-database-capability)
  *  [Exporting Data](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#exporting-data)
6. [Remote Access via Web Application](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#remote-access-via-web-application)
  * [Configuring your PostgreSQL Database for Remote Access](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#configuring-your-postgresql-database-for-remote-access) 
  * [Creating the Web Application](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#creating-the-web-application)
  * [Accessing WebDataEntry](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#running-webdataentry)
  * [Code Differences Between Web Application and Swing Application](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables#code-differences-between-web-application-and-swing-application)

## Software Needed
* [PostgreSQL](https://www.postgresql.org/)
* [Java](https://www.java.com/en/)
* [NetBeans and JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk-netbeans-jsp-142931.html)
* [Glassfish](http://www.oracle.com/technetwork/middleware/glassfish/downloads/index.html)

## Overview

People that support the Common Information Model (CIM) for the utility industry (the data model behind International Electrotechnical Commission standards, IEC 61970, IEC 61968, and IEC 62325) are often asked, "Can you use the CIM to define a database schema?" The answer is that technically, yes. In fact, the data model is expressed in unified modeling language (UML) and maintained in Sparx Systems Enterprise Architect. The data model contains all of the classes, attributes, and relationships between the classes such as associations, compositions, and inheritance one might expect to find in a data model. However, programmers and database managers know that there is more to the design of a database than simple converting UML into data definition language (DDL). However, that being said, having an example of how this might be done is a useful exercise in seeing the CIM applied in a practical manner. To this end the Electric Power Research Institute (EPRI) has created an example application that takes one of the basic constructs of the CIM; the way identities are managed, and creating both the database schema to support this application, and some example code to support an application that uses this simple database.  
 
[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
## Understanding CIM Identities 
 
The first thing that the reader should understand about the CIM is how identities are managed. Primarily identities are managed using the IdentifiedObject class, which contains the attribute mRID. mRID is the abbreviation for master resource identification. By definition, (although not by datatype) the mRID is supposed to be a globally unique identifier (GUID). Technically it is defined as a string, but most application restrict the datatype to be a GUID, and for the purposes of this application, this is how mRID is defined.  
 
The other means to manage identities is by use of the Names class. The Names class has an attribute of name  optional associations to the NameType class, and the NameTypeAuthority class. The use of the Names class enables uniquely identifying an entity when a GUID is not available. By rule, in the CIM one must use either IdentifiedObject or the Names class. However, they may also be used together. This can be helpful because not only can one see the unique GUID that has been applied to an entity, one could also manage what the source of this ID was, for example, was this ID provided by the vendor or was this assigned by the utility? For the purposes of this application both are used together. The schema view of the eXtensible Schema Definition (XSD) for this relationship is shown in the figure below. 
 
![CIM XSD](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/CIM%20Schema.png)

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
## Creating the Database 
 
Each class of the CIM can be converted to a table in a database, where simple categories such as "description" or "name" are represented as columns in the table and dependent classes are represented as new tables linked to the parent by a foreign key. The Identity table should contain a GUID – ideally the mRID – and, for data entry via a form, some means of indexing. This GUID will be the primary key for the Identity table, and the foreign key passed down to dependent tables. 
 
![UML Model](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/UML%20Model.png)
 
Above is a reverse engineered UML model representing the database, with the foreign keys shown as links.  
 
For a premade version of this, navigate to SQL and Java code docs/CreateTable/dist and launch the CreateTable.jar executable.  Please note, however, that you may first need to execute the driver file: CIM-Identities/SQL and Java code docs/CreateTable/dist/lib/postgresql-9.2-1002.jdbc4.jar. What this does is prompt you for your PostgreSQL password and then creates the aforementioned database, relations and attributes in your local PostgreSQL server.

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
## Creating a Data Entry Form with Java

The next step towards creating a useful database is linking it to a Java entry form.  Eventually Java can be used to create a web service for the database. 
 
First create the GUI for the data entry form.  This can be done through the Java Swing class, and NetBeans has a GUI for quickly creating and editing Swing applications.

![Swing Application](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Swing%20App.png)

Next, a connection to the database must be made. This can be done directly in the code, or through a GUI.  If you want to go through the GUI:  In the Projects window, click the "Services" tab, then right click "Database" and select "New Connection," then select PostgreSQL and click next.  

![](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/GUI%20DB%20Conn.png)

For PostgreSQL, most of the default information is correct, but you must replace "postgres" with your database name at the end of the JDBC URL, as highlighted below.

![Connection Wizard](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Conn%20Wizard.png)

Complete the connection wizard. Make sure the PostgreSQL JDBC Driver is in your project's library. If it's not there, simply right click "Libraries" in the Projects window to the left and select "Add Library." Select PostgreSQL JDBC Driver from the collection and choose "Add Library."

![Add JDBC Driver](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Add%20Library.png)

To connect the database to your data entry form, use the code:

    import java.sql.Connection; 
    import java.sql.DriverManager; 
    import java.sql.SQLException; 
    import java.sql.Statement; 
 
    public yourclassname(){ 
 
    \\ init code for data entry form up here 
 
    public void methodname (){  
  
      try{ 
        Connection con = DriverManager.getConnection(host, uName, uPass); 
 
        Statement stmt = con.createStatement(); 
      } 
 
      catch(SQLException err){ 
        System.out.println(err.getMessage); 
      } 
    } 
    \\ code for elements of data entry form down here 
    }

where "host" is the JDBC URL as a string, and uName and uPass are strings for the username and password required to connect to the database. The Statement will handle execution of SQL queries, as explained later in this documentation. 
 
Retrieving and sending information to and from the database should all be handled in the try block of the method where the connection is made. The method can then be called whenever transfer of information is needed. For instance, you can add data to the tables by creating a string for the SQL query and then using the method stmt.executeUpdate(string). The following code would add the strings for variables "value1" and "value2" to a table, TableName, with two columns, column1 and column2. Note that this is bad practice for a larger application because of the risk of SQL Injection, but that is not a concern for the present scale of the project.

    String string1 = "some name" 
    String string2 = "some description" 
 
    String insertData = "INSERT INTO public.\"TableName\"(column1, column2)" 
                            + "VALUES (" + string1 + ", " + string2 ")"; 
    stmt.executeUpdate(insertData)

Retrieving information is somewhat more complicated, because the associated method,  stmt.executeQuery(), returns data as a ResultSet. A ResultSet depends on the connection that produced it and data contained within it cannot be accessed outside of the method. To flexibly access information from a database, the ResultSet can easily be written to an ArrayList. Add the following import statements: 

    import java.sql.ResultSet; 
    import java.util.ArrayList;

Initialize the ArrayList at whichever level it will be used:

    String getData = "SELECT DISTINCT " + column + " FROM " + table; 
 
    ResultSet dataSet = stmt.executeQuery(getData); 
    while(dataSet.next()){ 
      dataArray.add(dataSet.getString(column)); 
    }

This will return an ArrayList with all the entries from some column in some table, defined elsewhere. The values in the ArrayList can be accessed outside of the method containing the connection. Note that the example code uses variables for most columns, tables, and values because this allows for greatest flexibility of code. This makes it much easier to design and edit a functional, easy-to-use data entry form. 

However, the ArrayList unfortunately doesn't store data in a sorted order, nor does it eliminate duplicates.  For this reason, we must create a LinkedHashSet from the List.  Rather than iterate through the list and compare each entry with one another (an O(N^2) implementation), we store the data from the ArrayList in a LinkedHashSet, and then move it back into the ArrayList so that we can access the data by index.  The code to do this is in a much-improved O(NlogN) time.  However, even with such a speed, this is still inefficient and future endeavors should be made to store it into a Set from the beginning.  This was the code used to sort the data, remove duplicates, and put the sorted data back into the ArrayList.

    Set<String> toRetain = new TreeSet<String>(String.CASE_INSENSITIVE_ORDER);
    toRetain.addAll(forCombo);
    Set<String> set = new LinkedHashSet<String>(forCombo);
    set.retainAll(new LinkedHashSet<String>(toRetain));
    forCombo = new ArrayList<String>(set);

Note that even this isn't ideal.  For very large data sets, an ArrayList would take O(N) time to iterate through the list.  Instead, while developing the web application, data was stored in a LinkedHashSet, which even its worst case scenario would run at O(1) or constant time, a massive increase in efficiency for large sets of data.

Once you've constructed a method that can retrieve or send data, it can be called from the swing elements that handle data. So the "Enter" button should send what the user typed into the text fields to the database, or a ComboBox might retrieve unique values from a table for the user to select from.

To create use a pre-built version of this, navigate to CIM-Identities/SQL and Java code docs/DataEntry/dist/DataEntry.jar and enter your password (assuming you have already launched the executable to create the tables).  Again, if you encounter a "No suitable driver found" error, this means you must first launch the executable CIM-Identities/SQL and Java code docs/DataEntry/dist/lib/postgresql-9.2-1002.jdbc4.jar.

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
### Adding Modification/Delete Capabilities to the Form

In order to delete or modify entry in a database, it is necessary that the database contain a unique identifier referred to as the "Primary Key", in this case the mRID.  While one table will list the mRID as the Primary Key only, all other tables containing it should list it not only as the Primary Key, but as a Foreign Key referencing the "master" table containing that Primary Key.  In this case, the Primary Key (id_pkey) is located in the Identity table.  To maintain data integrity within the entire database, all references to id_pkey are set to "ON UPDATE CASCADE NO DELETE CASCADE" so that all entries relating to that mRID are altered/removed.

With this in mind, in order to modify or delete any information in the database, it is necessary that one manually enter the UUID in the provided field when selecting "Modify" or "Delete" or else an error message simply stating "Invalid argument" will pop up.  Some key takeaways here are:
* When deleting, only enter the mRID
* When modifying, it is the same as if creating a new entry, but mRID but be provided.
  * If you leave any field blank on modification, it will overwrite the previous field with a blank entry.

![Insert View](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/insertView.JPG)

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
### View Database Capability

The goal of this application is to prevent the user from needing to know how to use SQL or have to deal with using PostgreSQL outside of its initial setup.  To that end, functionality to view the database table was added to the application.  

![Default Table View](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/defaultTableView.JPG)

In order to view the data, simply go to the second tab and check the box at the bottom labeled "Show Data."  This is set by default to show only 30 entries, but that number can be changed by the user by manually entering a number in the "Rows per page" field.  The user can navigate the entries by pressing the "Previous" or "Next" buttons, or manually entering a page number.  These entries are sorted alphabetically by Name.  At this time there are no options to transport the data from the table into a csv file.

![Table View with data](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/tableView.JPG)

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
### Exporting Data

After a while it became apparent that a database didn't do much good without also having the ability to see and manipulate the data as the user saw fit.  As a result, the ability to port the data as a .csv file was created.  This will create a .csv file in the main directory of the application that can then be opened in Excel or an equivalent program for easier manipulation of data.

![CSV Export](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/csvExport.JPG)

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
## Remote access via Web Application

Up until now, the tutorial has been assuming that the user is accessing and modifying the database that is hosted on their local machine.  This is fine, however, in the real world it is much more likely that a database would be hosted on a server either hosted in-house or at a remote location.  Therefore, the next logical step in this process is to create a database that can be accessed remotely.  

Some effort has been made towards implementation as a SOAP-based web service using the server Glassfish. The handling code from the prior Java form project was used as a web method, and a Java servlet was used to communicate between the web methods and a JSP page that displayed a more basic version of the Swing form design, written as HTML. Further development along this line could consist of improving the HTML design, and potentially using JSTL markup to populate HTML comboboxes to make the web form more equivalent to its Swing counterpart. Or perhaps there is some better architecture entirely for implementing database access as a web service.

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)
### Configuring your PostgreSQL Database for Remote Access

On the PostgreSQL database server, by default, you’ll notice the following records towards the end of the C:\Program Files\PostgreSQL\9.6\data\pg_hba.conf. As indicated below, it accepts connections only from the localhost.

    # IPv4 local connections:
    host    all         all         127.0.0.1/32          md5
    # IPv6 local connections:
    host    all         all         ::1/128               md5

Add the following line to the ***pg_hba.conf*** server. This will allow connection from “144.58.246.143” ip-address (This is the client in our example). If you want to allow connection from multiple client machines on a specific network, specify the network address here in the CIDR-address format.  See the [PostgreSQL Tutorial](https://www.postgresql.org/docs/9.1/static/auth-pg-hba-conf.html) for more information on connecting multiple hosts to the client machine.

    host    all         all         144.58.246.143/24    md5

Next, you'll want to change the listen address in ***postgresql.conf***.  By default this is typically "localhost" so change this to 
    listen_addresses = '*'

![Editing the config file](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Postgresql_conf.PNG)

Finally, you'll want to make sure your Firewall is set up to allow connections from whichever port you use (by default, this is port #5432) by changing your "Inbound Rule" to allow TCP connections from that port.

![Firewall](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Firewall.PNG)

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)

### Creating the Web Application

Unfortunately, creating a web application isn't as simple as launching an executable as seen with the Java Swing Application.  However, you can download the entire source directory found at [CIM-Identities/CIMIdentities-w](https://github.com/epri-dev/CIM-Identities/tree/master/CIMIdentities-w).  The reason for that is, as explained by [Oracle](https://blogs.oracle.com/chengfang/entry/how_to_run_a_war):

> A war file contains JSP pages, Servlet classes, static html files, and other java classes and resources.  It has to live inside of a container provided by application/web servers, just as applets are managed by a browser.  For example, you can download and install Glassfish, Tomcat, or Jboss. 

Once you have GlassFish installed, it's time to create the web application, so open up NetBeans and start up a New Project.

![Java Web Application](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/JavaWebApp.PNG)

Give it a name and click next, and on the next screen make sure you have selected GlassFish server:

![GlassFish Server Select](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/GlassFishSelect.PNG)

Click "Next" and "Finish" and let it begin putting your project together.  Once it's finished, you'll see that you now have an index.html file.  This won't be needed so go ahead and delete it.  Instead, right click on your project the in the Project tab and select "New" and "JSP".

![Remove index.html to create index.jsp](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Delete%20HTML.PNG)

![New JSP file](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/New%20JSP.PNG)

This JSP file is going to be a mixture of HTML, CSS, Java, and Javascript.  [Index.jsp](https://github.com/epri-dev/CIM-Identities/blob/master/WebDataEntry/web/index.jsp) is the one used for this project, and you can get an idea for how to create your own JSP from there.  JSPs work similar to PHP files, where you use code to dynamically alter content of a web page.  You can create what is called "Code Islands" to execute certain tasks in between elements of HTML.  In this project, index.jsp was used in combination with [DBConn.java](https://github.com/epri-dev/CIM-Identities/blob/master/WebDataEntry/src/java/WebDataEntry/pdlo/jsp/DBConn.java) to replicate a pared-down version of the Swing Application using a web interface.

Note that rather than use the GUI to establish a connection to the Database, code is used to make that connection instead.  This code could be further altered so that rather than hardcode in the credentials, a page is launched on startup requiring credentials to be put in.  In this case, it may be easier purchase or use a [free DNS](http://www.noip.com/free) for the machine you are logging into and then modify the code to require user input for host-machine name and database password.  However, for the purposes of this project, the password to the database was hardcoded rather than requiring user input because typically when a user accesses a Database over the web, they would use credentials for the web page that are separate from the Database credentials so as to not compromise the Database's security.

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)

### Running WebDataEntry

In order to access the project, you will need:
* [NetBeans and JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk-netbeans-jsp-142931.html)
* [Glassfish](http://www.oracle.com/technetwork/middleware/glassfish/downloads/index.html)

After cloning the GitHub directory to your desktop, open up NetBeans and proceed to File > Open Project.

![Open Web Project](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Open%20Web%20Project.PNG)

From here, you can make whatever changes you feel are necessary or leave it as is.  When you are ready to launch, click Run Project (it looks a bit like the "play" button on a TV Remote).  This starts up the GlassFish server and deploys the web app to the server using directory deployment before opening your web browser at the index page.

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)

### Code Differences Between Web Application and Swing Application

Converting the Swing Application into an equivalent web application form required creating a JSP file that would run Java on the backend to communicate with the database, and HTML/CSS/JavaScript on the front end to create a presentable format.  The code for the ComboBoxes in the Swing Application was converted over from using an ArrayList to using a TreeSet instead, decreasing server load.  The code to create the combo boxes instead used the "select" HTML tag and looped through the TreeSet to dynamically create entries to choose from.  

    <select name="nt_des" onchange="chooseNTDes(this)">
                <option value=""></option>
                 <%    
                    getData.connect("nt_description", "\"NameType\"");
                    Iterator itnd = getData.forCombo.iterator();
                    while (itnd.hasNext()) {
                        Object object = itnd.next();
                    %><option value="<%
                        out.println(object); %>
                        "><% out.println(object); %>
                    </option> <%
                        }
                        getData.forCombo.clear();
                    %> 
            </select>
The LinkedHashSet data structure was chosen for several reasons, namely its O(1) runtime and its ability to remove duplicate entries.  Another major introduction was that of adding Bootstrap so that the web application would be viewable on a mobile device or a large monitor without a big change in operation.  

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Launching-the-Executables)