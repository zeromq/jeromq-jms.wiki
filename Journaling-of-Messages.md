# Introduction
 
With no broker to maintain a transaction log the scope for creating an ACID  transaction recovery system complex and slow. A ZmqJournalStore interface is used to abstract the storage behaviour . The  implementation provided is file based (ZmqFileJournalStore) with a root directory and a unique identifier per process. It is a distributed journal were each ZMQ message gateway having its own message storage. Each store works the same whether it is an Incoming or Outgoing gateway.

For an “outgoing” gateway the each message is stored as soon as it is placed on the internal outgoing queue. So for transaction queues this will happen on a commit, otherwise on a message positing. The message within the store will remain active until it is flagged as deleted. The flagged deletion occurs when an acknowledgement is received from the server (an ACK message).  This means the server now has a copy of the message to enable re-publishing.

Likewise for an “incoming” gateway the message is stored as soon as it is placed on the internal incoming queue, and will only  be flagged as deleted with a commit, or a read (when no transactions). Therefore the message is always captured in one of the stores, and all message which have not be acknowledged will be replayed when it is stale (lapsed time).

A store has a current journal file while stay current for a time limit, before a new current journal file is created. This ensure journals do not be come to long and slow down the sweep process. The current journal file get new journal entries appended to the end of the file. The entry structure is like a linked list so the entire file does not have to be read to be processed, and on a flagged deletion on a single byte is updated. Flagged deletion can happened to any journal file, although it is problem most update are going to happen in the active journal file, or for a little time on the previous journal file on the rollover.

All old transaction files are moved to the achieve area once all messages within that file have been acknowledged (i.e. flagged as deleted). This journal closing action means only the “current” journal and all incomplete journals need to be processed during the sweeping exercise.

For this implementation there is a sweeper thread to look at journal that are not complete and identify candidate messages to be replayed. The sweeping process also perform the archiving process on complete journals. By specifying a shared location between multiple processes of the same queue it is possible to replicate “failover” functionality. After an allotted time, “incomplete” journals of other process are considered fair game and will be incorporated into its sweeping processes. To stop duplicate share file sweeps the “Resource Hierarchy Solution”  from the “Dining Philosopher’s Problem” has applied.

 

An instance of each file store assume that the location path is unique to a given queue (both incoming, and outgoing parts). The location can be share for the same queue across process (both on the same box, or within a cluster). The Journal files are sort of readable, each journal entry is consider a segment. The segment comprised of 3 parts;

 

-          8 bytes containing 2 integers, the size of the segment, and the offset of the actual start of the message.

-          Variable entry details section (creation date in human readable form (fixed length char), the Boolean delete flag (object serialization), and the message identifier flag (object serialization).

-          The actual message in serialized format (object serialization).

 

The files are readable since all segments have and EOLN, and the create date is in human readably (i.e. yyMMddHHmmss.S by default), and possibly the message identifier if a human readable format is specified. Generally any object using serialization (as is the case with the journal) will use the Externalize interface.  The idea behind this was enabling process to read and skip without deserialization, and also make it pseudo readably for humans.

 

There, assumption have been made about recovery;

 

-          Duplicate messages are possible and it is up to the downstream system to filter then out

-          No guarantee on message order (hey it is an asynchronous process)

-          The JVM you are using has an atomic backed file system.

-          A lost transaction file is consider achieved and call function will take action accordingly

 

The URI parameters to alter its behaviours are as follows

 

Journal.type                       file

journal.location                java.io.tmp

journal.sweepPeriod     3000

journal.republishAfter   3000

journal.archieveAfter    30000

