To configure an `AuthenticationManager` with all the default components and `AcceptUsersAuthenticationHandler` use the following configuration element:

```xml
<cas:authentication-manager-with-accept-users-handler>
        <cas:user name="user1" password="pass1"/>
        <cas:user name="user2" password="pass2"/>
</cas:authentication-manager-with-accept-users-handler>
```

### In version 1.10 

version `1.10` introduces an ability to inject an attribute repository bean reference into an internally created `UsernamePasswordCredentialsToPrincipalResolver` by using a new optional `attribute-repository-for-principal-resolver` attribute like so:

```xml
<cas:authentication-manager-with-accept-users-handler attribute-repository-for-principal-resolver="attributeRepository">
        <cas:user name="u1" password="p1"/>
    </cas:authentication-manager-with-accept-users-handler>
```