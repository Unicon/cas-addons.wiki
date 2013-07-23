`StubPersonAttributeDao` itself is not able to uniquely be identified since it lacks the ability to dynamically populate the attribute map with the user name. This creates a problem, if one wants to merge a set of always-static attributes with some that are retrieved from LDAP or JDBC for instance. The final merge would fail, since the map would contain two distinct sets of attributes; one for the resolved principal with a unique username (out of LDAP for instance), and one that is static and stubbed with no username. The logic would not be able to correctly merge the two.

As of `1.7`, there exists a `NamedStubPersonAttributeDao` that is able to dynamically populate the backing map with the received username attribute value. This is specifically useful if an adopter wishes to merge static attribute values from a DAO with one that is able to dynamically resolve attributes from an LDAP or JDBC source. 

## Example Configuration

###`NamedStubPersonAttributeDao`
```
<bean id="attributeRepositoryStatic" classss="net.unicon.cas.addons.persondir.NamedStubPersonAttributeDao"
       p:backingMap-ref="attrRepoBackingMap" />

<util:map id="attrRepoBackingMap">
     <entry key="location" value="NoPlaceLikeHome" />
     <entry key="flag" value="student" />
</util:map>
```
### Merging DAOs
```
<bean id="attributeRepository" class="org.jasig.services.persondir.support.MergingPersonAttributeDaoImpl">
    <property name="personAttributeDaos">
            <list>
                  <ref bean="attributeRepositoryStatic" />  
                  <ref bean="..." />
            </list>
    </property>
</bean>
```