# Introduction
As discussed in Pieter Hintjens “0MQ – The Guide” in Chapter 4 (http://zguide.zeromq.org/php:chapter4) there is now an implementation of broker less “n-n” by using the client “failover” functionality in conjunction server address “hopping” (DR through multiple servers).

By using a list of possible server address (there is no discovery) a “bind”  socket will attempt to “bind” to one of the address. If successfully it will stay there. If the address is already bound, then the socket will try/hop to the next address an try there, until if finds an unbound address, or will keep hopping (with delays)  until one comes available. Therefore you can overload the address with servers an some will have a status of “WAITING” as a contingency set.

The clients has a “sticky” connect to one of the servers until the server goes offline. The assumption is “multiple” address means different things to a client versus a server.