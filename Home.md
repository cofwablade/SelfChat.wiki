# Introduction

Hello!

I'm a beginner of Android programming and Kotlin. Now I'm learning Socket communication of Server and Client model.
This "SelfChat" application includes both Server and Client. 

# How this application works

"MainActivity" is divided into two parts. Its upper part is the "Server". Its bottom part is the "Client".
Push [EXEC] button to execute Server. This creates "ServerSocket" and starts "accept".
Push [Connect] button to connect to Server as Client. This creates "Socket" and connect to Server.
After these operations, input some letters into TextEdit and push [Send] button to send them to Server ( or Client ).
Received data is displayed in TextView of Server ( or Client ).

# What I learned

APIs and classes related to Network must be used in threads other than main thread.

When blocking at "InputStream.read" ( this "InputStream" is retrieved by "Socket.getInputStream") , it is necessary to invoke "Socket.close" and "InputStream.close" to return from "InputStream.read".

After closing "Socket", new "Socket" must be instantiated to re-connect.
