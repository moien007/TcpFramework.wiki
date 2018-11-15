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

### Using directives
Include following `using` directives
- `System.Net`
- `System.Threading.Tasks`
- `System.Collections.Generic`
- `System.Linq`
- `TcpFramework`

### Create the client class
Create a class and give it name like `TelnetServiceClient` and implement `TcpServiceClientBase`

``` 
public class TelnetServiceClient : TcpServiceClientBase
```

`TcpServiceClientBase` contains all methods to send and receive data. <br/>
You have to override three main methods ( you can do it quickly using Visual Studios **Quick Actions and Refactorings** feature )
- `OnConnect()` : this method gets called right after the creation of the class, use it instead of the constructor as possible so the listener could go for other clients acceptance. call `StartReceive()` here to start the receiver.
- `OnReceive()` : **the receiver** calls this method when socket receives data
- `OnClose()` : called when connection socket get closed and remote side closes the connections. ( this phrase is only true for basic `TcpServiceClientBase` implementations )

And also there are three properties you have to know
- `ClientSocket` : hold clients `Socket`
- `ClientEndPoint` : hold clients remote IP address and port
- `ClientService` : the service that clients came from

Example: 
```
public class TelentServiceClient : TcpServiceClientBase
{
        List<byte> Command;

        protected override void OnConnect()
        {
            Command = new List<byte>(512);
            Console.WriteLine($"{ClientEndPoint} connected");
            StartReceive();
        }

        protected override ValueTask OnReceive(byte[] buffer, int offset, int count)
        {
            foreach (var c in buffer.Skip(offset).Take(count))
            {
                if (c == '\n')
                {
                    ProcessCommand(Encoding.UTF8.GetString(Command.ToArray()));
                    Command.Clear();
                    continue;
                }

                Command.Add(c);
            }

            return new ValueTask();
        }

        protected override ValueTask OnClose()
        {
            Console.WriteLine($"{ClientEndPoint} connection closed");
            return new ValueTask();
        }

        private void ProcessCommand(string command)
        {
            throw new NotImplementedException();
        }
}
```

The above example has many **performance** problems but for real scenario [System.IO.Pipelines](https://blogs.msdn.microsoft.com/dotnet/2018/07/09/system-io-pipelines-high-performance-io-in-net/) is recommended to use 


### Create the service
Quick and simple
```
        static void Main(string[] args)
        {
            Console.WriteLine("Starting server");
            TcpService<TelentServiceClient>.Create(9339).Start(); // where 9339 is port
        }
```

### Done
You are done, but there are more [advanced](https://github.com/moien007/TcpFramework/wiki/Advanced) behaviors that you can deep digger into it 
