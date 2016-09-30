## These are the typical steps to start:
1. Create an empty website project
2. Setup the NuGet packages and select the packages
  * cammWM.WebRootAdminApp
3. Install the database using the DbUpdateTool (from command line)
4. Setup minimal settings in your web.config, review at least [ConnectionString](http://www.connectionstrings.com) and your ServerIdentString (must match the value as defined on database creation)
```xml
	<appSettings>
		<add key="WebManager.ConnectionString" value="SERVER=localhost;DATABASE=camm WebManager"/>
		<add key="WebManager.ServerIdentification" value="localhost"/>
		<!-- ... -->
	</appSettings>
```

## In case of errors, consider setup of these configuration values for quicker test and analysis (not for production servers!)
```xml
	<appSettings>
		<!-- ... -->
		<add key="WebManager.NotifyOnApplicationExceptions" value="0"/>
	</appSettings>
	<system.web>
		<compilation defaultLanguage="vb" debug="true"></compilation>
		<customErrors mode="On" />  
	</system.web>
```
