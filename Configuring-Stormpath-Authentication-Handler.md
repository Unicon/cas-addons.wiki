Stormpath is a cloud-based access and identity management provider. It offers premium as well as free authentication and access control for any application. After setting up Stormpath administrative account, obtaining Stormpath accessID and secretKey and setting up one or more `Applications` and `Accounts` representing users, then the configuration option is available to use Stormpath as a primary authentication source that CAS server could use to authenticate users via a simple to configure, cas-addons provided AuthenticationHandler. To configure Strormpath accounts and obtain API keys, refer to the [Documentation](http://www.stormpath.com/docs)

### Configuration

```xml
<!-- Authenticate against Stormpath cloud API -->
<bean class="net.unicon.cas.addons.authentication.handler.StormpathAuthenticationHandler"
	c:stormpathAccessId="${stormpath.apiKey.id}"
	c:stormpathSecretKey="${stormpath.apiKey.secret}"
	c:applicationId="${stormpath.application.id}"/>
```