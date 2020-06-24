## Release 1 Implementation of TCP protocol

### Server

Functions:

**1. main()** 

In this function all the functions related to the working of server end such as creating & binding socket, listening for client request, accepting the request and transfer of data string will be called.

 Input parameter : int argc, char **argv []

Return value expected: 0

**2. socket_create ()** 

The function is used to create a socket and once it is created it has to specify the domain and type of socket. The function returns an entry as small integer into file descriptor table.

 Input parameter : af_net , sock_strem 

Return value expected: -1 if it could not create socket


**3. bind_created_socket()**

 Using this function we will bind the socket to a specific address, but the socket will be still in closed state. If the binding gets failed it will show an error message. The hsocket will be created by the function SocketCreate() with AF_INET protocol address and SOCK_STREAM, which is a type of network socket or interprocess communication socket that provides connection-oriented services without any limit and organized mechanisms for opening and closing of the connection.

 Input parameters: hsocket, port number 

Return value expected: 1

After this server goes in listening phase actively looking for client request.

### Client

Functions:

**1. main()**

 In this function all the functions related to the working of client end such as creating & binding socket, connection to remote server and transfer of data string will be called.

 Input parameter : int argc, char *argv [] 

Return value expected: 0

**2. get_sockaddr()**


The function get_sockaddr converts the server's address and port into a form usable to create a socket.

 Input parameter : struct addrinfo hints, const char* hostname, const char *port 

Return value expected: 0

**3. open_connection()**

This function will be used to establish a connection with the remote server. 

Input parameter : int sockfd ,addr_list

 Return value expected: 1

## Release 2 Multi-Threading

### Server: 

In this server will have extended functionalities to solve the purpose of multithreading concept where a server can serve multiple clients at a time.
Functions:

**1. main()** 

In this function all the functions related to the working of server end such as creating & binding socket, listening for client request, accepting the request, handling the request,creating new threads for each request and transfer of data string will be called.

 Input parameter : int argc, char **argv []

 Return value expected: 0

**2. connectionHandler()**

This function plays a key role in multi-threading process. This function handles connection for each client. Each thread is bound to work using its own handler. Once a new handler is created, the thread that generates it uses it to send messages to the message queue, and execute them when they come out of the message queue. 

Return value expected: void


**3. clientProcessing()**

The server receives data from the client, read the string and gives it back to the client and then closes the connection.

 Input parameter : connfd 

Return: integer value for client disconnected and recieving failure

**4. queue_add(), getQueue()**

The functions which locks the queue, fetches if the client connection is present in the queue in order to establish the connection and if got the element it passes it back and unlocks the queue again. 

Input parameter : value (The integer value of pthread_mutex must be initialised)

 Return: integer value for waiting connection error and adding queue

**5. Queue related functions**

**struct Queue* createQueue() ,int isFull(),int isEmpty(),enqueue(),dequeue()**

These are the functions used for array implementation of queue.It includes function to create a queue of given capacity, functions used for adding and deleting items from queue etc.