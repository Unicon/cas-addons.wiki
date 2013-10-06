There are uses cases where, conditionally, the cas server may have to display and render login pages other than the default view. In such a scenario, the per-service theming feature of CAS is generally not sufficient, in the sense that the adopter would want to drastically alter the structure of a given page for various types of members. An example use case may be that the CAS server may be intended for different types of users where presentation of the login page is drastically different for each. This difference could be text, images, and additional HTML elements, such that it would better require an entirely different page. 

Example types of users would be staff, faculty, etc and specially when these users are geographically dispersed. A staff member from UK for instance would want to see a very different page, than a student from Poland. Implementations should allow the CAS server to route the login view to other JSPs other than the default. 

Since version `1.9` there's a facility in cas-addons that is able to dynamically decide on the login view to be presented, based on a particular `view` url parameter. The value of this parameter may be mapped internally to a given view. If no matches are found, the default cas login view is used.

## Configuration
* Declare the bean:

```xml
<bean id="casLoginViewSelector" class="net.unicon.cas.addons.response.view.RequestPararameterCasLoginViewSelector" 
  p:viewMappings="mappings" />

<util:map id="mappings">
  <entry key="staff" value="casViewForStaff"/>
  <entry key="faculty" value="casViewForFaculty"/>
</util>
```

Each view state needs to be separately mapped and constructed in the CAS configuration, much like the default `casLoginView`.

* Adjust the login webflow:

```xml
<view-state id="viewLoginForm" view="${casLoginViewSelector.selectLoginView(flowRequestContext)}" ...>
  ...
</view>
```

## Custom Selectors
If you wish to design your own selector that routes the login form based on other methods, simply implement the `CasLoginViewSelector` interface in your Java class and reconfigure the bean appropriately. Extensions should have access to the `RequestContext` of the webflow to make decisions.