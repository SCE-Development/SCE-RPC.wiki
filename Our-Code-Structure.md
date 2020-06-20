# Architecture Diagram
[![sce-architecture](https://media.discordapp.net/attachments/622584718898102272/717423391224889415/SCE_Website_Architecture_2.png?width=954&height=666)](https://media.discordapp.net/attachments/622584718898102272/717423391224889415/SCE_Website_Architecture_2.png)

## RPC Client Server
hi

## RPC Server
To connect other peripherals to our website such as the printer and LED sign we make use of a separate repository, [`jerrylee17/printingRPC`](https://github.com/jerrylee17/printingRPC). The server that manages print jobs and messages to the sign is written in Python and uses RPCs to communicate with our web server. To read more about how they work in detail, consider checking out [How Printing Works](https://github.com/SCE-Development/Core-v4/wiki/How-Printing-Works) and [How Writing to the LED Sign Works](https://github.com/SCE-Development/Core-v4/wiki/How-Writing-to-the-LED-Sign-Works) in this wiki.