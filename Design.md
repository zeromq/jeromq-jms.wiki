The JMS API is implemented by classes within the packages starting at “org.zeromq.jms”, were generic JSM “Destination” based class implement both queue and topic interfaces. Also, not all methods have been implemented. Un-implemented functionality will throw the  “java.lang.UnsupportedOperationException” exceptions. Core to the JMS Wrapper is the Gateway interface and Gateway Factory. Implementations of the Gateway interface encapsulate the functionality used by the ZERO MQ JSM Provider and Consumers. Within the current version there are 2 implementation which sub-class from and all-encompassing abstract Gateway implementation. They are the “Fire and Forget” and the “Positive Acknowledgment and Re-transmission” protocols.

Each gateway has 1 or more ZMQ addresses. Each address will instantiates SocketSession which is a contain contains a single ZMQ socket (single threaded as per ZMQ requirements). Each sockets can listen to incoming and outgoing messages. Each incoming messages is converted to an event, which is then processed by the gateway and may end up on the income gateway queue as a JMS messages. Not all events are JMS messages ACK events will be consumed during processing. Like wise outgoing JMS based events are put onto the gateway outgoing queue and sent hopefully will be consumed by one of the socket sessions. 

A gateway is based from the meta data of the JMS destination (queue or topic), which is defined as a URI.

```
	jms:queue:latTestOutQueue?gateway=par&socket.type=DEALER&socket.bind=true&socket.addr=inproc://lat_test2&redelivery.retry=3
```


The URI always start with “jms” then “queue or topic” to determine the type of JMS destination. The next value is the name of the destination for lookup, etc…, then zero or more parameters to tailor the gateway. A general rule of thumb is a parameter name without a period implies a class, and with a period implies attributes settings

Option Name | Default Value | Description
--- | --- | ---
gateway | FireAndForget | the style of message, i.e. FireAndForget, PAR, etc...
gateway.type | | The type of ZERO MQ socket. The default value will depend on the JMS destination type, and whether it will be used for a producer or a consumer, i.e topics will be ROUTER or DEALER, and queues are PUB or SUB ZeroMQ socket types
gateway.bind | | The ZeroMQ bind or connection specification.
gateway.addr | | A “semi-colon” separated list of  One or more ZeroMQ addresses, i.e.
redelivery.retry | 3 | Number of reties on delivery failure before assigning the message to Dead Letter functionality.

Using a URI seemed a novel idea at the time, and makes TOMCAT context configuration allot easier. A JMS connection has a collection of URIs which is used by the Gateway Factory to construct Gateways for JMS queues and topics. The Factory takes a URI and constructs the Gateway based on properties of the URI and “default” values. The factory uses the UriParameter annotation on the classes and methods to initialize a gateway. This also allows for the extension of the library with user specific classes (i.e. protocols, and message adaptors etc…). When no URI annotations can be found for a parameter on the URI then an attempt is made against  “getters” and “class” names.

More work needs to be done to add more ZMQ sockets options.

The package root structure is the same as Java ZeroMQ, starting with “org.zeromq.jms”, and from there on specializing by functionality. The two core packages are “org.zeromq.jms” containing the ZeroMQ JMS implmentaions of the JMS API, and “org.zeromq.jms.protocol” containing the Gateway functionality. Because there is no broker, there is a JConcole plug-in to provide some idea of the state of the gateways.

Package Name | Description
--- | ---
org.zeromq.jms | Implementation of the JAVA JMS API 2.1
org.zeromq.jms.annotation | Annotation functionality
org.zeromq.jms.jconsole | Java JConsole plug-in (uses plain old Swing)
org.zeromq.jms.jmx | MBean functionality, which can be view by the JConsole plug-in, or in raw form.
org.zeromq.jms.jndi | The Java naming functionality
org.zeromq.jms.protocol | The ZMQ core functionality based around the Gateway
org.zeromq.jms.protocol.event | Event handlers to map to/from JMS with serial and STOMP implementations
org.zeromq.jms.protocol.filter | Allow ZMQ pub/sub filtering of messages (not JMS selectors)
org.zeromq.jms.protocol.redelivery | Re-delivery strategy functionality, and simple implementation
org.zeromq.jms.protocol.store | Message store functionality for queue journal functionality
org.zeromq.jms.selector | JMS message selector functionality
org.zeromq.jms.stomp | STOMP message builder
org.zeromq.jms.util | Utility class

The library comes with serialized JMS and STOMP out of the box. Anything else would require other dependencies which others may or may not want to implement. To implement a new type you will need to create a new event handler.

Extend the functionality of JeroMQ-JMS is done through the implement one or more of the interfaces (i.e. ZmqGateway, ZmqEventHalandler, ZmqFilterPolicy, etc…). You then need to be able to bind it to the URI. Doing this will require the GatwayFactory access to the class. This can be down by either using “org.zerom.jms” as the start of the package of the class, or adding to the “extensionPackageNames” parameter of the factory constructor (see the ZmqObjectFactor and the Junit tests for inspiration). Even once the new class is accessible you will still need to use “ZmqUriParameter” within you class, or ensure the URIL uses class and methods names along with ZmqUriParameter annotation.

As disucssed already the functionality is based around core functional interfaces. To add a new events and/or strategies into the messaging system you will need to add functionality around the ZmqEventHandler interface. Different filtering of messages then ZmqFilterPolicy functionality would be added. Like wise for messager protocols, etc... Alot of thought and effort (re-writes) went into the interface to enable loose coupling and functional flexibility to allow it to be applied to exising zeromq enviroments.
