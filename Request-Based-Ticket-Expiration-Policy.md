Since `1.9`, there is now the ability to define ticket expiration policies that may dynamically and conditionally be selected based on various attributes of the incoming request, such as the remote IP address and more.

## Configuration
Adjust the `ticketExpirationPolicies.xml` file to match the following:

```xml
<bean id="grantingTicketExpirationPolicy" class="net.unicon.cas.addons.ticket.expiration.CompositeTicketGrantingTicketExpirationPolicy"
          p:defaultExpirationPolicy-ref="defaultGrantingTicketExpirationPolicy"
          c:evaluators-ref="mapOfEvaluators" />

    <util:map id="mapOfEvaluators">
      <entry key-ref="ipAddressEvaluator">
        <ref bean="anotherGrantingTicketExpirationPolicy" />
      </entry>
    </util:map>

    <bean id="ipAddressEvaluator" class="net.unicon.cas.addons.ticket.expiration.IpAddressBasedExpirationPolicyEvaluator" 
           c:ipPattern="192\."/>

    <bean id="anotherGrantingTicketExpirationPolicy" class="org.jasig.cas.ticket.support.TicketGrantingTicketExpirationPolicy"
          p:maxTimeToLiveInSeconds="15000"
          p:timeToKillInSeconds="6200"/>

    <!-- Provides both idle and hard timeouts, for instance 2 hour sliding window with an 8 hour max lifetime -->
    <bean id="defaultGrantingTicketExpirationPolicy" class="org.jasig.cas.ticket.support.TicketGrantingTicketExpirationPolicy"
          p:maxTimeToLiveInSeconds="${tgt.maxTimeToLiveInSeconds:28800}"
          p:timeToKillInSeconds="${tgt.timeToKillInSeconds:7200}"/>
```

## Available functionality

### `IpAddressBasedExpirationPolicyEvaluator`

### Write your own