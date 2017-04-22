# Introduction

As discussed before, it is possible and probably that you will want dictate the message formats sent with ZMQ. This is possible by creating your own message and implementing the ZmqEventHanlder interface. Within the JeroMQ class you can find a JMS serialisation implementation (ZmqSerializeEventHandler) which is pretty basic since it just JAVA serialises the JMS message. Becuase of this it is limited to "FireAndForget" protocols. To get a "par" protocol you will needto be able to reply with ACKs and sent Heartbeats to keep alive the connection. The more complex "STOMP" event handler (ZmqStompEventHandler) shows how this canbe done.

No, to limit JeroMQ to these formats, I have added Unit Test examples that perform JMS and ProtoBuf style event handlers. They up in Test because these 2 message formats will not be an industry standard, so pointless in the main jar.

# ProtoBuf Example (see org.zeromq.jms.protobuf)

A Google Protobuf has been provide as a test. IT is not part of the core to limit the dependencies on the actual jar.

- Fine the message in .proto file format.
- Protocol buffer compile.

The example “protobuf” is a very generic message (much like STOMP) to demonstrate  functionality (require heart beats, and ACK/NACK, etc…), so simpler message can be used for down for fire and forget.

# JSON Example (see org.zeromq.jms.json)
 
In this test example a "jackson" is used to serialise a POJO. 