### Look for this section a few lines from the top of the web.config file:

`<connectionStrings>`
`<add name="KbVaultEntities" connectionString="metadata=res:///KBVaultEntityModel.csdl|res:///KBVaultEntityModel.ssdl|res://*/KBVaultEntityModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=.\sqlexpress;initial catalog=kbvault;integrated security=True;multipleactiveresultsets=True;application name=EntityFramework&quot;" providerName="System.Data.EntityClient" />`
`</connectionStrings>`

**CHANGE THIS BIT:**

`data source=.\sqlexpress`

Where as the . represents 'localhost' and \sqlexpress represents the database instance 

EXAMPLE:

`data source=servername\databaseinstance`

CHANGE THIS BIT (optional):

`initial catalog=kbvault`

Where as kbvault represents the database name 

EXAMPLE:

`initial catalog=databasename`