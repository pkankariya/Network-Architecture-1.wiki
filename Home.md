# Network Architecture 1

## Client-Server Interaction using Simple Protocol

### Project Objective:
The aim of this project is to build a Client – Server application for the client to access data from the server by running a simple protocol to access the database.

### Key Components of Development:

* Language used – Python
* Port Number – 64002
* Platform – Windows
* Data format - JSON

### Design Protocol:
The protocol used for designing the system involves interaction between the client and server using messages. The client makes use of HELLO and GET messages, while the server responses using ACK and Response messages. The data involved is a student database stored in JSON file format.

### Client-Server Interaction - Success:

The general interaction between Client and Server resulting in successful access to student database information is as follows.

* Server establishes a socket and binds to the port 64002 reserved to listen for any possible connections.
* Client sends a “HELLO” request to establish a connection with the server.
* Once the connection is established with the server upon receiving the request from the client to connect, the server sends an acknowledgement “ACK” confirming the connection.
* Now, the client sends the “GET” request to obtain the data per the requirements or needs of the client to the server.
* Server receives the request from the client identifying the request made by the client.
* Server decodes the data requested, checks for the request type to be “GET” and retrieves the appropriate data from the database.
* Once all the data requested in retrieved by the server, it will send the “Response” for the same to the client confirming the requested data has been transmitted to the client.
* The client, upon receipt of the requested information, has the data displayed, along with the confirmation of the data being received successfully.
* In parallel, once the server sends the response for the “GET” request from the client, it switches back to the listening mode awaiting new or more requests coming in from the server.

### Client-Server Interaction - ACK not received by Client:

* Server establishes a socket and binds to the port 64002 reserved to listen for any possible connections.
* Client sends a “HELLO” request to establish a connection with the server.
* Once the connection is established with the server upon receiving the request from the client to connect, the server sends an acknowledgement “ACK” confirming the connection.
* The client, however, does not receive the acknowledgement (ACK) of the connection established from the server.

### Client-Server Interaction - Server could not find data:

* Server establishes a socket and binds to the port 64002 reserved to listen for any possible connections.
* Client sends a “HELLO” request to establish a connection with the server.
* Once the connection is established with the server upon receiving the request from the client to connect, the server sends an acknowledgement “ACK” confirming the connection.
* Now, the client sends the “GET” request to obtain the data per the requirements or needs of the client to the server.
* Server receives the request from the client identifying the request made by the client.
* Server is unable to find the data requested by the client and thus, sends a “HTTP 404 Not Found” error message as its “Response” in the place of the actual data requested by the client.
