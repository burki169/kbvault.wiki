## Basic Installation

* Extract a copy of the downloaded files
* Create a website in IIS
* Copy (or upload) the extracted files to the root folder of you newly created IIS website
* Create a MSSQL database called "kbvault"
* Run scripts under /KBvault.Web/Install folder against the new database
* Modify the Web.config file [[How To Edit The Web.config File]]
* Make sure your application pool identity have write access to folders Lucene,BackupArchives,logs and Uploads
* Open a browser and point it twords your website/Dashboard
* Login using admin for both the username and password fields
* Configure your ShareThis public key with System Settings (optional)
* Configure your disqus site name within System Settings (optional)
* Create categories and add some articles to get started.
* For rebuilding indexes you may need to enable/install [Web Sockets](https://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-websocket-protocol-support)
* If you are behind a firewall or using a service like cloudflare rebuild indexes might not operate correctly.
* Have fun :) and give feedback

* If you are still having problems with installation please review the [detailed installation] secion