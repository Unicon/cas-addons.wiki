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
<bean id="serviceRegistryConfigFileChangedEvent" class="net.unicon.cas.addons.support.ResourceChangeDetectingEventNotifier">
  <constructor-arg index="0" value="file:/opt/cas/servicesRegistry.conf"/>
</bean>

<bean id="quartzServiceRegistryConfigJob" class="org.springframework.scheduling.quartz.MethodInvokingJobDetailFactoryBean">
  <property name="targetObject" ref="serviceRegistryConfigFileChangedEvent" />
  <property name="targetMethod" value="notifyOfTheResourceChangeEventIfNecessary" />
</bean>

<bean id="triggerQuartzServiceRegistryConfigJob" class="org.springframework.scheduling.quartz.SimpleTriggerBean">
  <property name="jobDetail" ref="quartzServiceRegistryConfigJob" />
  <property name="startDelay" value="5000" />
  <property name="repeatInterval" value="15000" />
</bean>

<bean class="org.springframework.scheduling.quartz.SchedulerFactoryBean">
  <property name="jobDetails">
    <list>
      <ref bean="quartzServiceRegistryConfigJob" />
    </list>
  </property>
  <property name="triggers">
    <list>
      <ref bean="triggerQuartzServiceRegistryConfigJob" />
    </list>
  </property>
</bean>

<bean class="net.unicon.cas.addons.serviceregistry.JsonServiceRegistryResourceChangedEventListener">
  <constructor-arg index="0" ref="servicesManager"/>
</bean>

```