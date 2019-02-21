# Indroduction

JMS queue definition is specified through a URI

```
jms:queue:queue_out?gateway=par&socket.type=DEALER&socket.bind=true&socket.addr=tcp://*:95862&redelivery.retry=3
```

In earlier release the socket attributes were limited to address, binding, and socket type through the "gateway" prefix. This prefix has now been replaced with prefix "socket" and extended to include ALL ZMQ propeties associated with socket. The "gateway" attribute is still used to define the protocol around the socket (i.e. par).

In this release this has been extended to All Zero MQ attributes on the Socket interface. In the process the “gateway” prefix has been replaced with “socket”. As of version 3.0.1 the "gateway" attributes will no-longer work and you will be required to rename the attribute to "socket".

# Extending & Re-use

With such complex URI these days it would be wise to used queue name unique to incoming and outgoing.

```
jms://queue:incoming_rates?socket.addr=localhost:9756&socket.bound=false&…etc…
jms://queue:outgoing_rates?socket.addr=localhost:9756&socket.bound=true&…etc…
```

To reduce boiler plating, it is possible to inheritance attributes of other queue through the "extends" attribute which takes 1 or more URI names. The depth of inheritances is not limited, and duplicates are overridden by the first rule (i.e. the child has presidencies to the parents, and the first parent over any others).

```
jms://queue:incoming_base?socket.bound=false&…etc…
jms://queue:incoming_rates?extends=incoming_base&socket.addr=localhost:9756
```

# Socket Initialisation

As discussed in the intro every ZMQ attribute can be set through the URI, along with some others. All "socket" prefixed attribute are used to initialise the ZMqSocketContext class instance which is applied to all sockets used within the gateway (the exception being any proxy sockets within the gateway).

Option Name | Default Value | Description
--- | --- | ---
socket.type | fireAndForget | The type of ZERO MQ socket. The default value will depend on the JMS destination type, and whether it will be used for a producer or a consumer, i.e topics will be ROUTER or DEALER, and queues are PUB or SUB ZeroMQ socket types
socket.bind | false | The ZeroMQ bind or connection specification.
socket.addr | MANDATORY | A “semi-colon” separated list of  One or more ZeroMQ addresses, i.e.
socket.bindRetryWaitTime | 3000 | Retry binding of socket on failure. This is for Failover functionality.
socket.recieveMsgFlag ||
context.name | socket.addr | Zmq Context name within the pool of contexts. You can make the name unique to each socket (as was the case in the past), grouped, or singular (to be reused across all sockets on the same VM). This was introduced for 'inproc' sockect address which need to use the same ZMQ context instance
context.ioThreads | 1 | Zmq Context thread count setting. ZMQ default is suggest as 1
proxy.proxyAddr | | The address of socket for the front-end of the Proxy. No address means not proxy. See ZeroMQ documentation of ZMQ Proxy functionality. The socket address for the back-end of the proxy is taken from the "socket.addr". 
proxy.proxyType | | see ZeroMQ documentation of Socket attributes.
proxy.proxyOutType | | see ZeroMQ documentation of Socket attributes.
proxy.proxyRetryWaitTime | 10000 | Retry binding of "proxy"sockets on failure. This is for Failover functionality. A valule less than 0 (i.e. -1) implies no retry.
socket.linger | | see ZeroMQ documentation of Socket attributes.
socket.reconnectIVL | | see ZeroMQ documentation of Socket attributes.
socket.backlog | | see ZeroMQ documentation of Socket attributes.
socket.reconnectIVLMax | | see ZeroMQ documentation of Socket attributes.
socket.maxMsgSize | | see ZeroMQ documentation of Socket attributes.
socket.sndHWM | | see ZeroMQ documentation of Socket attributes.
socket.rcvHWM | | see ZeroMQ documentation of Socket attributes.
socket.affinity | | see ZeroMQ documentation of Socket attributes.
socket.identity | | see ZeroMQ documentation of Socket attributes.
socket.rate | | see ZeroMQ documentation of Socket attributes.
socket.recoveryInterval | | see ZeroMQ documentation of Socket attributes.
socket.reqCorrelate | | see ZeroMQ documentation of Socket attributes.
socket.reqRelaxed | | see ZeroMQ documentation of Socket attributes.
socket.multicastHops | | see ZeroMQ documentation of Socket attributes.
socket.receiveTimeOut | | see ZeroMQ documentation of Socket attributes.
socket.sendTimeOut | | see ZeroMQ documentation of Socket attributes.
socket.tcpKeepAlive | | see ZeroMQ documentation of Socket attributes.
socket.tcpKeepAliveCount | | see ZeroMQ documentation of Socket attributes.
socket.tcpKeepAliveInterval | | see ZeroMQ documentation of Socket attributes.
socket.tcpKeepAliveIdle | | see ZeroMQ documentation of Socket attributes.
socket.sendBufferSize | | see ZeroMQ documentation of Socket attributes.
socket.receiveBufferSize | | see ZeroMQ documentation of Socket attributes.
socket.routerMandatory | | see ZeroMQ documentation of Socket attributes.
socket.xpubVerbose | | see ZeroMQ documentation of Socket attributes.
socket.ipv4Only | | see ZeroMQ documentation of Socket attributes.
socket.delayAttachOnConnect | | see ZeroMQ documentation of Socket attributes.

# Examples 

Here are examples from the ZMQ Guide (http://zguide.zeromq.org/php:chapter2)

## Figure 12 - Small-Scale Pub-Sub Network

```
jms:topic:topic_1?socket.addr=tcp://*:9711&event=stomp
```

## Figure 14 - Extended Pub-Sub

```
jms:topic:publish?socket.addr=tcp://*:9737&socket.bind=false&filter=propertyTag&filter.pubPropertyName=Region&event=stomp
jms:topic:subscribe1?proxy.proxyAddr=tcp://*:9737&proxy.proxyType=XSUB&proxy.proxyOutType=XPUB&socket.addr=tcp://*:9738&socket.bind=false&filter=propertyTag&filter.subTags=NASA,APAC&event=stomp
jms:topic:subscribe2?proxy.proxyAddr=tcp://*:9737&proxy.proxyType=XSUB&proxy.proxyOutType=XPUB&socket.addr=tcp://*:9738&socket.bind=false&filter=propertyTag&filter.subTags=EMEA&event=stomp
```

## Figure 16 - Extended Request-Reply

``` 
jms:queue:sender?socket.addr=tcp://*:9728&event=stomp
jms:queue:receiver?proxy.proxyAddr=tcp://*:9728&socket.addr=tcp://*:9729&socket.bind=false&event=stomp
```
