This is an authentication handler implementation that uses Stormpath to validate the login sequence. Presently, the authentication handler uses basic authentication through REST calls to the Stormpath account store on the cloud. 

Example:
```xml
<bean class="net.unicon.cas.addons.authentication.handler.StormpathBasicAuthenticationHandler">
   <constructor-arg name="stormpathAccessId" value="<replace-with-yours>" />
   <constructor-arg name="stormpathSecretKey" value="<replace-with-yours>" />
   <constructor-arg name="applicationId" value="<replace-with-yours>" />
</bean>
```