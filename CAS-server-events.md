Since version `1.1` of cas-addons there is an AOP component that intercepts significant CAS server runtime actions and publishes them as Spring's typed `ApplicationEvent`s containing particular event's context data to a Spring's ApplicationContext where a CAS server is deployed. This opens up a possibility to register Spring's `ApplicationListener`s for event(s) of interest and proceed with custom computation(s) based on those events.

## CAS actions intercepted and turned into events

Currently the following CAS actions are intercepted:

* Establishing of an SSO session - by means of `CentralAuthenticationService#createTicketGrantingTicket` API execution
* Destruction of an SSO session - by means of `CentralAuthenticationService#destroyTicketGrantingTicket` API execution
* Generation of a Service Ticket - by means of `CentralAuthenticationService#grantServiceTicket` API execution
* Validation of a Service Ticket - by means of `CentralAuthenticationService#validateServiceTicket` API execution

These actions are turned into the following Spring `ApplicationEvent`s:

* [1](https://github.com/Unicon/cas-addons/blob/master/src/main/java/net/unicon/cas/addons/info/events/CasSsoSessionEstablishedEvent.java) 