*IIS 7.0 - HTTP 403 Error *

_HTTP Error 403.14 - Forbidden_
_The Web server is configured to not list the contents of this directory_

If you get this error on your KbVault installation and you are using IIS 7.0 then you can download and install hotfix released by [Microsoft](http://support.microsoft.com/kb/980368)

Once you apply the hotfix and restarted site, the MVC site worked properly.
----

*SEARCH BUG:*

*Fixed with the release 0.45*

+*THE PROBLEM*+

If you perform a search and get the error "Object reference not set to and instance of an object." then your Article Prefix hasn't been set under Settings. 

![](https://2b-proje-evi.github.io/kbvault/docs/images/SearchError.jpg)

+*THE FIX:*+

 You can either edit the dbo.Settings table and remove the NULL value, or use the Dashboard and change the Article Prefix to anything but a blank entry.

* Locate and edit the *dbo.settings* table
![](https://2b-proje-evi.github.io/kbvault/docs/images/ModStep1.jpg)

* Change *NULL* value to anything, even leaving it blank
![](https://2b-proje-evi.github.io/kbvault/docs/images/ModStep2.jpg)
