The below configuration represents a sample of how CAS service registry may use MongoDb as the underlying persistence mechanism for services. The configuration requires that a `userid` with read/write access to the database be specified.

The configuration below was tested against www.mongohq.com.

```xml
<mongo:mongo host="${mongodb.host}" port="${mongodb.port}" id="mongo">
    <mongo:options connect-timeout="5000" auto-connect-retry="true" />
</mongo:mongo>
 	
 <mongo:db-factory id="mongoDbFactory"
 		dbname="${cas.service.registry.mongo.db}"
 		mongo-ref="mongo" username="${mongodb.userId}" 
 		password="${mongodb.userPassword}"/>
 					  
 <bean id="mongoTemplate" class="org.springframework.data.mongodb.core.MongoTemplate">
	<constructor-arg name="mongoDbFactory" ref="mongoDbFactory" />
</bean>
    
<bean id="serviceRegistryDao" class="net.unicon.cas.addons.serviceregistry.mongodb.MongoServiceRegistryDao" />
```