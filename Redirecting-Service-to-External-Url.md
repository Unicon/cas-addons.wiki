In certain use cases, it is desirable to intercept an authentication request from a given application/service and redirect the flow to an external url. This may be survey application, agreeing to the terms of a privacy policy, etc such that once the task is done, the client would be redirected back to CAS and is able to resume authentication.

As of `1.9`, there now exists a `ServiceRedirectionAction` that is able to make decisions about whether or not a service redirect/interrupt is needed. The component is also able to remember the decision made for future requests such that once returned, the client would be able to resume and not be redirected again to the external url.

## Configuration

* Add the bean to your `cas-servlet.xml` file:
```xml
  <bean id="serviceRedirectionCheck" class="net.unicon.cas.addons.web.flow.ServiceRedirectionAction"
      c:servicesManager-ref="servicesManager">
      <property name="redirectionAdvisor">
        <bean class="net.unicon.cas.addons.web.flow.InMemoryServiceRedirectionByClientIpAddressAdvisor" />
      </property>
  </bean>
```

* Modify your JSON service registry configuration file to add the new redirect url:

```json
{
  "services" : [ {
    "id" : 1,
    "description" : "Test Http/Https Services",
    "serviceId" : "^(https?)://.*",
    "name" : "Http/Https Services",
    "extraAttributes" : {
      "redirectToUrl": "http://www.yahoo.com"
    }
  }]
}
```