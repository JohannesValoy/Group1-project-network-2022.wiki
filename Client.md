# Client

The Client pacakge is mostly seperated into 2 seperate package's:
- Network
- UI

## UI

The UI consist of 2 controllers, MainController and RoomWindowController, that the FXML is using, a alerting class called ErrorDialogs and a the server information details window called MultiInputDialog. The client boots up with the MultiInputDialog that asks for the server, port and the credentials is it supposed to use to connect to that server. If it successfully connects it will boot up the main window with different graphs representing different rooms. After a certain timelimit it will send a new request to the server and be sent 

## Network

On the network side there is only the clientSocket. This socket is used to send and retrieve objects from/to the server using the ObjectInput and ObjectOutput streams. For allowing custom certs we decided against allowing everything and let's it instead use the SSLTrustFactory to create a SSLContext to allow for custom certificates. The imports also takes in the common allowed root certificates so we don't need to create multiple SSLContext in case of a certificate/server change.