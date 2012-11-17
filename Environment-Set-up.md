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

[Glassfish](http://glassfish.java.net/) is our web application server. We need to configure our database connection using JDBC (link) though JNDI (link).

1. Download the MySQL JDBC Connector (bin.jar file) from the [MySql website] (http://dev.mysql.com/downloads/connector/j/). Unzip the contents.
2. Copy the bin.jar file into the glassfish lib folder. You can find the glass fish installation folder by: in Netbeans, click in the services tab, under `servers->glassfish` server. `Right click->properties` and read the domains folder.
4. Make sure the glass fish server is running. (`servers->glassfish server`, `right click->start`).
5. Go into your Glassfish Administration Console in your browser. (http://localhost:4848)[localhost:4848].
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