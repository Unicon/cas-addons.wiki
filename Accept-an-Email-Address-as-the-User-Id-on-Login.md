To allow the CAS login to accept an email address in the form of `name@domain.xyz` from authenticating users and subsequently, transform it back to the actual principal id using only the userid section of the email address (i.e. `name`), use an instance of the `EmailAddressToPrincipalNameTransformer` with your authentication handler.

**Note:** Your authentication handler must be in the object hierarchy of `AbstractUsernamePasswordAuthenticationHandler`.

Example: 

```xml
<bean class="org.jasig.cas.authentication.handler.support.SimpleTestUsernamePasswordAuthenticationHandler" >
   <property name="principalNameTransformer">
      <bean class="net.unicon.cas.addons.authentication.handler.EmailAddressToPrincipalNameTransformer" >
   </property>
</bean>
```


