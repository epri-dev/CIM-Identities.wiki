# CIM Identities Web Service : Using IEC 61968-100 Standard

## Table of Contents
1. [Why use a Web Service?](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS#why-use-a-web-service)
2. [Common Information Model IEC 61968 Messages](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS#common-information-model-iec-61968-messages)
    1. [Header](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS#header)
    1. [Payload](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS#payload)
    1. [Reply](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS#reply)
3. [Web Service Application Creation](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS#web-service-application-creation)
## Why use a Web Service?
When researching different aspects about the project, the question came up:  Why do this is as a web service instead of directly connecting to a database?  A quick search of the question online pulled up this response on Stack Overflow

1.	Security. You're not granting DB access to anyone but web server/app user.
This is extra important when you have tons of users. You avoid the pain of user/role maintenance on DB side.
2.	DB load reduction. Web service can cache the data it retrieved from DB.
3.	Ability for fault tolerance - the service can switch between primary/DR data sources without having details of fail-over be implemented by service consumers.
4.	Scalability - the service can spread requests between several parallel data sources without having details of the resource picking be implemented by service consumers.
5.	Encapsulation. You can change underlying DB implementation without impacting service users.
6.	Data enrichment (this includes anything from client customization to localization to internalization). Basically any of these might be useful but any of them is a major load on database and often very hard to implement inside a DB.
7.	May or may not apply to you - certain architecture decisions are not DB aces friendly. E.g. Java Servers running on Unix have an easy access to a database, whereas a java client running on a Windows PC is not database aware nor do you possibly want it to be.
8.	Portability. Your clients may not all be on the same platform/architecture/language. Re-creating a good data access layer in each one of those is harder (since it must take into account such issues as above-mentioned failovers/etc...) than building a consumer layer for a web service.
9.	Performance tuning. Assuming the alternative is clients running their own queries (and not pre-canned stored procedures), you can be 100% sure that they will start using less than optimal queries. Also, if the web service bounds the set of allowable queries, it can help with your database tuning significantly. I must add that this logic is equally applicable to stored procedures, not unique to web services.

**What about this Web Service vs Client stuff?**

There are two major pieces of a Web Service.  One is the Web Service Application itself, and another is the Web Service client.  The Web Service Application is in charge of defining the data (what type is it, what does it look like, etc.) and handles the direct connection to the database, while the client application is what the customer sees, i.e. the GUI (Graphical User Interface) that they use to send data to the server.  The client is responsible for obtaining the data, and then the Web Service takes that data and handles the rest.

It is because of this that a client can get away with using an older version of software despite changes to the underlying Web Service.  

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS)

## Common Information Model IEC 61968 Messages
### Header

**Required Fields**:
* Verb
* Noun
* (if User) UserID
* (if Property) Name

**Optional Fields**:
* Revision
* ReplayDetection
* Context
* Timestamp
* Source
* AsyncReplyFlag
* ReplyAddress
* AckRequired
* User
* MessageID
* CorrelationID
* Comment
* Property
* other

### Payload

**Required Fields**:
* None

**Optional Fields**:
* Format (Hint as to format of payload e.g. XML, RDF, SVF, PDF, etc.)
* Other (For XML payload, usually CIM profiles defined using an XSD in a profile specific namespace)
* OperationSet
* Compressed
* ID
  * idType
  * idAuthority
  * kind

### Reply

The only required part of the Reply is the Result, which is either “OK”, “PARTIAL”, or “FAILED”.  In this particular application, “PARTIAL” shouldn’t be possible, so check for reply.value.getResult().equals(“OK”) or “FAILED”.  The “FAILED” message should only appear upon some type of user-error or data connection error, therefore even exceptions should call the web service methods.

[Back to the top](https://github.com/epri-dev/CIM-Identities/wiki/Creating-Contract-First-Web-Service-Through-JAX-WS)

## Web Service Application Creation

Most Java web applications consist of two separate applications: the web service and web service client.  The web service contains the WSDL and XSD(s), as well as the Java files that describe those XSDs and their implementation.  Put simply, the Web Service contains the generic information for using the Web Service, while the client would have more flexibility depending on the developer.

**Web Service**:
* Defines the structure of the data and what data is expected
* Implements the methods described in the WSDL
* Implements getter/setter methods for classes that represent each element in the XSDs

**Web Service Client**:
* Custom-tailored application that makes use of the existing WSDL/XSDs
* Invokes methods in the Web Service that are defined in the WSDL, such as *createdCIMIdentitiesRequest()*

### Creating the Web Service in NetBeans

To create the SOAP web service in NetBeans, start a **New Project** and select **Java Web** under categories, and then **Web Application** under Projects.  This will create an index.html file that isn’t needed, so feel free to delete that.  In the Navigator, right click the project and select **“New”** -> **“Web Service from WSDL”** and select the WSDL file being used as the base.  

***Note***  
* Since the WSDL in this case relies on pre-built XSDs, an error message may appear because it was unable to find the XSDs.  Therefore it is advised that a directory named "xsd" is within the same directory as the wsdl file, with the proper XSDs also located within that directory.

![File structure](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/WSTutorial1.png)
![File structure](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/WSTutorial2.png)

Be mindful of error messages received during this process.  For instance, a common error could be the following:

![Error message](https://github.com/epri-dev/CIM-Identities/blob/master/Pictures/WSTutorial3.png)

This was due to the namespaces not being properly assigned.  Namespace names must be consistent, so anything changed in one XSD should be changed in another if they’re referencing the same namespace (this may sound like common sense, but it’s an easy mix-up to make with so many different namespaces being used).
