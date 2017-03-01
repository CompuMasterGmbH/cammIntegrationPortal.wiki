# Impersonation

## Purpose
For a quick and simple website debugging or web application development, you can do that with your local development environment.

## Requirements
1. server group with a server, e.g. localhost:8080
2. server group must be enabled for "Allow user impersonation (never activate on production server groups!)"
3. test user account with "Impersonation user account for development and test" enabled
4. your test and dev website with a web.config like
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
