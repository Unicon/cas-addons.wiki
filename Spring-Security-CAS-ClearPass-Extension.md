Since version `1.1` of cas-addons there is a [Spring Security CAS ClearPass Extension](https://github.com/Unicon/cas-addons/blob/master/src/main/java/net/unicon/cas/addons/client/springsecurity/ClearpassRetrievingCasAuthenticationProvider.java) to easily retrieve the principal's password.

##Overview
Once you have:

1. Properly configured [CAS server clearpass machinery](https://wiki.jasig.org/display/CASUM/ClearPass)
2. Spring Security client side standard CAS with proxy tickets config 
3. A tiny bit of this ClearPass config (basically it's just a `CasAuthenticationProvider` bean replacement)

...then retrieving a password (after a successful CAS authentication of course) is just a matter of obtaining `UserDetails` instance from `SecurityContext` and calling `UserDetails#getPassword`.

##Configuration

```xml
<!-- Note the 'erase-credentials' property set to false. This tells Spring Security
     to preserve the password retrieved from CAS' clearPass endpoint -->
<authentication-manager alias="authManager" erase-credentials="false">
	<authentication-provider ref="casAuthProvider" />
</authentication-manager>

<b:bean id="casAuthProvider"
class="net.unicon.cas.addons.client.springsecurity.ClearpassRetrievingCasAuthenticationProvider"
   p:clearPassEndpointUrl="${clearpass.endpoint.url}"
```	

[Here is a sample app demonstrating this feature.](https://github.com/Unicon/iam-labs/tree/master/cas-spring-security-clearpass)
