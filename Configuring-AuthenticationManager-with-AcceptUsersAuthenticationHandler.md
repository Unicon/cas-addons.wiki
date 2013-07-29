To configure an `AuthenticationManager` with all the default components and `AcceptUsersAuthenticationHandler` use the following configuration element:

```xml
<cas:authentication-manager-with-accept-users-handler>
        <cas:user name="user1" password="pass1"/>
        <cas:user name="user2" password="pass2"/>
</cas:authentication-manager-with-accept-users-handler>
```