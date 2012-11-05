# Environment Set-up

## Netbeans IDE

[Netbeans](http://netbeans.org/) is used as our development environment. Download the 'all' version with the [Glassfish](http://glassfish.java.net/) web application server included.

Additional configuration

### Checkstyle

The [Checkstyle](http://checkstyle.sourceforge.net/) plugin shows code warnings when the Java code does not adhere to our coding standards. 

To install:

* Under the menu `Tools->Plugins` select the `Settings` tab.
* Add a new source, name="Checkstyle", URL=http://www.sickboy.cz/checkstyle/autoupdate/autoupdate-3.xml
* Under the `Available Plugins` select the two checkstyle plugins (if not there, click the `Reload Catalog` button).

To configure:

* Under the menu `Tools->Options`, selected the `Checkstyle` tab
* Check the `Enable Custom Configuration` checkbox
* Set the config file to the `checkstyle.xml` file found at the root of the ROMS project

### Code Templates

OE - TBD

## MySql

* Download the MySql Community Server from http://dev.mysql.com/downloads/mysql/ and install it.
   * Create a root user, with your password of choice
* Create the ROMS database by
   * Open a command window (or terminal window for *nix users)
   * Run the database user creation script using: `mysql --user root --password < \path\to\rbc1b\roms\database\000.sql` and enter the root password.
   * Run the database schema creation script using: `mysql --user root --password < \path\to\rbc1b\roms\database\001.sql` and enter the root password.
   * Optionally populate some dummy data using `mysql --user root --password < \path\to\rbc1b\roms\database\001-dummy.sql` and enter the root password.

## Glassfish

Glassfish is a Java Application Server that allows us to run our Java Web Applications over the Internet. Yet, Glassfish does more than that. Through the Administration Console, we can set up a connection from the Glassfish Application Server to our MySQL Database Server (we will see how this is done in this section). We will look at a Naming Service called JNDI (Java Naming and Directory Interface) which uses a JDBC connection to the MySQL database (or any other database).

### What is JNDI?

Put simply, JNDI is a Naming Service that binds services to a specific name. To illustrate this further, the Internet Domain Name System (DNS) maps and translates hostnames of servers to their IP Addresses. Without this, we would have remember the address: 173.194.66.99 for google.com. Far too taxing on our brains! Therefore, DNS binds a hostname (google.com) with the IP Address just given. In the same way, JNDI uses a specified name (can be any name, as long as it is unique) which is bound to a specific service; that service is a JDBC connection, more specifically, a JDBC resource.

### What is a JDBC resource?

JDBC is Java's Database Connectivity which allows us to connect Java applications to a number of databases, including MySQL. 
 
### Why is JNDI needed?

Our Java Web Applications use the Spring Framework. Our Spring configuration uses a bean, not a Coffee bean, but an XML definition of a Managed Java Object, that uses the JNDI name. This name is then looked up to see which service it is bound to. In the Java Web Application, it is in the applicationContext.xml file as:

<jee:jndi-lookup id="dataSource" jndi-name="jdbc/_roms" />

Note that the Name is 'jdbc/_roms'. The Name is critical. Imagine typing in googley.com instead of google.com.

### Glassfish setup

Now that we have build a foundation, we can go through the steps of configuring your Glassfish environment for JNDI and a JDBC Resource. Hopefully, the following steps will be slightly easier to comprehend.

1. Find the installation directory of the Glassfish application server you are using. (If you are using Linux, the appropriate place this would be is under the directory /opt/glassfishv3/). If you are using Windows, please open your NetBeans application. To the left of the screen, you can a few tabs: 'Projects'; 'Files'; and 'Services'. Under the 'Services' tab, open the Servers tree. You should then see your Glassfish server. Right-click this Glassfish server and click Properties. This will show the installation directory of your Glassfish instance.
2. Download the MySQL JDBC Connector (bin.jar file) from the MySQL website: http://dev.mysql.com/downloads/connector/j/ 
Unzip the contents and copy the bin.jar file that is inside the zipped folder.
3. Paste the bin.jar file to the Glassfish installation directory GLASSFISH_INSTALL\glassfishv3\glassfish\lib
4. Back in the NetBeans application, stop the Glassfish server by Right-clicking your Glassfish instance under the 'Services' tab and clicking 'Stop'. After 30 seconds Right-click the Glassfish instance and start it up again.
5. Go into your Glassfish Administration Console. This can be accessed by using the following URL in your web browser: localhost:4848. 
6. On the left side of the Administration Console, there are a number of options that you can choose. Choose  the option (branch) 'JDBC' and then the sub-option 'Connection Pools'. This opens a table of JDBC Connection Pools. Then, click the 'New' button.
7. The name of the JDBC connection Pool can be anything (as long as it is unique). For now, let's put the name 'mysqlpool'. The Resource Type should be 'javax.sql.DataSource' (from the Drop-down menu) and the Database Vendor should be selected as 'MySql'. After this, click the 'Next' button.
8. Check the 'Ping Enabled' check-box. 
9. Scroll down to the bottom of the page where Additional Properties are listed. The following properties must be set to the correct values: 
    * URL: jdbc:mysql://localhost:3306/ROMS
    * User: This should be the username that you set for your MySQL server instance, e.g. root
    * Password: This should be set to the password of the username given in the 'User' property above.
    * DatabaseName: ROMS
10. Once the properties have been filled out, click the 'Finish' button. After this click the 'Ping' button to test the connection to the Database. (This should return a successful result).
11. Back to the left panel on the Administration Console, under the 'JDBC' tree, there is a branch called 'JDBC Resources'. Click this branch. This will show all the JDBC JNDI Resources used by your GlassFish instance.
12. Click 'New'.
13. In the 'JNDI Name' option, type the following string: jdbc/_roms
14. The option 'Pool Name' should be set to the JDBC Connection Pool name that we had set in step 7 (mysqlpool). Click 'OK' to finish.

This completes the JNDI and JDBC Connection settings. Enjoy!! If there are any problems, please have a look at the following article from 2008 (which is very old in the Computing world) http://www.albeesonline.com/blog/2008/08/06/creating-and-configuring-a-mysql-datasource-in-glassfish-application-server/ 
If this does not help you, then please email me: rahul.singh@blackcrowsys.com.