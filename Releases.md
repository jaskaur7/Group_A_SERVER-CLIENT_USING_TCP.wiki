**We are releasing our application in two phases:**

_Release 1: Implementation of TCP Protocol_

In Release 1, we are implementing a TCP protocol to transfer data from one device to another using a single thread. The use of TCP protocol will make sure that data remains intact and it reaches in same order to the client. TCP takes control of the reliability and congestion. It also checks and recovers errors.

![](https://github.com/jaskaur7/Group_A_SERVER-CLIENT_USING_TCP/blob/master/Release%201.JPG)

_Release 2: Multi-threaded Server_

In Release 2, the server is be able to handle many requests at a time using multi-threading concept. In this part, a multi-threaded server will be built by implementing a version of the handler program and by updating the server program as required. Whenever a request enters the server, the primary thread of the system generates a thread and transfers the client request with its ID to that thread.We are using the queuing concept in this part. The thread starts processing with the request from the client by accessing their info from the queue, produces the report and returns it to the client.

![](https://github.com/jaskaur7/Group_A_SERVER-CLIENT_USING_TCP/blob/master/Release%202.JPG)