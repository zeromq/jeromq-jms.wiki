# Introduction 

It is now possible to use the ZMQ proxy functionality to enable n-1-n  setup. This is not full DR, but enable the client worker distribution.

```
jms://queue:outgoing_rates?proxy.addr= localhost:9755&proxy.bind=true&socket.addr=inproc://backend&…etc…
```

To get redundancy for failover, the “proxy” will bind the port, with multi bind attempt by different process, only one will be bound, and the other in a stare of readiness to take over. To enable redistribution onto the other server process the address "inproc://backend" would need to be replace with an IP socket address.

In summary the gateway now checks for “proxy”  and insert a ZMQ proxy in front of its sockets.

Thus functionality works for queues and topics

```
jms:topic:publish?socket.addr=tcp://*:9737&socket.bind=false
jms:topic:subscribe?proxy.proxyAddr=tcp://*:9737&proxy.proxyType=XSUB&proxy.proxyOutType=XPUB&socket.addr=tcp://*:9738&socket.bind=false
```


 

 