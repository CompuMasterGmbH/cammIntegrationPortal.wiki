# Impersonation

## Purpose
For a quick and simple website debugging or web application development, you can do that with your local development environment.

## Requirements
1. server group with a server, e.g. localhost:8080
2. server group must be enabled for "Allow user impersonation (never activate on production server groups!)"
3. test user account with "Impersonation user account for development and test" enabled
4. your test and dev website with a web.config like below
5. edit your Visual Studio project settings, register Web 
   1. use IIS Express
   2. set Project URL to fit your server environment, e. g. http://localhost:8080/
   3. confirm questions to change your local IIS Express configuration

## Sample web.config
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
	<appSettings>
		<add key="WebManager.ConnectionString" value="..."/>
		<add key="WebManager.ServerIdentification" value="localhost:8080"/>
		<add key="WebManager.ImpersonationLoginName" value="TestUserImpersonated" />
	</appSettings>
</configuration>
```
