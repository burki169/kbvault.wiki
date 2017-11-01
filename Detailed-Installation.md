# (Very) Detailed Installation:

*REQUIREMENTS:*

* MSSQL 2011 or higher (any edition will work fine)
* SQL Management Studio
* IIS 7 or higher
* Basic understanding of SQL, IIS, and Service accounts

1. Download KBVault from the home page ![](https://burki169.github.io/kbvault/docs/images/InstallStep1.jpg)
2. Locate the downloaded file and extract the contents ![](https://2burki169.github.io/kbvault/docs/images/InstallStep2.jpg) ![](https://burki169.github.io/kbvault/docs/images/InstallStep3.jpg)
3. Browse to the Install folder and double click on the default_kbvault script this will open SQL Management studio ![](https://burki169.github.io/kbvault/docs/images/InstallStep4.jpg)
4. Create a new database by right clicking on Databases and selecting New Database ![](https://burki169.github.io/kbvault/docs/images/InstallStep5.jpg)
5. Name the database kbvault, and click OK ![](https://burki169.github.io/kbvault/docs/images/InstallStep6.jpg)
6. Click on the new kbvault database to highlight it, then select the script on the right side and click Execute this will populate the default tables for the database ![](https://burki169.github.io/kbvault/docs/images/InstallStep7.jpg)
7.  These are the default tables created ![](https://burki169.github.io/kbvault/docs/images/InstallStep8.jpg)
8.  Execute update-version-0.31 ![](https://burki169.github.io/kbvault/docs/images/InstallStep8.jpg)
9.  Execute update-version-0.40 ![](https://burki169.github.io/kbvault/docs/images/InstallStep10.jpg) You may get the following error ![](https://burki169.github.io/kbvault/docs/images/ExpectedError1.jpg)
10.  Copy the contents of the downloaded kbvault folder ![](https://burki169.github.io/kbvault/docs/images/InstallStep11.jpg)
11.  Paste the contents into c:\inetpub\wwwroot ![](https://burki169.github.io/kbvault/docs/images/InstallStep12.jpg)
12.  Edit the App_Config\ConnectionStrings.config file ![](https://burki169.github.io/kbvault/docs/images/connection-strings.PNG)
13.  Locate the section that says <connectionString> and then scroll to the right ![](https://burki169.github.io/kbvault/docs/images/connection-strings-content.PNG)
14.  Find the part that says source=.\sqlexpress; (where .\ represents localhost and sqlexpress represents the SQL database instance name ![](https://burki169.github.io/kbvault/docs/images/InstallStep15.jpg)
15.  To idintify your SQL instance name load services.msc and locate the SQL Server service (in this example the Instance name is DEV) ![](https://burki169.github.io/kbvault/docs/images/InstallStep16.jpg)
16.  Change the source=.\ to match your environment ![](https://burki169.github.io/kbvault/docs/images/InstallStep17.jpg)
17.  In IIS Manager create a new website by right clicking on Sites and choosing Add Website ![](https://burki169.github.io/kbvault/docs/images/InstallStep18.jpg)
18.  Name the website kbvault and point it to the c:\inetpub\wwwroot folder then click OK ![](https://burki169.github.io/kbvault/docs/images/InstallStep19.jpg)
19.  If an application pool wasnt previously created in step 19, then create a new Application Pool named kbvault ![](https://burki169.github.io/kbvault/docs/images/InstallStep20.jpg)
20.  Create a new local user called kbvault, this account will be used as a service account giving the Application Pool access to the kbvault database ![](https://burki169.github.io/kbvault/docs/images/InstallStep21.jpg)
21.  Edit the kbvault Application Pool and choose Custom account.  ![](https://burki169.github.io/kbvault/docs/images/InstallStep22.jpg)
22. Input kbvault as the user name and type the password then click OK.  Recycle IIS by running iisreset from the command prompt ![](https://burki169.github.io/kbvault/docs/images/InstallStep23.jpg)
23.  Using SQL Management Studio Give the user kbvault access to the kbvault SQL database ![](https://burki169.github.io/kbvault/docs/images/InstallStep24.jpg)
24.  Open your browser and type in http://localhost to test ![](https://burki169.github.io/kbvault/docs/images/InstallStep25.jpg)
25.  Go to http://localhost/dashboard and login using admin for the username and admin for the password

26.  You may get an error when trying to search if so edit the kbvault SQL database dbo.Setting table.  In the ArticlePrefix column remove the NULL value.  You can put nothing, but it cant be NULL.
![](https://burki169.github.io/kbvault/docs/images/ModStep1.jpg)

![](https://burki169.github.io/kbvault/docs/images/ModStep2.jpg)
