This an authentication handler implementation that uses Stormpath to validate the login sequence. Precently, the authentication handler uses basic authentication through REST calls to the Stormpath account store on the cloud. 

Example:
```xml
<bean class="net.unicon.cas.addons.authentication.handler.StormpathBasicAuthenticationHandler">
   <constructor name="stormpathAccessId" value="<replace-with-yours>" />
   <constructor name="stormpathSecretKey" value="<replace-with-yours>" />
   <constructor name="applicationId" value="<replace-with-yours>" />
</bean>
```