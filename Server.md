# Server

The server consist of mostly 2 parts. The database package that consist of everything needed for communicating with the Database using SQL and the network package which consist of the different network modules setting up the different types.

## Network:

The Network package is a package containing everything that has something to do with networking, from accepting new clients to handling the requests they are sending.

The class ServerSSLKeyFactory is used to create a SSLContext that's sound responsiblity is to create a SSLContext that the server can use to create a SSL Socket.

### Listeners:

This package's responsibility is to listen to clients, create them as objects found within the clients package and give them to a clientHandler for further handling. The abstract class TCPListener has the main method implemented, so when creating a new service you only need to expand upon it, like the JavaClient.

### Clients:

This a package containing the different clients that the server can handle. Like the listener package this package also has a super class called ClientRunnable, that consist of actually sending the requests to the request handler and getting the response. The abstract methods getRequest and sendResponse is meant to be implemented for different type of clients. This is to allow for faster and better implementation of different protocols.

### Handlers:

The handler is a type of general class. This has 2 main classes, the ClientHandler that runs the ClientRunnable objects and removes them if the socket connection has been closed and the RequestHandler that gives out a response based upon the requests given.

### HTTP (WIP):

This is a work in progress package not fully finished. This was meant to be able to implement HTTP communication between the server and a client. It would contain a HTTPMessage super class that would mutate to a HTTPRequest and HTTPResponse classes. Then we would need to translate the request to a Message Object and translate the response object to a HTTPResponse.

## Database:

The database package is a package that contains multiple classes used to communicate with the database using SQL. A DBConnector to actually communicate to the database, a connectorpool for allowing multiple clients to communicate, SQLCommandFactory that runs a command and a SQLConverter to convert the result from the query to Java Objects.

