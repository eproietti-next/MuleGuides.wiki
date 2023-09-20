### mule2-deploy

# Deploy to CloudHub 2.0 with Mule Maven Plugin

This guide, is designed for deploying applications to CloudHub 2.0 through the **Connected Apps**. In order to use the *Mule Maven Plugin* and deploy, some **requirements** must be met:

 - The Mule Maven Plugin (version 3.8.6 or more) is added to your project. 
 - The application is already published in Exchange 
 - The Mule Maven Facade API (v3) is added as a repository in the distribution management section of your project’s POM file.

In the course of this guide we will see how to implement these requirements.

## Adding Mule Maven Plugin to your project

Before you can perform any operations, you must add the Mule Maven plugin to your project.
To add the Mule Maven plugin, you need to add its maven dependency to the project's pom.xml:

In order to deploy you asset to exchange, you need only a few parameters:

```xml
<plugin>
  <groupId>org.mule.tools.maven</groupId>
  <artifactId>mule-maven-plugin</artifactId>
  <version>3.7.1</version>
  <extensions>true</extensions>
</plugin>
```
You also need to configure the plug-in repository:

```xml
<pluginRepositories>
  <pluginRepository>
    <id>mule-public</id>
    <url>https://repository.mulesoft.org/nexus/content/repositories/releases</url>
  </pluginRepository>
</pluginRepositories>
```

## Create a Connected App

The Connected Apps feature enables you to integrate external applications with Anypoint Platform by providing access to those applications without sharing your user credentials. For our deployment we need to create a Connected App.

Go to Anypoint Platform, in the Access Management navigation menu, click Connected Apps:

1. Click Create App.
2. Give a name to your App and in the Type field, select App acts on its own behalf (client credentials).
3. Add the following Scopes to your App: *Create Applications, Delete Applications, Manage Application Data, Read Applications, View Environments, View Organization, Exchange Creator, Exchange Administrator and Exchange Contributor*.
4. Review the configurations and save your App.



![](https://i.ibb.co/yBzS4CB/Screenshot-2023-09-19-at-16-22-52.png)


## Publish an Asset to Exchange Using Maven

If you are trying to publish an Asset to Exchange using Maven you have to:
- Include the required plugin `org.mule.tools.maven.mule-maven-plugin` in your POM file.
-  Do not include the plugin `org.apache.maven.plugins.maven-deploy-plugin` in your POM file or settings file, because it is not compatible with the required plugin.

The following example shows how to publish a Mule 4 asset such as an application, example, or template.

 1. In your project’s POM file, set  `groupId`  to your organization ID:
        
         ...
         <groupId>ORGANIZATION_ID</groupId>
         ...

2. It's important to import exchange-v3 repository to our project: 
	

		<repository>
		   <id>anypoint-exchange-v3</id>
		   <name>Anypoint Exchange</name>
		   <url>https://maven.eu1.anypoint.mulesoft.com/api/v3/organizations/${project.groupId}/maven</url>
		   <layout>default</layout>
		</repository>

3. We need to add the Maven Facade v3 (use your organization Id in the url). 
**IMPORTANT:** We need to use the same `<id>`  as the exchange v3 repository!

		    ...
		    <distributionManagement>  
			    <repository> 
				    <id>anypoint-exchange-v3</id> 
				    <name>Corporate Repository</name>  
				    <url>https://maven.eu1.anypoint.mulesoft.com/api/v3/organizations/ORGANIZATION_ID/maven</url>  <layout>default</layout> 
			    </repository> 
		    </distributionManagement> 
		    ...

4. To be able to publish an asset to Exchange we need to update our .m2/settings.xml file:
	

	   <settings>
	    <servers>
	      <server>
		     <id>anypoint-exchange-v3</id>
		     <username>~~~Client~~~</username>
		     <password>{connected-app-client-id}~?~{connected-app-client-secret}</password>
		  </server>
	      <server>
		     <id>LAB-CH2-Deployment</id>
		     <username>~~~Client~~~</username>
		     <password>{connected-app-client-id}~?~{connected-app-client-secret}</password>
	      </server>
	    </servers>
           </settings>
		
	As we can see in this example, we need two servers: 
	1. **anypoint-exchange-v3** is needed to publish the asset to exchgange 
	2.  **LAB-CH2-Deployment** is our Connected App that we need to make the deployment to CloudHub 2.0. 

As you can see, only the **id** is different, we are using clientId and clientSecret from our connected App.

5. Last step to publish our asset is by cmd! We need to open our project folder and digit the command:
	

	    mvn clean deploy
	
	This will publish the asset to exchange and after this last step, we are almost ready to deploy our applicatio to CloudHub 2.0


## Deploy to CloudHub 2.0

Before we can deploy our application to cloudhub 2.0 there are a few more steps to complete!
We need to update our Maven Plugin with the **cloudhub2Deployment** section:

    <plugin>
        <groupId>org.mule.tools.maven</groupId>
        <artifactId>mule-maven-plugin</artifactId>
        <version>3.8.6</version>
        <extensions>true</extensions>
	    <configuration>
        <classifier>mule-application</classifier>
            <cloudhub2Deployment>
                <uri>https://eu1.anypoint.mulesoft.com</uri>
                <provider>MC</provider>
                <businessGroupId>${business.groupId}</businessGroupId>
                <environment>${cloudhub.environment}</environment>
                <target>${cloudhub.target}</target>
                <muleVersion>${runtine.version}</muleVersion>
                <server>${maven.server}</server>
                <applicationName>${cloudhub.appname}</applicationName>
                <replicas>${cloudhub.replicas}</replicas>
                <vCores>${cloudhub.vcores}</vCores>
                <connectedAppClientId>${connectedapp.clientid}</connectedAppClientId>
                <connectedAppClientSecret>${connectedapp.clientsecret}</connectedAppClientSecret> 
                <connectedAppGrantType>client_credentials</connectedAppGrantType>
                    <deploymentSettings>
                        <lastMileSecurity>true</lastMileSecurity>
                        <forwardSslSession>false</forwardSslSession>
                    </deploymentSettings>
                    <properties>
                    <mule.env>${mule.env}</mule.env>
                        <anypoint.platform.base_uri>${anypoint.platform.base_uri}</anypoint.platform.base_uri>
                        <anypoint.platform.client_id>${anypoint.platform.client_id}</anypoint.platform.client_id>
                        <anypoint.platform.client_secret>${anypoint.platform.client_secret}</anypoint.platform.client_secret>
                        <anypoint.platform.analytics_base_uri>${anypoint.platform.analytics_base_uri>}</anypoint.platform.analytics_base_uri>
                    </properties>
                    <integrations>
                        <services>
                            <objectStoreV2>
                            <enabled>true</enabled>
                            </objectStoreV2>
                        </services>
                    </integrations>
	     </cloudhub2Deployment>
	  </configuration>
    </plugin>

With this example we can see how the plugin configuration should look like in our pom.xml, for more informations about the plug-in we suggest to take a look at the official [Documentation](https://docs.mulesoft.com/mule-runtime/4.4/deploy-to-cloudhub-2). 

*  Target: Defines the regions and if it is private space or shared space, [Regions and DNS records](https://docs.mulesoft.com/cloudhub-2/ch2-architecture#regions-and-dns-records)


**IMPORTANT:** If you want to deploy to a specific Business Unit, you have to change `<businessGroupId>${groupId}</businessGroupId>` and insert in the tags, the group Id of the Business Unit you want to deploy to!

### Maven Deployment Commands

After we configured our Mule Maven Plugin and after we published our asset to exchange, we can finally deploy our application to CloudHub 2.0!
To do so, we open the cmd in our project directory and we digit this command:

    mvn clean deploy -DmuleDeploy

**IMPORTANT:**  If we used some placeholders in our plug-in configuration we will have to add the values in our cmd command! For example if we have to specify the ${groupId}:

 
	   mvn clean deploy -DmuleDeploy -Dbusiness.groupid={business-group-id} -Dcloudhub.environment={business-group-environment} -Dtarget={target} -Druntime.version={mule-version} -Dmaven.server={maven-server} -Dcloudhub.appName={app-name} -Dcloudhub.replicas=1 -Dcloudhub.vcores=0.1 -Dconnectedapp.clientid{connected-app-clientid} -Dconnectedapp.clientsecret={connected-app-client-secret} -Dmule.env={mule-env} -Danypoint.platform.base_uri={base-uri} -Danypoint.platform.client_id={client-id} -D anypoint.platform.client_secret={client-secret} -Danypoint.platform.analytics_base_uri={analytics-base-uri}


After this last step, our application should be correctly deployed to CloudHub 2.0!


