# Architecture Diagram
[![sce-architecture](https://cdn.discordapp.com/attachments/717886641103962183/723936497991942214/SCE-RPC_Architecture.png?width=954&height=666)](https://media.discordapp.net/attachments/717886641103962183/723936497991942214/SCE-RPC_Architecture.png)

## RPC Client Server
Located in [`client/api`](https://github.com/SCE-Development/SCE-RPC/tree/master/client/api), this is a server that listens for HTTP requests sent from the website. The client server then passes on the request using RPCs to the LedSign or Printing RPC servers written in python.

## RPC Server
Located in the [`server/`](https://github.com/SCE-Development/SCE-RPC/tree/master/server) directory, these are python programs with auto-generated code to listen for requests sent from the RPC client server. To read more about how they work in detail, consider checking out [How Printing Works](https://github.com/SCE-Development/Core-v4/wiki/How-Printing-Works) and [How Writing to the LED Sign Works](https://github.com/SCE-Development/Core-v4/wiki/How-Writing-to-the-LED-Sign-Works) in this wiki.