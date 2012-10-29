Since version `1.0.2` of cas-addons, there is an implementation of CAS' `PasswordEncoder` interface which exhibits stronger cryptography properties by offering the opportunity to configure `salt` for hashing, a number of `hashing iterations` as well as one of the following MessageDigest hashing algorithms:

* `MD2`	
* `MD5`	
* `SHA-1`
* `SHA-256`
* `SHA-384`
* `SHA-512`

This implemetatation delegates to Apache Shiro's `HashService` API. If there are no options are provided at this encoder's bean configuration time, the default values from [DefaultHashService](http://shiro.apache.org/static/current/apidocs/org/apache/shiro/crypto/hash/DefaultHashService.html) are used.

### Configure with default values

```xml
<bean id="passwordEncoder" class="net.unicon.cas.addons.authentication.handler.ShiroHashServicePasswordEncoder" 
      init-method="init"/>      
```

### Configure with all the exposed configuration values

```xml
<bean id="passwordEncoder" class="net.unicon.cas.addons.authentication.handler.ShiroHashServicePasswordEncoder" 
      init-method="init"
      p:digestAlgorithmName="SHA-1"
      p:salt="mySuperSaltString"
      p:hashIterations="100"/>
```
    