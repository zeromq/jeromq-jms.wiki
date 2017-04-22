Are there transactions? Of sorts, but no XA, not very robust. When a transaction is started message are queued on a snapshot and only sent to the socket on a commit. If the process fails, you will lose the messages, so your application(s) need to code this functionality, and self-mend (cope with duplicates, identify missing messages). You should be doing this no matter what.

With version 2 the message tore was added an an optional feature. This enabled DR style recover. The implementation uses the OS files system which is assumed to be atomic. The setup will guarantee you will never loos a message, but on failure and restart your clients could get duplicates.

More work could/should be done here, since the JMS message could be bundled into separate ZMQ frames and sent as one message. This was the case in earlier version, but there was only minor performance improvements and only on certain messages sizes.

Certain more work could be done in this area to make more robust transaction, or for that matter XA transactions. Both will have a cost though.
