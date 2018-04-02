People that support the Common Information Model (CIM) for the utility industry (the data model behind International Electrotechnical Commission standards, IEC 61970, IEC 61968, and IEC 62325) are often asked, "Can you use the CIM to define a database schema?" The answer is that technically, yes. In fact, the data model is expressed in unified modeling language (UML) and maintained in Sparx Systems Enterprise Architect. The data model contains all of the classes, attributes, and relationships between the classes such as associations, compositions, and inheritance one might expect to find in a data model. However, programmers and database managers know that there is more to the design of a database than simple converting UML into data definition language (DDL). However, that being said, having an example of how this might be done is a useful exercise in seeing the CIM applied in a practical manner. To this end the Electric Power Research Institute (EPRI) has created an example application that takes one of the basic constructs of the CIM; the way identities are managed, and creating both the database schema to support this application, and some example code to support an application that uses this simple database.
# Understanding CIM Identities 
The first thing that the reader should understand about the CIM is how identities are managed. Primarily identities are managed using the IdentifiedObject class, which contains the attribute mRID. mRID is the abbreviation for master resource identification. By definition, (although not by datatype) the mRID is supposed to be a globally unique identifier (GUID). Technically it is defined as a string, but most application restrict the datatype to be a GUID, and for the purposes of this application, this is how mRID is defined.  

The other means to manage identities is by use of the Names class. The Names class has an attribute of name  optional associations to the NameType class, and the NameTypeAuthority class. The use of the Names class enables uniquely identifying an entity when a GUID is not available. By rule, in the CIM one must use either IdentifiedObject or the Names class. However, they may also be used together. This can be helpful because not only can one see the unique GUID that has been applied to an entity, one could also manage what the source of this ID was, for example, was this ID provided by the vendor or was this assigned by the utility? For the purposes of this application both are used together. The schema view of the eXtensible Schema Definition (XSD) for this relationship is shown in the figure below. 

![CIM schema](https://github.com/epri-dev/CIM-Identities/blob/master/CIM-schema.png)

# Creating the Database 

Each class of the CIM can be converted to a table in a database, where simple categories such as "description" or "name" are represented as columns in the table and dependent classes are represented as new tables linked to the parent by a foreign key. The Identity table should contain a GUID – ideally the mRID – and, for data entry via a form, some means of indexing. This GUID will be the primary key for the Identity table, and the foreign key passed down to dependent tables. 
![Table Relationships](https://github.com/epri-dev/CIM-Identities/blob/master/table-relationships.png)

Above is a reverse engineered UML model representing the database, with the foreign keys shown as links.  

The SQL commands for a pre-made version of this are available on the CIM-Identities GitHub under the folder "SQL and Java Code docs." However, for this particular database to work in conjunction with the Java provided, you should add an automatically incrementing column named "entry" to the Identity table. This column is not essential for storing data and does not represent best practice, but was used in Java for retrieving a randomly generated UUID. 

# Creating the Data Entry form
 
The next step towards creating a useful database is linking it to a Java entry form.  Eventually Java can be used to create a web service for the database. 

First create the GUI for the data entry form.  This can be done through the Java Swing class, and NetBeans has a GUI for quickly creating and editing Swing applications. 
![Example data entry form](https://github.com/epri-dev/CIM-Identities/blob/master/data-entry-form.png)

Next, a connection to the database must be made. In the Projects window, click the "Services" tab, then right click "Database" and select "New Connection," then select PostgreSQL and click next.   
![New connection wizard](https://github.com/epri-dev/CIM-Identities/blob/master/new-connection.png)
For PostgreSQL, most of the default information is correct, but you must replace "postgres" with your database name at the end of the JDBC URL, as highlighted below. 
![Customize connection](https://github.com/epri-dev/CIM-Identities/blob/master/Customize-connection.png)
Complete the connection wizard. Make sure the PostgreSQL JDBC Driver is in your project's library. If it's not there, simply right click "Libraries" in the Projects window to the left and select "Add Library." Select PostgreSQL JDBC Driver from the collection and choose "Add Library." 

![Add Library](https://github.com/epri-dev/CIM-Identities/blob/master/add-library.png)

