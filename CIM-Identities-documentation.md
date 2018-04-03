People that support the Common Information Model (CIM) for the utility industry (the data model behind International Electrotechnical Commission standards, IEC 61970, IEC 61968, and IEC 62325) are often asked, "Can you use the CIM to define a database schema?" The answer is that technically, yes. In fact, the data model is expressed in unified modeling language (UML) and maintained in Sparx Systems Enterprise Architect. The data model contains all of the classes, attributes, and relationships between the classes such as associations, compositions, and inheritance one might expect to find in a data model. However, programmers and database managers know that there is more to the design of a database than simple converting UML into data definition language (DDL). However, that being said, having an example of how this might be done is a useful exercise in seeing the CIM applied in a practical manner. To this end the Electric Power Research Institute (EPRI) has created an example application that takes one of the basic constructs of the CIM; the way identities are managed, and creating both the database schema to support this application, and some example code to support an application that uses this simple database.
# Understanding CIM Identities 
The first thing that the reader should understand about the CIM is how identities are managed. Primarily identities are managed using the IdentifiedObject class, which contains the attribute mRID. mRID is the abbreviation for master resource identification. By definition, (although not by datatype) the mRID is supposed to be a globally unique identifier (GUID). Technically it is defined as a string, but most application restrict the datatype to be a GUID, and for the purposes of this application, this is how mRID is defined.  

The other means to manage identities is by use of the Names class. The Names class has an attribute of name  optional associations to the NameType class, and the NameTypeAuthority class. The use of the Names class enables uniquely identifying an entity when a GUID is not available. By rule, in the CIM one must use either IdentifiedObject or the Names class. However, they may also be used together. This can be helpful because not only can one see the unique GUID that has been applied to an entity, one could also manage what the source of this ID was, for example, was this ID provided by the vendor or was this assigned by the utility? For the purposes of this application both are used together. The schema view of the eXtensible Schema Definition (XSD) for this relationship is shown in the figure below. 

![CIM schema](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/CIM-schema.png)

# Creating the Database 

Each class of the CIM can be converted to a table in a database, where simple categories such as "description" or "name" are represented as columns in the table and dependent classes are represented as new tables linked to the parent by a foreign key. The Identity table should contain a GUID – ideally the mRID – and, for data entry via a form, some means of indexing. This GUID will be the primary key for the Identity table, and the foreign key passed down to dependent tables. 
![Table Relationships](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/table-relationships.png)

Above is a reverse engineered UML model representing the database, with the foreign keys shown as links.  

The SQL commands for a pre-made version of this are available on the CIM-Identities GitHub under the folder "SQL and Java Code docs." However, for this particular database to work in conjunction with the Java provided, you should add an automatically incrementing column named "entry" to the Identity table. This column is not essential for storing data and does not represent best practice, but was used in Java for retrieving a randomly generated UUID. 

# Creating the Data Entry form
 
The next step towards creating a useful database is linking it to a Java entry form.  Eventually Java can be used to create a web service for the database. 

First create the GUI for the data entry form.  This can be done through the Java Swing class, and NetBeans has a GUI for quickly creating and editing Swing applications. 
![Example data entry form](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/data-entry-form.png)

Next, a connection to the database must be made. In the Projects window, click the "Services" tab, then right click "Database" and select "New Connection," then select PostgreSQL and click next.   
![New connection wizard](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/new-connection.png)
For PostgreSQL, most of the default information is correct, but you must replace "postgres" with your database name at the end of the JDBC URL, as highlighted below. 
![Customize connection](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Customize-connection.png)
Complete the connection wizard. Make sure the PostgreSQL JDBC Driver is in your project's library. If it's not there, simply right click "Libraries" in the Projects window to the left and select "Add Library." Select PostgreSQL JDBC Driver from the collection and choose "Add Library." 

![Add Library](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/add-library.png)

![Available libraries](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/Available-libraries.png)

To connect the database to your data entry form, use the code 

 

    import java.sql.Connection; 

    import java.sql.DriverManager; 

    import java.sql.SQLException; 

    Import java.sql.Statement; 

 

    public yourclassname(){ 

      \\ init code for data entry form up here 
      public void methodname (){  

      try { 

        Connection con = DriverManager.getConnection(host, uName, uPass); 

        Statement stmt = con.createStatement(); 

      } catch(SQLException err) { 

        System.out.println(err.getMessage); 

      } 

     } 

     \\ code for elements of data entry form down here 

    } 

where "host" is the JDBC URL as a string, and uName and uPass are strings for the username and password required to connect to the database. The Statement will handle execution of SQL queries, as explained later in this documentation. 

Retrieving and sending information to and from the database should all be handled in the try block of the method where the connection is made. The method can then be called whenever transfer of information is needed. For instance, you can add data to the tables by creating a string for the SQL query and then using the method stmt.executeUpdate(string). The following code would add the strings for variables "value1" and "value2" to a table, TableName, with two columns, column1 and column2. Note that this is bad practice for a larger application because of the risk of SQL Injection, but that is not a concern for the present scale of the project. 

 
    String string1 = "some name";
    String string2 = "some description"; 
    String insertData = "INSERT INTO public.\"TableName\"(column1, column2)" + "VALUES (" + string1 + ", " + string2 ")"; 

    stmt.executeUpdate(insertData); 
 

Retrieving information is somewhat more complicated, because the associated method,  stmt.executeQuery(), returns data as a ResultSet. A ResultSet depends on the connection that produced it and data contained within it cannot be accessed outside of the method. To flexibly access information from a database, the ResultSet can easily be written to an ArrayList. Add the following import statements: 

    import java.sql.ResultSet; 
    import java.util.ArrayList; 

Initialize the ArrayList at whichever level it will be used: 

    ArrayList<String> dataArray = new ArrayList<>();  

Then use the following code structure after the statement initialization in the try block: 

    String getData = "SELECT DISTINCT " + column + " FROM " + table; 

    ResultSet dataSet = stmt.executeQuery(getData); 

    while(dataSet.next()) { 
      dataArray.add(dataSet.getString(column)); 
    } 

This will return an ArrayList with all the entries from some column in some table, defined elsewhere. The values in the ArrayList can be accessed outside of the method containing the connection. Note that the example code uses variables for most columns, tables, and values because this allows for greatest flexibility of code. This makes it much easier to design and edit a functional, easy-to-use data entry form. 

Once you've constructed a method that can retrieve or send data, it can be called from the swing elements that handle data. So the "Enter" button should send what the user typed into the text fields to the database, or a ComboBox might retrieve unique values from a table for the user to select from. 

# Database Access as a Web Service 

Some effort has been made towards implementation as a SOAP-based web service using the server Glassfish. The handling code from the prior Java form project was used as a web method, and a Java servlet was used to communicate between the web methods and a JSP page that displayed a more basic version of the Swing form design, written as HTML. Further development along this line could consist of improving the HTML design, and potentially using JSTL markup to populate HTML comboboxes to make the web form more equivalent to its Swing counterpart. Or perhaps there is some better architecture entirely for implementing database access as a web service. 

The entire web service endeavor has been included on GitHub, for anyone interested in examining the architecture of an imperfect but workable implementation. 

# Summary

This project is a proof-of-concept that has shown the Common Information Model can be transferred to a database. The SQL-based data structure can then be interfaced with via Java and potentially then deployed as a web service, on a web site, readily accessible from anywhere. 

In fact, implementation of the database structure is fairly simple. The code for creating SQL tables is available on GitHub; it can simply be copied into a PostgreSQL query and run. From there, a Java form can be written to connect to the database and either send user inputs back to it, or retrieve and display information from the database for the user to access. This code, too, is available on GitHub. There are many possibilities beyond what was explored in the scope of this project, both in terms of exposing the database using Java, and exposing the entire service on the web. 