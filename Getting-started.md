## Before get started
### Prerequisite:
- Knowing asynchronous programming (in other words, [async-await](https://www.dotnetperls.com/async))
- Experience with [Socket](https://docs.microsoft.com/en-us/dotnet/api/system.net.sockets.socket) class
- Read the following article

### We have three kinds of Sockets
- **Blocking** : means calls to Socket.Receive blocks until data arrives
- **Non-blocking (nio)** : means calls to Socket.Receive returns soon as no data available or data arrives
- **Async** : like Socket.BeginReceive or Socket.ReceiveAsync which runs the callback when data arrives 

Nowadays, **async** is preferred over two other. because **blocking** requires a thread for each client and **non-blocking** is poorly implemented and have other problems.

### Problems that you may face using **Socket** class directly
- Repeating lines of code every time you gonna use Socket class in your project like <br/> ``` new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp) ``` 
- Writing many try-catch blocks and handling SocketException for every call
- Hit a brick wall like **Heap Fragmentation** on high-load servers
- And many more

### Some networking libraries exist for .NET but some of them 
- has badly implemented 
- doesn't use new .NET features
- does many memory allocations 
- is not cross-platform
- is not free
- doesn't allow raw TCP data ( like http://www.networkcomms.net )
- is complicated ( like https://github.com/Azure/DotNetty )

# Lets begin
### Installation
Install `TcpFramework` package from [NuGet](https://www.nuget.org/packages/TcpFramework)

_TODO_

### Done
You are done, but there are more [advanced](https://github.com/moien007/TcpFramework/wiki/Advanced) behaviors that you can deep digger into it 
