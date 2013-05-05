[Yubico](http://www.yubico.com/) is a cloud-based service that enables strong, easy-to-use and affordable two-factor authentication with one-time passwords through their flagship product, [YubiKey](http://www.yubico.com/products/yubikey-hardware/yubikey/). Once Yubico clientId and secretKey are obtained, then the configuration option is available to use Yubikey devices as a primary authentication source that CAS server could use to authenticate users via a simple to configure, cas-addons provided `AuthenticationHandler`. To configure YubiKey accounts and obtain API keys, refer to the [Documentation](https://upgrade.yubico.com/getapikey/)

## Configuration
There is a `YubiKeyAuthenticationHandler` that may be configures as such:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:cas="http://unicon.net/schema/cas"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://unicon.net/schema/cas 
                           http://unicon.net/schema/cas/cas-addons.xsd">

   <bean class="net.unicon.cas.addons.authentication.strong.yubikey.YubiKeyAuthenticationHandler"
	c:clientId="${stormpath.apiKey.id}"
	c:secretKey="${stormpath.apiKey.secret}"/>

</beans>
```
