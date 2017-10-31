### Connection strings are moved to ConnectionStrings.config under App_Config folder, 

In that file you can update the connection string with your own database configuration. 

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