Turning off the `casAuthenticationFilter` of the ClearPass configuration alone is not sufficient to disable clearPass from directly rendering credentials on the page. It is still possible for ClearPass to render credentials on the page using the following URL:

https://sso.server.edu/cas/login?service=https://sso.server.edu/cas/clearPass 

This is seemingly due to the fact that the Java CAS client and specifically its proxy-enabled validation filter allows for an empty proxy chain that is constructed by the above URL. Until the next CAS client release, an implementation of the `Cas20ProxyTicketValidator` is provided here that disables the use of empty proxy chains.

[This custom validator](https://github.com/Unicon/cas-addons/blob/master/src/main/java/net/unicon/cas/addons/client/validation/ClearPassProxyTicketValidator.java) class will disable clearPass to not render credentials on the page directly, unless you have set the `acceptAnyProxy` option to `true`. (This should only be true for testing. In a live environment, you should define your proxy chain and turn this option off) Once you have set this option to false, the only way you can actually use clearPass is through proxy authentication and obtaining a PGT. 

##Configuration
Adjust the `casValidationFilter` in your `clearpass-configuration.xml` as such:

```xml
<bean id="casValidationFilter" class="org.jasig.cas.client.validation.Cas20ProxyReceivingTicketValidationFilter">
    <property name="serverName" value="${server.name}"/>
    <property name="exceptionOnValidationFailure" value="false"/>
    <property name="useSession" value="true"/>
    <property name="ticketValidator">
      <bean class="net.unicon.cas.addons.client.validation.ClearPassProxyTicketValidator">
        <constructor-arg index="0" value="${server.prefix}" />
        <property name="acceptAnyProxy" value="true" /> <!-- Should ultimately be set to false  -->
      </bean>
    </property>
</bean>
```