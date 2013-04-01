Since version `1.3` of cas-addons there is a custom Spring beans XML configuration namespace for key cas-addons beans as well as some core CAS beans. Having such a namespace should greatly reduce a copy/paste generic bean boilerplate and add more intention revealing shape to the application context config when working with custom war overlays of CAS server software. Another advantage for this custom namespace schema is a wonderful support of modern IDEs for XML schemas and code/XML auto-completion. 

## Namespace declaration

Just declare the `http://unicon.net/schema/cas` namespace in the XML header of Spring's application context file where elements of this namespace will be used:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:cas="http://unicon.net/schema/cas" xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://unicon.net/schema/cas
                           http://unicon.net/schema/cas/cas-addons-1.3.xsd">

...

</beans>
```

## Available elements

### JSON Services Registry

```xml
<cas:json-services-registry/>
```

Note that the default location of a configuration file containing JSON blocks for registered services is `/etc/cas/registeredServices.conf`. If more explicit configuration of this file's location is desired, use this form:

```xml
<cas:json-services-registry config-file="file:/some/other/path/servicesRegistry.conf"/>
```

This is equivalent of the following standard Spring bean declaration:

```xml
<bean id="serviceRegistryDao" class="net.unicon.cas.addons.serviceregistry.JsonServiceRegistryDao" 
                              init-method="loadServices">
        <constructor-arg index="0" value="file:/some/other/path/servicesRegistry.conf"/>
</bean>
```

### Resource Change Detector

```xml
<cas:resource-change-detector id="registeredServicesChangeDetector" watched-resource="file:/etc/cas/servicesRegistry.conf"/>
```

This is equivalent of the following standard Spring bean declaration:

```xml
<bean id="registeredServicesChangeDetector"
          class="net.unicon.cas.addons.support.ResourceChangeDetectingEventNotifier"
          c:watchedResource="file:/etc/cas/servicesRegistry.conf"/>
```

### Default Authentication Support

```xml
<cas:default-authentication-support/>
```

This is equivalent of the following standard Spring bean declaration:
```xml
<bean id="authenticationSupport" class="net.unicon.cas.addons.authentication.internal.DefaultAuthenticationSupport"
             c:ticketRegistry-ref="ticketRegistry"/>
```
