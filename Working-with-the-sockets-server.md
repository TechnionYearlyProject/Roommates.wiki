# General

The sockets server is built on top of the Socket.IO library. Socket.IO is a JavaScript library for realtime web applications. It enables realtime, bi-directional communication between web clients and servers. It has two parts: a client-side library that runs in the browser, and a server-side library for Node.js. Both components have a nearly identical API. Like Node.js, it is event-driven (taken from Wikipedia).

The sockets server listens on a port configured in an environment variable called WEB_SOCKETS_PORT, default set to 5000.

The purpose of the socket server is to deal with real-time messages sent between the front-end and the back-end.

## The Structure of a Message.
Any message sent from the front-end to the server and vice-versa is consist of 2 parts:
1. Message type
2. Data (in JSON format)

# The Flow
1. Once the front-end wants to establish a communication channel (socket based) with the back-end it has to to initialize a Socket.IO object with the address of the sockets server and its listening port. Lets call the object - socket.
2. The method connect() has to be invoked by the above object with the user's token as parameter.
3. The object can send messages by the following command: socket.emit([message Type], [Message Data (in JSON format)].
4. The object can listen to messages by the following command: socket.on([Message Type], function(msg){ });

# Connecting The Sockets Server

The way to establish a connection with the sockets server (i.e. steps 1+2 of the above flow) is done by the following command on the front-end:
 
var socket = io.connect('[socket_server_address]:[socket_server_listening_port]', {
  'query': 'token=' + [user_token]
});

**Now you can start to send / receive messages to / from the sockets server.**

# Supported Messages

The socket server currently supports the following type:

1. **Message Type**: 'join' - message sent from the front-end to the back-end.

   **Data**: {type: [JOIN_TYPE], [additionalParams]}

   **Description**: You can call join to subscribe the socket to a given channel. 
   The available JOIN_TYPE are:
     1. **JOIN_TYPE**: 1.
        **Description**: the user ask to open a communication channel (room) available only to him. Only one room is 
                     available for each user so there is no meaning to send multiple joins of this type. Such type can be 
                     used to send notifications from the back-end to the front-end. 

        **additionalParams**: None.

        **Usage Example**: socket.emit('join', {type:1})

2. **Message Type**: 1 - notification message sent from the back-end to the front-end.

   **Data**: {[notification schema]}

   **Description**: Type 1 is the type of notification message sent from the back-end to the front-end on top of an 
                    existing private communication channel i.e. join with type 1 has to be called before.

   **Usage Example**: the front-end can listen to notifications using the following command:
                      socket.on('1', function(notification){...});


