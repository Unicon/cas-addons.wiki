This is the lightweight JSON validation response for service tickets. The successful validation response contains a set of exposed principal attributes and basically looks like this:

```json
{
 "user":"u1",
 "authenticationTime":1341844049419,
 "attributes":
     {"eduPersonAffiliation":"alumni",
      "lastName":"One",
      "firstName":"User"}
}
```

Of course there is a SAML validation response already baked into CAS, but over the years we've noticed a pattern where folks wanted a lightweight response with attributes and resorted to 'hack' success view JSP to do that. With this view, there is no need to do that (should one choose to use it). 

After having declared the cas-addon dependency in your `pom.xml` file, adjust your local CAS overlay with the following changes in cas-servlet.xml:

```xml
<bean id="jsonSucessView" class="net.unicon.cas.addons.response.ServiceValidateSuccessJsonView"/>

<bean id="serviceValidateController" class="org.jasig.cas.web.ServiceValidateController"
       p:validationSpecificationClass="org.jasig.cas.validation.Cas20WithoutProxyingValidationSpecification"
        p:centralAuthenticationService-ref="centralAuthenticationService"
        p:proxyHandler-ref="proxy20Handler"
        p:argumentExtractor-ref="casArgumentExtractor"
        p:successView="jsonSucessView"/>
```

On the client side, if you wish to validate the JSON response through a Java Servlet filter, use the `Cas20ServiceTicketJsonValidationFilter` class which supports all the usual parameters as would normal CAS client validation filters. 