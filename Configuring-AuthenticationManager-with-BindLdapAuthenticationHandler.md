To configure an `AuthenticationManager` with all the default components and `BindLdapAuthenticationHandler` use the following configuration element:

```xml
<cas:authentication-manager-with-bind-ldap-handler
                                          user-dn="user"
                                          password="pass"
                                          urls="ldaps://ldap1, ldaps://ldap2"
                                          filter="sAMAccountName=%u"
                                          search-base="OU=users"
                                          is-pooled="false"
                                          ignore-partial-result-exception="true">

        <cas:ldap-properties>
            <cas:ldap-prop key="com.sun.jndi.ldap.connect.timeout" value="3000"/>
            <cas:ldap-prop key="com.sun.jndi.ldap.read.timeout" value="3000"/>
            <cas:ldap-prop key="java.naming.security.authentication" value="simple"/>
            <cas:ldap-prop key="java.naming.referral" value="follow"/>
        </cas:ldap-properties>

    </cas:authentication-manager-with-bind-ldap-handler>
```