Welcome to the 31--Socket.io wiki!
Socket.io allows for real-time communication. Think of a chat program and how fast information is sent from participant to participant. Using it requires bringing the library in with "const socketIo = require("socket.io");
". Create a server and use it with "socketIo".

Use io.on('listener name here'). This is a listener that is waiting for an action to be sent. How do you send this action? You simply use socket.emit("action name here", res.data.currently.temperature);

This is the basic flow for sending information.