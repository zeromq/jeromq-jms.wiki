# Indroduction

JMS queue definition is specified through a URI

```
jms:queue:queue_out?gateway=par&socket.type=DEALER&socket.bind=true&socket.addr=tcp://*:95862&redelivery.retry=3
```

In earlier release the socket attributes were limited to address, binding, and socket type through the "gateway" prefix. This prefix has now been replaced with prefix "socket" and extended to include ALL ZMQ propeties associated with socket. The "gateway" attribute is still used to define the protocol around the socket (i.e. par).

In this release this has been extended to All Zero MQ attributes on the Socket interface. In the process the “gateway” prefix has been replaced with “socket”, although gateway attributes will still work

# Extending & re-use

With such complex URI these days it would be wise to used queue name unique to incoming and outgoing.

```
jms://queue:incoming_rates?socket.addr=localhost:9756&socket.bound=false&…etc…
jms://queue:outgoing_rates?socket.addr=localhost:9756&socket.bound=true&…etc…
```


 
# Socket Initialisation


addr;
type;
bind;
bindRetryWaitTime;
recieveMsgFlag;
ioThreads = 1;  // ZMQ default is suggest as 1

proxyAddr;
proxyType;
proxyOutType;

linger;
reconnectIVL;
backlog;
reconnectIVLMax;
maxMsgSize;
sndHWM;
rcvHWM;
affinity;

identity;

rate;
recoveryInterval;

reqCorrelate;
reqRelaxed;

multicastHops;
receiveTimeOut;
sendTimeOut;

tcpKeepAlive;
tcpKeepAliveCount;
tcpKeepAliveInterval;
tcpKeepAliveIdle;

sendBufferSize;
receiveBufferSize;
routerMandatory;
xpubVerbose;
ipv4Only;
delayAttachOnConnect;

