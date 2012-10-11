```xml
<mongo:mongo host="${mongodb.host}" port="${mongodb.port}" id="mongo">
    <mongo:options connect-timeout="5000" auto-connect-retry="true" />
</mongo:mongo>
 	
 <mongo:db-factory id="mongoDbFactory"
 		dbname="${cas.service.registry.mongo.db:CasMongoServiceRegistry"
 		mongo-ref="mongo" username="${mongodb.userId}" 
 		password="${mongodb.userPassword}"/>
 					  
 <bean id="mongoTemplate" class="org.springframework.data.mongodb.core.MongoTemplate">
	<constructor-arg name="mongoDbFactory" ref="mongoDbFactory" />
</bean>
    
<bean id="serviceRegistryDao" class="net.unicon.cas.addons.serviceregistry.mongodb.MongoServiceRegistryDao" />
```