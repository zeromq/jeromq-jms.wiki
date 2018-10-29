# Introduction

As discussed before, it is possible and probably that you will want dictate the message formats sent with ZMQ. This is possible by creating your own message and implementing the ZmqEventHanlder interface. Within the JeroMQ class you can find a JMS serialisation implementation (ZmqSerializeEventHandler) which is pretty basic since it just JAVA serialises the JMS message. Becuase of this it is limited to "FireAndForget" protocols. To get a "par" protocol you will needto be able to reply with ACKs and sent Heartbeats to keep alive the connection. The more complex "STOMP" event handler (ZmqStompEventHandler) shows how this can be done.

JeroMQ can be con figured to use any format, both roll your own some open standard. I have added Unit Test examples that perform JSON and ProtoBuf style event handlers. since not since not very common they ended up as Test so to keep the main JAR as small and code as possible.

# ProtoBuf Example (org.zeromq.jms.protobuf)

A Google Protobuf has been provide as a test. It is not part of the core to limit the dependencies on the actual jar.

- Fine the message in .proto file format.
- Protocol buffer compile.

The example “protobuf” is a very generic message (much like STOMP) to demonstrate  functionality (require heart beats, and ACK/NACK, etc…), so simpler message can be used for down for fire and forget.

# JSON Example (org.zeromq.jms.json)
 
In this test example a "jackson" is used to serialise a POJO. 