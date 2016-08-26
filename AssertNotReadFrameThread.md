Wondering why you may have gotten the message "Details: Assert failed: AssertNotReadFrameThread at ..." ?

There's one dedicated thread to receive and process the incoming frames from RabbitMQ. This thread may also call into your code, say, calling a callback to handle a delivered message. 

This behavior is mostly controlled by the ConsumerMode. 

The potential dangerous issue here is when channel flow or connection block are in play. These are a way RabbitMQ may block your channel or the whole connection from publishing messages, if it deems that the server is under too much pressure. 

Blocking the publishing of a message is done by waiting on a lock (instead of throwing an exception). If this lock is held on the frame reader thread, you'll have a deadlock, as the potential message from rabbitmq cancelling the flow/block will never be read.

That's why this assert is raised, and you should consider the following alternatives:

- Use a different ConsumerMode
- Use await BasicPublish instead of BasicPublishFast. 


