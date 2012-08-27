* Create JSON configuration file `servicesRegistry.conf` and put it in `/opt/cas`. Example services definitions:
```json
{
    "services":[
        {
            "id":1,
            "serviceId":"https://www.google.com/**",
            "name":"GOOGLE",
            "description":"Test service with ant-style pattern matching",
            "theme":"my_example_theme",
            "allowedToProxy":true,
            "enabled":true,
            "ssoEnabled":true,
            "anonymousAccess":false,
            "evaluationOrder":1
        },

        {
            "id":2,
            "serviceId":"https://yahoo.com",
            "name":"YAHOO",
            "description":"Test service with exact match on its serviceId and optional extra attributes",
            "extraAttributes":{
                "someCustomAttribute":"Custom attribute value"
            },
            "evaluationOrder":2
        },

        {
            "id":3,
            "serviceId":"^(https?|imaps?)://.*",
            "name":"HTTPS or IMAPS",
            "description":"Test service with regex-style pattern matching of any service either via HTTPS or IMAPS",
            "evaluationOrder":3
        }
    ]
}
```

* Define `serviceRegistryDao` bean in `deployerConfigContext`:
```xml
<bean id="serviceRegistryDao" class="net.unicon.cas.addons.serviceregistry.JsonServiceRegistryDao" 
          init-method="load">
          <constructor-arg index="0" value="file:/opt/cas/servicesRegistry.conf"/>
</bean>
```

* (Optional) To add change notification support:
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:c="http://www.springframework.org/schema/c"
       xmlns:task="http://www.springframework.org/schema/task"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://www.springframework.org/schema/task
                           http://www.springframework.org/schema/task/spring-task.xsd">


    <bean id="serviceRegistryConfigFileChangedEventNotifier"
          class="net.unicon.cas.addons.support.ResourceChangeDetectingEventNotifier">
          <constructor-arg index="0" value="file:/opt/cas/servicesRegistry.conf"/>
    </bean>

    <bean class="net.unicon.cas.addons.serviceregistry.JsonServiceRegistryResourceChangedEventListener">
          <constructor-arg index="0" ref="servicesManager"/>
          <constructor-arg index="1" value="file:/opt/cas/servicesRegistry.conf"/>
    </bean>

    <task:scheduler id="springScheduler" pool-size="3"/>
    <task:scheduled-tasks scheduler="springScheduler">
        <task:scheduled ref="serviceRegistryConfigFileChangedEventNotifier" method="notifyOfTheResourceChangeEventIfNecessary" fixed-delay="5000"/>
    </task:scheduled-tasks>
```