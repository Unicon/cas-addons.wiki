Version `1.9` introduces the facility to record statistics for different CAS events in [Redis server](http://redis.io/) as simple atomic counters values with keys containing dates in `yyyy-MM-dd` format. Currently 2 CAS events are captures and recorded in Redis with daily stat keys - namely `CasSsoSessionEstablishedEvent` with corresponding `cas:sso-sessions-established:{yyyy-MM-dd}` Redis counter key and `CasSsoServiceTicketValidatedEvent` with corresponding `cas:st-validated:{yyyy-MM-dd}` Redis counter key.

In order for this facility to work, one would need to install and start a Redis server.

### Configuration

* Expose CAS events

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:cas="http://unicon.net/schema/cas"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
       http://unicon.net/schema/cas http://unicon.net/schema/cas/cas-addons.xsd">

    <aop:aspectj-autoproxy/>

    <cas:default-authentication-support/>

    <cas:default-events-publisher/>

</beans>
```

* Configure Redis connection factory and corresponding Redis recording event listeners

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"              
       xmlns:cas="http://unicon.net/schema/cas"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd       
       http://unicon.net/schema/cas http://unicon.net/schema/cas/cas-addons.xsd">

    <bean id="jedisConnectionFactory" class="org.springframework.data.redis.connection.jedis.JedisConnectionFactory"/>

    <cas:events-redis-recorder event-type="sso-session-established" redis-connection-factory="jedisConnectionFactory"/>

    <cas:events-redis-recorder event-type="service-ticket-validated" redis-connection-factory="jedisConnectionFactory"/>

</beans>
```