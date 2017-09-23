Welcome to the Async_Services_Task_Example wiki!

Threads are useful in offloading of processing away from the main thread.
A typical thread in embedded systems involves a queue from which messages are extracted from. These messages are converted into events and processed in the context of a state machine. 

The anatomy of a thread involves a while loop or for ever loop which will pend on the message queue in search of work to be done. As such the thread exists unless it gets an event to exit out of the loop.  

A thread does not have a while or forever loop comes into play when it needs to do a specific work after which its lifecycle ends.

Android supports different types of threading models.
1) Threads which have their own queue and are in  while or forever loop are termed as loopers. Loopers are typically associated with handler class which allows for message prioritization.
2) Threads which do not have queue, and which do not operate in a while or forever loop are termed as runnables or async tasks. Async tasks are tied to the main activity task which launches it and are associated with short operations. Since Async tasks are associated with the main activity they typically will not operate in the background once we get a focus loss. 
3) Thread which need to run continuously in the foreground and background are termed as services. These can be bound (establish a client server interface with the Activity that starts it) and unbound (not responding to the activity thread). Services run in the context of Activity thread unless we define a separate thread. Using IntentService is one way of achieving this.

