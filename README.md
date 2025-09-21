# Grpc Course

Imagine you have two computer programs (microservices) that need to talk. One is the **Client** (it wants something) and the other is the **Server** (it provides something). gRPC is a system that lets the Client call a function on the Server as if it were a normal function right there in its own code.

Think of it like a magic phone call. You dial a number and speak, and someone on the other end, who might be in a different country and speak a different language, instantly understands and replies.

gRPC is built on two main ideas to make this "magic phone call" work.

### 1. The Rulebook: Protocol Buffers

Before you make the call, both the Client and Server need to agree on the rules. This rulebook is a simple text file called a **`.proto`** file. It defines two things:

* **What you can talk about (the data):** These are called **messages**.
* **What you can ask for (the functions):** These are called **services**.

Here is a very simple `.proto` file.

```proto
// Use the latest version of the rules
syntax = "proto3";

// Defines a service named "Greeter"
service Greeter {
  // Defines a function named "SayHello" that a client can call
  // It takes a "HelloRequest" message and returns a "HelloReply" message
  rpc SayHello (HelloRequest) returns (HelloReply);
}

// Defines the data structure for the request
message HelloRequest {
  string name = 1; // The client will send a 'name' (field 1)
}

// Defines the data structure for the reply
message HelloReply {
  string message = 1; // The server will reply with a 'message' (field 1)
}
```

**Key Takeaway:** The `.proto` file is a contract. It is not code, but a blueprint that gRPC uses to automatically generate code for you.

### 2. The Magic: Code Generation

Once you have the `.proto` rulebook, the gRPC framework reads it and automatically writes all the boring, complicated networking code for you.

* For the **Client**, it creates a "stub" that looks and feels like a local object.
* For the **Server**, it creates a base class that you can fill in with your actual business logic.

This means you don't have to worry about how the data is sent over the network. You just focus on what you want to do.

### Simple Code Example

Let's see what the generated code lets you do.

#### Server Code (What you write)

You only need to write the logic for the `SayHello` function.

```csharp
// This class implements the service defined in the .proto file
public class GreeterService : Greeter.GreeterBase
{
    // This is the actual logic for the 'SayHello' function
    public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
    {
        // Get the name from the client's request
        string clientName = request.Name;

        // Create the reply message
        var reply = new HelloReply
        {
            Message = "Hello, " + clientName
        };

        // Send the reply back to the client
        return Task.FromResult(reply);
    }
}
```


#### Client Code (What you write)

The client code just calls the function on the generated "stub" as if it were local.

```csharp
// Create a connection (channel) to the server
using var channel = GrpcChannel.ForAddress("https://localhost:5001");

// Create a client 'stub' using the channel
var client = new Greeter.GreeterClient(channel);

// Prepare the request message, as defined in the .proto file
var request = new HelloRequest { Name = "Vrishank" };

// Call the function on the server and get the reply.
// This looks like a local function call, but it's actually a network call!
var reply = await client.SayHelloAsync(request);

// Print the server's response
Console.WriteLine("Server replied: " + reply.Message);
// Output will be: Server replied: Hello, Vrishank
```


### Why This is Great for Interviews

Here are the main benefits of gRPC that you should remember.


| Benefit | Simple Explanation | Why It's Important |
| :-- | :-- | :-- |
| **Performance** | gRPC sends data in a compact binary format, not text like JSON. | It's much faster and uses less network bandwidth, which is critical for communication between many services. |
| **Strict Contract** | The `.proto` file ensures the client and server always agree on the data format. | Prevents bugs where the client sends data the server doesn't expect. No more guessing API endpoints or JSON fields. |
| **Code Generation** | Automatically creates the client and server code for you. | You write less code and can focus purely on your application's logic, not on networking details. |
| **Streaming** | Natively supports sending and receiving streams of data, not just single request/responses. | Perfect for things like live notifications, uploading large files, or real-time data feeds. |
| **Language Agnostic** | The same `.proto` file can be used to generate code for C\#, Go, Java, Python, etc. | A team using Go can easily communicate with a team using .NET without any extra work. |

# grpc Protocol Buffers

gRPC uses Protocol Buffers (Protobuf) for communication because its binary format creates smaller message payloads and allows for faster, less CPU-intensive processing compared to text-based formats like JSON. This results in highly efficient, high-performance network communication.

### What are Protocol Buffers?

Protocol Buffers (Protobuf) are Google's language-neutral, platform-neutral mechanism for serializing structured data. In gRPC, you define your API contract in a `.proto` file, which specifies the services and the structure of the data messages.

This file acts as the single source of truth for your API. For example, a simple greeting service would be defined like this:

```proto
syntax = "proto3";

package greet;

// Defines the service contract.
service Greeter {
  // Defines a Remote Procedure Call (RPC) endpoint.
  rpc SayHello (HelloRequest) returns (HelloReply);
}

// Defines the data structure for the request.
message HelloRequest {
  string name = 1; // The '1' is a unique field number, not a value.
}

// Defines the data structure for the response.
message HelloReply {
  string message = 1;
}
```


### Key Advantages over JSON

The primary reason gRPC prefers Protobuf over JSON is for performance and efficiency. The binary nature of Protobuf is its key advantage.


| Feature | Protocol Buffers | JSON |
| :-- | :-- | :-- |
| **Payload Size** | Very small. Data is serialized into a compact binary format. | Larger. It is a text format with field names as strings in every message. |
| **Parsing Speed** | Fast. Parsing binary data requires less CPU power. | Slower. Parsing human-readable text is more CPU-intensive. |
| **Data Format** | Binary. Not human-readable. | Text. Human-readable and easy to debug manually. |
| **Schema** | Strictly enforced via the `.proto` file. Offers strong typing. | Schemaless. Flexible but can lead to data inconsistency errors. |

### Code Generation

One of the most powerful features of gRPC is its ability to auto-generate code from the `.proto` file. For a .NET developer, this means the gRPC tooling will create C\# classes for you.

* **Server-Side:** A base class is generated, which you inherit from to implement your service's logic.
* **Client-Side:** A client "stub" is generated, which you can use to call the service as if it were a local method.


### Server Implementation Example

The tooling generates a `Greeter.GreeterBase` class. You simply create a new class that inherits from it and override the methods defined in your `.proto` file.

```csharp
// You write this service logic. It inherits from the auto-generated base class.
public class GreeterService : Greeter.GreeterBase
{
    // Override the auto-generated method to implement your logic.
    public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
    {
        return Task.FromResult(new HelloReply
        {
            Message = "Hello " + request.Name
        });
    }
}
```


### Client Usage Example

The tooling also generates a client class, `Greeter.GreeterClient`. You instantiate this class and use it to make calls to the server.

```csharp
// The client code is also auto-generated.
// You just need to create a channel and instantiate the client.
var channel = GrpcChannel.ForAddress("https://localhost:7001");
var client = new Greeter.GreeterClient(channel);

// Calling the remote method feels like calling a local method.
var reply = await client.SayHelloAsync(new HelloRequest { Name = "Nishant" });

Console.WriteLine("Greeting: " + reply.Message);
// Output: Greeting: Hello Nishant
```
# Overcoming major limitations of HTTP/1

gRPC is built on HTTP/2 because it overcomes the major performance limitations of HTTP/1.1, enabling features like bidirectional streaming through a single, persistent connection. This foundation allows gRPC to be significantly faster and more efficient for modern microservices communication.

The core differences that make HTTP/2 ideal for gRPC are best understood through a direct comparison with HTTP/1.1.


| Feature | HTTP/1.1 (The Old Way) | HTTP/2 (The gRPC Way) |
| :-- | :-- | :-- |
| **Connection Management** | Opens a new TCP connection for every single request. This creates high overhead and latency. | Uses a single, long-lived TCP connection for all requests and responses, significantly reducing connection setup overhead. |
| **Data Transfer** | Blocking (Head-of-Line Blocking). A new request must wait for the previous one to complete, even if the response is ready. | Supports **multiplexing**. Multiple requests and responses can be sent and received in parallel over the single connection without blocking each other. |
| **Communication Pattern** | Strictly a request-response model. The client sends a request and must wait for a single response. | Enables bidirectional streaming. Both client and server can send messages independently and asynchronously over the same connection. |
| **Header Compression** | Headers are sent as plaintext text, which adds to the payload size on every request. | Uses HPACK compression for headers. This drastically reduces the size of each request, saving bandwidth. |
| **Server Push** | Not supported. The client must explicitly request every resource (e.g., HTML, then CSS, then JS). | Supports **server push**, allowing the server to proactively send resources the client is likely to need, reducing round trips. |

### How This Translates to gRPC APIs

These HTTP/2 features are not just theoretical; they are what enable the four types of gRPC service methods. The `.proto` file syntax directly maps to these capabilities.

* 
### Unary RPC

This is the classic request-response model, similar to a REST API call, but it benefits from the efficiency of HTTP/2's single connection and header compression.

```proto
// One request, one response.
rpc SayHello(HelloRequest) returns (HelloReply);
```

* 
### Server Streaming RPC

This is made possible because HTTP/2 allows the server to send multiple messages back to the client over the same connection in response to a single client request.

```proto
// One request, a stream of many responses.
rpc LotsOfReplies(BigRequest) returns (stream HelloReply);
```

* 
### Client Streaming RPC

The client can send a stream of messages to the server, which is possible due to the persistent, non-blocking nature of the HTTP/2 connection. The server sends back one response after the client has finished.

```proto
// A stream of many requests, one response.
rpc LotsOfRequests(stream HelloRequest) returns (BigReply);
```

* 
### Bidirectional Streaming RPC

This is the prime example of HTTP/2 multiplexing in action. Both the client and server can send messages independently and asynchronously over the single, long-lived connection.

```proto
// A stream of requests and a stream of responses.
rpc BidiHello(stream HelloRequest) returns (stream HelloReply);
```

# grpc communication patterns

gRPC defines four types of service methods, or communication patterns, that leverage the power of HTTP/2. These patterns range from a simple request-response to fully interactive streaming, and you specify which one to use in your `.proto` file with the `stream` keyword.

### Unary RPC

This is the most basic and common type of API call, similar to a traditional REST API endpoint. The client sends a single request message, and the server returns a single response message.

* **Communication Flow:** One request -> One response.
* **Best For:** Standard API calls like fetching a single resource, creating an entity, or performing a simple action.
* **Proto Syntax:** Notice there is no `stream` keyword.

```proto
// A standard request-response call.
rpc GetUserProfile(GetUserRequest) returns (UserResponse);
```


### Server Streaming RPC

The client sends a single request, but the server responds with a sequence of messages. The client reads from the returned stream until there are no more messages.

* **Communication Flow:** One request -> Many responses.
* **Best For:** Situations where the server needs to send a large amount of data or push real-time updates to the client. Examples include a live stock ticker, progress updates for a long-running task, or a server-to-client notification system.
* **Proto Syntax:** The `stream` keyword is used on the response type.

```proto
// Client asks for primes up to a number, server streams them back one by one.
rpc GetPrimes(NumberRequest) returns (stream PrimeResponse);
```


### Client Streaming RPC

The client sends a sequence of messages to the server using a stream. Once the client has finished writing the messages, it waits for the server to read them all and return a single response.

* **Communication Flow:** Many requests -> One response.
* **Best For:** Scenarios where the client needs to send a large amount of data, such as uploading a file in chunks or sending a continuous series of IoT sensor readings for the server to process and aggregate.
* **Proto Syntax:** The `stream` keyword is used on the request type.

```proto
// Client streams many data points, server returns a summary.
rpc CalculateAverage(stream DataPoint) returns (AverageResponse);
```


### Bidirectional Streaming RPC

Both the client and server send a sequence of messages using a read-write stream. The two streams operate independently, so the client and server can read and write in any order they like.

* **Communication Flow:** Many requests <-> Many responses, asynchronously.
* **Best For:** Fully interactive, real-time communication. This is perfect for applications like a chat service, a collaborative document editor, or a live support session.
* **Proto Syntax:** The `stream` keyword is used on both the request and response types.

```proto
// A full-duplex conversation, like a chat service.
rpc Chat(stream ChatMessage) returns (stream ChatMessage);
```

# Scalability of Grpc

gRPC is highly scalable because its server-side architecture is fundamentally asynchronous, allowing it to handle a large number of concurrent requests without blocking threads. This efficiency is complemented by the client's ability to choose between synchronous or asynchronous calls, providing flexibility to optimize for different application needs.

### Server-Side Asynchronous Architecture

The core of gRPC's scalability lies in its non-blocking, asynchronous server model. When a server receives a request, it can begin processing it and then handle other incoming requests without waiting for the first one to complete.

* **Non-Blocking I/O:** The server does not lock up a thread while waiting for I/O operations (like database queries or calls to other services) to finish. Instead, it can use that thread to service other requests.
* **Parallel Processing:** This model allows a single server instance to manage thousands of concurrent connections and requests in parallel with high efficiency and minimal resource consumption.
* **Built-in Asynchrony:** In .NET, all gRPC service methods are `async` by default, encouraging developers to write scalable, non-blocking code from the start. For example, a service implementation returns a `Task<T>`, signaling that the work is asynchronous.

```csharp
// The 'async' and 'Task' in the method signature are central to the scalable design.
public override async Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
{
    // The server can await other long-running operations here without blocking.
    await Task.Delay(100); // Represents an async database call or another I/O task.
    
    return new HelloReply { Message = "Hello " + request.Name };
}
```


### Client-Side Calling Models

On the client side, developers have the freedom to choose the calling pattern that best fits their application's logic.

* **Asynchronous Calls:** This is the recommended approach. The client makes a request and can continue executing other code while waiting for the response. This is crucial for responsive user interfaces and efficient background processing. In C\#, this is done using the `async` and `await` keywords.

```csharp
// Asynchronous call: The application doesn't freeze while waiting.
var reply = await client.SayHelloAsync(new HelloRequest { Name = "Nishant" });
// The code resumes here only after the response is received.
```

* **Synchronous Calls:** The client can also make a blocking call. When a synchronous call is made, the application's thread will pause and wait until the server's response is received. This can be simpler for scripts or console applications where the logic is strictly sequential.

```csharp
// Synchronous call: This line will block the thread until the call completes.
var reply = client.SayHello(new HelloRequest { Name = "Nishant" });
// The code only proceeds after the response is received.
```

# Security in Grpc and Interceptors in Grpc

gRPC provides a secure communication framework by combining binary serialization, mandatory transport-level encryption (TLS), and a flexible interceptor model for authentication. This layered approach ensures data is protected both from casual inspection and from network eavesdropping, while also allowing for robust access control.

### Binary Serialization

The first, and most basic, layer of security comes from gRPC's use of Protocol Buffers (Protobuf).

* Because Protobuf serializes data into a compact binary format, the messages sent over the network are not human-readable like JSON or XML.
* This provides a layer of obscurity that prevents casual snooping. However, this is **not** true encryption; anyone with access to the `.proto` file definition can still decode the binary messages.


### Transport Layer Security (TLS)

This is the most critical security feature of gRPC. It provides strong encryption for data in transit, preventing man-in-the-middle attacks.

* gRPC is designed to work over HTTP/2, and it strongly advocates for using TLS to secure the connection. In fact, many client libraries and browsers will require a secure connection.
* TLS encrypts the entire communication stream between the client and the server. An attacker on the network can see that communication is happening, but they cannot read the content of the messages.
* In .NET, configuring TLS is straightforward. The server is typically configured to use HTTPS, and the client simply connects to the `https` endpoint.

**Client-Side TLS Configuration (C\#):**

```csharp
// The "https" scheme enables a secure TLS connection by default.
// The channel will automatically handle the TLS handshake with the server.
var channel = GrpcChannel.ForAddress("https://localhost:7001");
var client = new Greeter.GreeterClient(channel);
```


### Interceptors for Authentication and Authorization

While TLS protects data *in transit*, it doesn't control *who* is allowed to call your API. This is where interceptors come in.

* Interceptors are middleware that can intercept incoming requests on the server (or outgoing requests on the client). You can use them to implement custom logic, such as authentication and authorization.
* A common pattern is for the client to attach a token (like a JWT) to the metadata of a request. The server-side interceptor then inspects this token to validate the user's identity (**authentication**) and check if they have permission to call the requested method (**authorization**).

**Example of a Server-Side Authentication Interceptor (C\#):**

```csharp
public class AuthInterceptor : Interceptor
{
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation)
    {
        // Example: Check for an "authorization" header.
        var authHeader = context.RequestHeaders.FirstOrDefault(h => h.Key == "authorization");

        if (authHeader == null || !IsValidToken(authHeader.Value))
        {
            // If the token is missing or invalid, reject the call.
            throw new RpcException(new Status(StatusCode.Unauthenticated, "Invalid token"));
        }

        // If authenticated, continue to the actual service method.
        return await continuation(request, context);
    }

    private bool IsValidToken(string token)
    {
        // Add your actual token validation logic here.
        return !string.IsNullOrEmpty(token);
    }
}
```

# gRPC vs REST

While gRPC and REST can both be used to build APIs, they are designed with different philosophies; gRPC prioritizes performance, strict contracts, and streaming capabilities through HTTP/2, whereas REST focuses on simplicity, platform independence, and a standardized resource-oriented approach over HTTP/1.1. Choosing between them depends on the specific requirements of your application, as there is no single "better" option for all use cases.

The key differences can be summarized in a comparison:


| Feature | gRPC | REST API |
| :-- | :-- | :-- |
| **Protocol** | Built on **HTTP/2**. It leverages features like multiplexing, header compression, and bidirectional streaming natively. | Primarily uses **HTTP/1.1**, which is less performant and limited to a request-response model. It can be run over HTTP/2, but it's not the default. |
| **Payload Format** | Uses **Protocol Buffers (Protobuf)**, a strongly-typed, binary format that is compact and fast to parse. | Typically uses **JSON**, a human-readable text format that is more verbose and slower to parse. |
| **Schema \& Contracts** | **Contract-first**. The API contract is strictly defined in a `.proto` file. This ensures type safety and a single source of truth. | **Flexible/Schemaless**. While standards like OpenAPI exist to define contracts, the protocol itself does not enforce a schema. |
| **Communication Patterns** | Supports **Unary**, **Server Streaming**, **Client Streaming**, and **Bidirectional Streaming** calls out of the box. | Fundamentally limited to the **Unary** (request-response) pattern. |
| **API Design Style** | **Action-oriented**. You define custom Remote Procedure Calls (RPCs) like `CreateUser(request)` or `GetOrderHistory(request)`. | **Resource-oriented**. You operate on resources using standard HTTP verbs like `POST /users` or `GET /orders`. |
| **Code Generation** | **Built-in**. The `.proto` file is used to automatically generate strongly-typed client stubs and server base classes in multiple languages. | **Not built-in**. Relies on external tools like Swagger/OpenAPI generators to create client SDKs. |

### When to Choose Which

* **Choose gRPC when:**
    * Performance and low latency are critical, especially for internal microservice-to-microservice communication.
    * You need real-time communication or streaming data (e.g., live updates, large file uploads).
    * A strict, strongly-typed API contract is beneficial for ensuring consistency across different services and teams.
    * You are working in a polyglot environment and need efficient, auto-generated clients for various languages.
* **Choose REST when:**
    * You are building public-facing APIs that need to be easily accessible from any client, especially browsers (gRPC for web has limitations).
    * Simplicity, human-readability, and ease of debugging with common tools (like a browser or cURL) are top priorities.
    * The simple request-response model is sufficient for your application's needs.
    * You require a stateless, cacheable architecture, which is a core strength of REST's design.


gRPC simplifies API development by combining automatic code generation from `.proto` files with high-performance features like advanced streaming and robust security. This allows developers to focus on business logic rather than boilerplate communication code.

### Code Generation from Contracts

You define your services and message structures once in a `.proto` file, which acts as a contract. The gRPC tooling automatically generates strongly-typed server base classes and client stubs in your chosen language, eliminating the need to write the underlying communication logic yourself.

### Layered Security

gRPC provides multiple layers of security to protect your APIs.

* The data is serialized into a non-human-readable binary format, providing a basic level of obscurity.
* It is designed to use TLS (Transport Layer Security) for end-to-end encryption of data in transit, protecting against network snooping.
* It supports interceptors, which are middleware that can be used to implement custom authentication and authorization logic, such as validating access tokens.


### Advanced Streaming Capabilities

Leveraging HTTP/2, gRPC supports communication patterns beyond the simple request-response model.

* **Server Streaming:** A single client request can trigger a stream of multiple responses from the server, which is ideal for real-time updates or sending large datasets.
* **Client Streaming:** A client can send a stream of multiple messages to the server, which then returns a single response after processing them all.
* **Bidirectional Streaming:** Both the client and server can send messages to each other independently over a single, persistent connection, enabling fully interactive applications like chat services.


### Flexible API Design

Unlike REST APIs, which are structured around resources and standard HTTP verbs (GET, POST, DELETE), gRPC uses a Remote Procedure Call (RPC) approach. This gives you the freedom to define your API with custom, action-oriented methods that may not fit neatly into a traditional CRUD model, allowing for more specific and expressive API design.

# Setting up Grpc Project

Setting up a .NET gRPC project involves creating separate client and server projects, installing the necessary NuGet packages for gRPC functionality and code generation, and then configuring the project's build process to compile `.proto` files into C\# classes. This setup ensures that your API contract, defined in `.proto` files, is automatically translated into usable C\# code for both the client and server.

### Project Structure

The initial setup in Visual Studio is organized for a clear separation between the API definition, the server implementation, and the client application.

* **Solution:** A blank solution is created to contain all related projects and files.
* **Projects:** Two Console App projects are added to the solution: one named **Server** and another named **Client**.
* **Proto Folder:** A solution folder named `proto` is created at the root level. This folder will hold all the `.proto` files that define your gRPC services and messages.


### NuGet Dependencies

Three essential NuGet packages must be installed for both the client and server projects to enable gRPC functionality.

* **Grpc:** This is a metapackage that bundles all the core runtime libraries required for gRPC to function in C\#.
* **Grpc.Tools:** This package contains the protocol buffer compiler (`protoc`) and tools necessary to automatically generate C\# code from your `.proto` files during the build process.
* **Google.Protobuf:** This package provides the runtime libraries specifically for serializing and deserializing messages to and from Google's Protobuf binary format.


### Build Configuration (.csproj)

To integrate the code generation into the build process, you must manually edit the `.csproj` file of both the client and server. This tells the `Grpc.Tools` compiler where to find your `.proto` files and where to place the generated C\# code.

You add an `<ItemGroup>` to the project file with a `<Protobuf>` element.

```xml
  <ItemGroup>
    <Protobuf Include="..\proto\*.proto" GrpcServices="None" OutputDir="Models\" />
  </ItemGroup>
```

* **Include:** Specifies the path to the `.proto` files. `..\proto\*.proto` tells the compiler to look in the `proto` folder (one level up from the project directory) and use all files ending with `.proto`.
* **OutputDir:** Defines the directory where the generated C\# files will be placed. In this case, they will be put into a `Models` folder within each project. You must create this `Models` folder manually in both the client and server projects.

# Verifying for correctness

To verify that your gRPC project setup in .NET is correct, you create a simple `.proto` file and then build the project to confirm that the C\# code is generated automatically. This test ensures that the Protobuf compiler is correctly configured and that the build process is working as expected.

### 1. Create a Test `.proto` File

First, you create a minimal `.proto` file to act as a test case for the code generator. This file defines the basic structure of a gRPC service but contains no actual logic.

* In your solution's `proto` folder, create a new file named `dummy.proto`.
* Add the following content to the file:

```proto
syntax = "proto3";

// Defines the default namespace for the generated C# code.
package dummy;

// An empty message definition. This will generate a C# class.
message DummyMessage {
}

// An empty service definition. This will generate the client and server base classes.
service DummyService {
}
```


### 2. Build the Project and Verify Generation

After saving the `.proto` file, the next step is to build your client and server projects. The `Grpc.Tools` package you installed will automatically trigger the Protobuf compiler during this process.

1. **Build the Project:** Right-click on your **Client** project in Visual Studio's Solution Explorer and select **Build**. Repeat this for the **Server** project. The build should complete with a "Build succeeded" message and no errors.
2. **Show Generated Files:** By default, Visual Studio hides auto-generated files from the Solution Explorer. To see the files, you must enable this view:
    * Select the project (e.g., the **Client** project).
    * Click the **Show All Files** icon at the top of the Solution Explorer.
3. **Inspect the `Models` Folder:** After showing all files, you will see that the `Models` folder in both your client and server projects now contains two generated C\# files:
    * **`Dummy.cs`:** This file contains the C\# class corresponding to the `DummyMessage` you defined.
    * **`DummyGrpc.cs`:** This file contains the auto-generated code for the `DummyService`, including the `DummyService.DummyServiceClient` (for the client to use) and the `DummyService.DummyServiceBase` (for the server to inherit from).

If you see these files generated successfully in both projects, your gRPC project setup is correct and you can proceed with implementing your services.

# Setting up the Server

To set up a basic gRPC server in .NET, you instantiate the `Grpc.Core.Server` class, configure it to listen on a specific host and port, and implement logic to start it and shut it down gracefully. This boilerplate code creates a running server that is ready to have services registered on it.

The fundamental code for a gRPC server involves three main parts: server configuration, startup, and shutdown, all typically handled within a `try-catch-finally` block to ensure robustness.

```csharp
using Grpc.Core;
using System;
using System.IO;

class Program
{
    const int Port = 50051;

    static void Main(string[] args)
    {
        Server server = null;

        try
        {
            // 1. Configure the server instance.
            server = new Server
            {
                // Services will be added here later.
                // For now, we only define where the server should listen.
                Ports = { new ServerPort("localhost", Port, ServerCredentials.Insecure) }
            };

            // 2. Start the server.
            server.Start();
            Console.WriteLine($"gRPC server listening on port {Port}");
            Console.WriteLine("Press any key to stop the server...");
            Console.ReadKey(); // Blocks the main thread to keep the server running.
        }
        catch (IOException e)
        {
            Console.WriteLine("Server failed to start: " + e.Message);
            throw;
        }
        finally
        {
            // 3. Ensure the server is shut down gracefully.
            if (server != null)
            {
                server.ShutdownAsync().Wait();
            }
        }
    }
}
```


### Breakdown of the Code

* **Server Configuration:** A new `Server` object is created. Its `Ports` property is configured with a `ServerPort` instance, which specifies:
    * **Host:** `"localhost"` means the server will only accept connections from the local machine.
    * **Port:** The port number it will listen on (e.g., `50051`).
    * **Credentials:** `ServerCredentials.Insecure` is used for simplicity, meaning the connection will not use TLS encryption.
* **Server Startup:** The `server.Start()` method starts the server and begins listening for incoming client connections. The `Console.ReadKey()` call is a simple way to pause the main thread, keeping the console application alive while the server runs in the background.
* **Error Handling:** The startup process is wrapped in a `try-catch` block. If the specified port is already in use or another issue prevents the server from starting, a `System.IO.IOException` is thrown, which is caught to provide a clear error message.
* **Graceful Shutdown:** The `finally` block ensures that the server is always shut down properly, even if an error occurs.
    * `server.ShutdownAsync()` initiates the shutdown process.
    * `.Wait()` is called on the returned `Task` to block the main thread and wait for the shutdown to complete before the application exits. This is a common pattern in console applications.

# Setting up the Client

To create a gRPC client in .NET, you need to establish a connection to the server using a `Channel` and then use that channel to create an instance of your auto-generated client stub. This setup provides the foundation for making RPC calls to the server.

The boilerplate code for a basic client involves creating the channel, using it, and then shutting it down properly.

```csharp
using Grpc.Core;
using System;
using System.Threading.Tasks;

class Program
{
    const string Target = "localhost:50051";

    static async Task Main(string[] args)
    {
        Channel channel = null;
        try
        {
            // 1. Create a channel to connect to the server.
            // This specifies the server address and credentials.
            channel = new Channel(Target, ChannelCredentials.Insecure);

            // You can optionally wait for the connection to be established.
            await channel.ConnectAsync();
            Console.WriteLine("Client connected successfully.");

            // 2. Create a client instance using the channel.
            // Replace 'DummyService' with the name of your actual service.
            // var client = new DummyService.DummyServiceClient(channel);

            // 3. Make RPC calls using the client.
            // var response = await client.YourMethodAsync(new YourRequest());

            Console.WriteLine("Press any key to exit...");
            Console.ReadKey();
        }
        catch (Exception e)
        {
            Console.WriteLine("An error occurred: " + e.Message);
        }
        finally
        {
            // 4. Shut down the channel gracefully before exiting.
            if (channel != null)
            {
                await channel.ShutdownAsync();
            }
        }
    }
}
```


### Breakdown of the Client Code

* **Target Address:** A constant string defines the server's address (`"localhost"`) and port (`50051`) that the client will connect to.
* **Channel:** The `Grpc.Core.Channel` class represents the connection to a gRPC server.
    * It is instantiated with the target address and credentials. `ChannelCredentials.Insecure` is used here for simplicity, indicating a connection without TLS encryption.
    * The channel manages the underlying HTTP/2 connection, including connection pooling and multiplexing, making it an efficient and long-lived object.
* **Client Stub:** Once the channel is created, you use it to instantiate the auto-generated client class (e.g., `DummyService.DummyServiceClient`). This client object provides the methods you can call to communicate with the remote server.
* **Graceful Shutdown:** The `finally` block ensures that `channel.ShutdownAsync()` is always called. This closes the connection to the server cleanly before the application terminates. It's crucial to properly shut down the channel to release resources.


# grPC Unary

A **Unary RPC** is the most fundamental and common type of gRPC call, functioning as a standard request-response interaction. The client sends a single request message to the server, and the server processes it and returns a single response message. This pattern is directly comparable to a typical REST API call.

Due to its simplicity and familiarity, Unary RPC is the recommended starting point for most APIs. It is best suited for operations where the request and response payloads are relatively small and a streaming model is not required.

### Defining a Unary RPC in a `.proto` File

You define a Unary RPC within a service in your `.proto` file. The definition requires both a request message type and a response message type.

Notice the absence of the `stream` keyword, which signifies that it is a Unary call.

```proto
syntax = "proto3";

package greet;

// The service definition.
service Greeter {
  // A Unary RPC call named 'SayHello'.
  // It takes one 'HelloRequest' and returns one 'HelloReply'.
  rpc SayHello (HelloRequest) returns (HelloReply);
}

// The request message structure.
message HelloRequest {
  string name = 1;
}

// The response message structure.
message HelloReply {
  string message = 1;
}
```


### Server Implementation

On the server, you implement the Unary call by overriding the auto-generated method from the service's base class. The method takes the request object and the call context as parameters and returns a `Task` containing the response object.

```csharp
using Grpc.Core;
using System.Threading.Tasks;

// Inherit from the auto-generated Greeter.GreeterBase class.
public class GreeterService : Greeter.GreeterBase
{
    // Override the SayHello method to implement the server logic.
    public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
    {
        string result = $"Hello, {request.Name}";
        
        // Create the response object and return it wrapped in a Task.
        return Task.FromResult(new HelloReply { Message = result });
    }
}
```


### Client Usage

The client calls the remote Unary method as if it were a local asynchronous method on the auto-generated client stub.

```csharp
using Grpc.Net.Client;
using System;
using System.Threading.Tasks;

// Create a channel and the client stub.
var channel = GrpcChannel.ForAddress("https://localhost:7001");
var client = new Greeter.GreeterClient(channel);

// Create the request message.
var request = new HelloRequest { Name = "Nishant" };

// Call the remote method asynchronously and await the single response.
var reply = await client.SayHelloAsync(request);

Console.WriteLine("Greeting: " + reply.Message);
// Output: Greeting: Hello, Nishant
```

# Greet API Definition

To define a Unary gRPC API, you create a `.proto` file that specifies the service contract, including the RPC method and the message structures for its request and response. The gRPC tooling then uses this file to automatically generate the necessary C\# classes for both the server and client.

### 1. Defining the `.proto` Contract

The first step is to create a `greeting.proto` file. This file acts as the single source of truth for your API.

```proto
syntax = "proto3";

// Defines the default C# namespace for the generated code.
package greet;

// A message representing the core data.
message Greeting {
  string first_name = 1;
  string last_name = 2;
}

// The request message, which encapsulates the Greeting.
message GreetingRequest {
  Greeting greeting = 1;
}

// The response message.
message GreetingResponse {
  string result = 1;
}

// The service definition.
service GreetingService {
  // A Unary RPC method named 'Greet'.
  // It takes a GreetingRequest and returns a GreetingResponse.
  rpc Greet (GreetingRequest) returns (GreetingResponse);
}
```

In this contract:

* The `Greeting` message is a data model.
* The `GreetingRequest` wraps the `Greeting` message. This is a common pattern to keep request/response structures consistent, even though you could have placed `first_name` and `last_name` directly in `GreetingRequest`.
* The `Greet` RPC is defined as a Unary call because neither the request (`GreetingRequest`) nor the response (`GreetingResponse`) uses the `stream` keyword.


### 2. Understanding the Auto-Generated Code

After adding the `.proto` file and building your project, the `Grpc.Tools` package generates two key C\# files inside the `Models` folder: `Greeting.cs` and `GreetingGrpc.cs`.

* **`Greeting.cs`:** This file contains the C\# classes for your messages (`Greeting`, `GreetingRequest`, and `GreetingResponse`). These are essentially data transfer objects (DTOs) with properties corresponding to the fields you defined.
* **`GreetingGrpc.cs`:** This file contains the service infrastructure code. The two most important classes generated here are:
    * **`GreetingService.GreetingServiceBase`:** This is an `abstract` base class intended for the **server**. It contains a `virtual` method for each RPC you defined. To implement your service, you will create a class that inherits from `GreetingServiceBase` and overrides the `Greet` method.

```csharp
// Inside the auto-generated GreetingGrpc.cs file
public abstract partial class GreetingServiceBase
{
  // This is the method you will override on the server.
  public virtual global::System.Threading.Tasks.Task<global::Greet.GreetingResponse> Greet(global::Greet.GreetingRequest request, grpc::ServerCallContext context)
  {
    ...
  }
}
```

    * **`GreetingService.GreetingServiceClient`:** This is a concrete class intended for the **client**. You will instantiate this class on the client side to make calls to the remote `GreetingService`. It provides methods like `GreetAsync` that handle the underlying network communication for you.


# gRPC Unary Server Implementation

To implement a Unary gRPC service on the server, you create a class that inherits from the auto-generated `...ServiceBase` class, override the virtual method for your RPC, and then register this implementation with your server instance.

### 1. Implement the Service Logic

The first step is to create a new class that contains the actual business logic for your RPC method.

* Create a new C\# class (e.g., `GreetingServiceImpl.cs`).
* This class must inherit from the base class that was auto-generated from your `.proto` file (in this case, `GreetingService.GreetingServiceBase`).
* Inside this class, `override` the virtual method corresponding to your RPC (the `Greet` method).

```csharp
using Grpc.Core;
using Greet; // The namespace from your .proto file
using System.Threading.Tasks;

// Inherit from the auto-generated base class.
public class GreetingServiceImpl : GreetingService.GreetingServiceBase
{
    // Override the Greet method to provide the server-side implementation.
    public override Task<GreetingResponse> Greet(GreetingRequest request, ServerCallContext context)
    {
        // Access the data from the client's request.
        string firstName = request.Greeting.FirstName;
        string lastName = request.Greeting.LastName;

        // Create the response message.
        string result = $"Hello, {firstName} {lastName}";

        // Return the response wrapped in a completed task.
        return Task.FromResult(new GreetingResponse { Result = result });
    }
}
```


### 2. Register the Service with the Server

After implementing the service logic, you must "register" or "bind" it to your main `Server` object. This tells the gRPC server how to route incoming requests for the `GreetingService` to your implementation.

* Open your server's `Program.cs` file.
* Locate the `new Server(...)` instantiation.
* Add the `Services` property and use the static `BindService` method from the auto-generated service class.

```csharp
using Grpc.Core;
using Greet; // Namespace from your .proto file

// ...

// Inside your main server setup code
server = new Server
{
    // Add the Services property to register your implementation.
    Services = { GreetingService.BindService(new GreetingServiceImpl()) },
    Ports = { new ServerPort("localhost", Port, ServerCredentials.Insecure) }
};

server.Start();

// ...
```

By adding `Services = { GreetingService.BindService(new GreetingServiceImpl()) }`, you are instructing the server to use your `GreetingServiceImpl` class to handle any incoming calls for the `GreetingService`. Once these changes are made and the server is built and running, it is ready to accept and process `Greet` requests from a client.


# gRPC Client Implementation

To call a Unary gRPC method, you instantiate the auto-generated client stub, build the required request message, and then invoke the remote method as if it were a local function. The gRPC framework handles the underlying network communication, making the process feel seamless and intuitive.

This "magic" of RPC is that it abstracts away the network complexity, allowing you to focus on your application's logic.

Here is the complete client-side implementation for calling the `Greet` method:

```csharp
using Grpc.Core;
using Greet; // The namespace from your .proto file
using System;
using System.Threading.Tasks;

class Program
{
    const string Target = "localhost:50051";

    static async Task Main(string[] args)
    {
        Channel channel = null;
        try
        {
            // Establish the connection channel to the server.
            channel = new Channel(Target, ChannelCredentials.Insecure);
            await channel.ConnectAsync();
            Console.WriteLine("Client connected successfully.");

            // 1. Instantiate the auto-generated gRPC client.
            var client = new GreetingService.GreetingServiceClient(channel);

            // 2. Construct the request message object.
            // This must match the structure defined in the .proto file.
            var greeting = new Greeting
            {
                FirstName = "Nishant",
                LastName = "Sharma"
            };

            var request = new GreetingRequest { Greeting = greeting };

            // 3. Call the remote method asynchronously.
            // This looks like a local method call but is actually a network request.
            var response = await client.GreetAsync(request);

            // 4. Process the strongly-typed response from the server.
            Console.WriteLine("Server response: " + response.Result);

        }
        catch (Exception e)
        {
            Console.WriteLine("An error occurred: " + e.Message);
        }
        finally
        {
            // Ensure the channel is shut down cleanly.
            if (channel != null)
            {
                await channel.ShutdownAsync();
            }
            Console.ReadKey();
        }
    }
}
```


### How It Works: The RPC "Magic"

1. **Instantiate Client:** `new GreetingService.GreetingServiceClient(channel)` creates a client object that knows how to communicate with the `GreetingService` on the server specified by the `channel`.
2. **Build Request:** You create C\# objects (`Greeting`, `GreetingRequest`) that directly correspond to the `message` structures in your `.proto` file. This provides strong typing and compile-time safety.
3. **Call Method:** When you execute `await client.GreetAsync(request)`, the gRPC client library:
    * Serializes your `request` object into a compact Protocol Buffer binary format.
    * Sends this binary data as an HTTP/2 request to the server.
    * Waits for the server to process the request and send back a response.
    * Receives the binary response and deserializes it back into a `GreetingResponse` C\# object.
4. **Get Response:** The `response` variable is a fully-formed, strongly-typed `GreetingResponse` object. You can access its properties (like `response.Result`) directly, just as you would with any other C\# object.

To test this, you first run the server project, which will start listening. Then, you run this client project. The client will connect, send the request, print the server's response ("Server response: Hello, Nishant Sharma"), and then wait for a key press before exiting.


# gRPC Server Streaming

A **Server Streaming RPC** is a gRPC communication pattern where a client sends a single request and receives a stream of multiple response messages back from the server. This is made possible by HTTP/2 and is a powerful feature not available in traditional REST APIs.

This pattern is ideal for two main scenarios:

* **Real-Time Updates (Server Push):** When the server needs to push data to the client without the client repeatedly asking for it. Examples include live notifications, stock tickers, or progress updates for a long-running job.
* **Large Data Sets:** When the server needs to send a large amount of data (e.g., a multi-gigabyte file or a large database query result), it can break the data into smaller chunks and stream them to the client. This is more memory-efficient and resilient to network failures than sending one massive payload.


### Defining a Server Streaming RPC in a `.proto` File

You define a Server Streaming RPC by adding the **`stream`** keyword to the *response* type in your service definition.

```proto
syntax = "proto3";

package greet;

service GreetingService {
  // A Server Streaming RPC.
  // The client sends one request, and the server returns a stream of responses.
  rpc GreetManyTimes (GreetManyTimesRequest) returns (stream GreetManyTimesResponse);
}

message GreetManyTimesRequest {
  string first_name = 1;
  string last_name = 2;
}

message GreetManyTimesResponse {
  string result = 1;
}
```


### Server Implementation

On the server, the method signature changes. Instead of returning a `Task<T>`, the method is `async Task` and receives an `IServerStreamWriter<T>` object. You use this writer to send messages back to the client's stream.

```csharp
using Grpc.Core;
using Greet;
using System.Threading.Tasks;

public class GreetingServiceImpl : GreetingService.GreetingServiceBase
{
    public override async Task GreetManyTimes(
        GreetManyTimesRequest request, 
        IServerStreamWriter<GreetManyTimesResponse> responseStream, 
        ServerCallContext context)
    {
        Console.WriteLine("The server received the request: " + request.ToString());
        string firstName = request.FirstName;
        
        // Loop to send multiple responses back to the client.
        for (int i = 0; i < 10; i++)
        {
            var response = new GreetManyTimesResponse { Result = $"Hello, {firstName} - response #{i}" };

            // Send the message to the client's response stream.
            await responseStream.WriteAsync(response);
            await Task.Delay(200); // Simulate work
        }
    }
}
```


### Client Usage

On the client side, the call does not immediately return a single response. Instead, it returns a call object that contains a `ResponseStream`. You can then iterate over this stream asynchronously to process each message as it arrives from the server.

```csharp
using Grpc.Core;
using Greet;
using System.Threading.Tasks;

// Create the client stub.
var client = new GreetingService.GreetingServiceClient(channel);

// Create the request.
var request = new GreetManyTimesRequest { FirstName = "Nishant" };

// Make the call. This returns an AsyncServerStreamingCall object.
var call = client.GreetManyTimes(request);

// Use 'await foreach' to iterate through the stream of responses from the server.
await foreach (var response in call.ResponseStream.ReadAllAsync())
{
    // Process each response as it arrives.
    Console.WriteLine("Received from server: " + response.Result);
}

Console.WriteLine("Server has finished streaming.");
```

# API Definition

To define a Server Streaming RPC, you modify your `.proto` file by adding the `stream` keyword to the *return type* of your RPC method. This signals to the gRPC tooling that the server will send back multiple messages in response to a single client request.

### 1. Defining the RPC in the `.proto` File

You start by adding the new RPC definition to your existing `GreetingService` in the `greeting.proto` file. While you can reuse existing messages, it's good practice to create specific request and response messages for the new RPC to keep the APIs independent.

```proto
syntax = "proto3";
package greet;

// ... existing messages (Greeting, GreetingRequest, etc.) ...

// New messages for the streaming API
message GreetManyTimesRequest {
  Greeting greeting = 1;
}

message GreetManyTimesResponse {
  string result = 1;
}

service GreetingService {
  // Unary RPC (already defined)
  rpc Greet (GreetingRequest) returns (GreetingResponse);

  // Server Streaming RPC
  // The 'stream' keyword on the response type makes this a server streaming call.
  rpc GreetManyTimes (GreetManyTimesRequest) returns (stream GreetManyTimesResponse);
}
```


### 2. Understanding the Generated Server Code

After saving the `.proto` file and rebuilding the project, the `Grpc.Tools` compiler generates a new `virtual` method inside the `GreetingService.GreetingServiceBase` class. The signature of this method is different from a Unary RPC and is key to its implementation.

The auto-generated method signature will look like this:

```csharp
// This is the method you will override on the server.
public virtual Task GreetManyTimes(
    GreetManyTimesRequest request, 
    IServerStreamWriter<GreetManyTimesResponse> responseStream, 
    ServerCallContext context)
{
    // ...
}
```

Key differences from a Unary RPC method:

* **Return Type:** The method returns a `Task`, not a `Task<TResponse>`. The responses are not returned at the end of the method; they are sent during its execution.
* **`responseStream` Parameter:** A new parameter, `IServerStreamWriter<GreetManyTimesResponse> responseStream`, is provided. This is the object you will use to write response messages back to the client's stream asynchronously.

# Implementing the Server Streaming RPC

To implement a Server Streaming RPC, you override the auto-generated method in your service implementation class. The key is to use the provided `IServerStreamWriter<T>` object to send multiple messages back to the client asynchronously.

### Implementing the Server-Side Streaming Logic

You will add the implementation for `GreetManyTimes` within your existing `GreetingServiceImpl` class.

1. **Override the Method:** Use `public override` to create the implementation for the `GreetManyTimes` method. The method signature is provided by the base class.
2. **Make it `async`:** Add the `async` keyword to the method signature. This is necessary because you will be using `await` to send messages to the stream.
3. **Use the Response Stream:** Inside the method, use a loop or other logic to generate your responses. For each response, call `await responseStream.WriteAsync(response)` to send it to the client.

Here is the complete implementation within the `GreetingServiceImpl.cs` file:

```csharp
using Grpc.Core;
using Greet;
using System;
using System.Linq;
using System.Threading.Tasks;

public class GreetingServiceImpl : GreetingService.GreetingServiceBase
{
    // ... existing Unary Greet method ...

    // Implementation for the Server Streaming RPC.
    public override async Task GreetManyTimes(
        GreetManyTimesRequest request, 
        IServerStreamWriter<GreetManyTimesResponse> responseStream, 
        ServerCallContext context)
    {
        Console.WriteLine("The server received the request: " + request.ToString());

        // Extract data from the request.
        string firstName = request.Greeting.FirstName;
        string lastName = request.Greeting.LastName;

        // Use a loop to send multiple responses.
        foreach (var i in Enumerable.Range(1, 10))
        {
            string result = $"Hello, {firstName} {lastName} - Response #{i}";

            // Send a response message to the client's stream.
            await responseStream.WriteAsync(new GreetManyTimesResponse { Result = result });
            
            // You can add a delay to simulate work between messages.
            await Task.Delay(200); 
        }
    }
}
```


### Breakdown of the Implementation

* **`async Task`:** The method signature must be `async Task` because you are performing asynchronous stream writing. Unlike a Unary call, it does not return a `Task<TResponse>` because the responses are sent via the stream, not as a final return value.
* **`responseStream.WriteAsync()`:** This is the core of server streaming.
    * You call this method whenever you have a message ready to send to the client.
    * The `await` keyword ensures that the message is sent before the loop continues, but it does so without blocking the server's thread. This allows the server to remain responsive and handle other requests while streaming.
* **No Re-Registration Needed:** Since you are adding a new method to an existing service implementation class (`GreetingServiceImpl`) that is already registered in your server's `Program.cs`, you do not need to make any changes there. The server will automatically know how to route calls for `GreetManyTimes` to your new method.

# Streaming Server API Client Implementation

To call a Server Streaming RPC from a .NET client, you make a single request which returns a response stream. You then asynchronously iterate over this stream to process each message as it arrives from the server.

The modern and preferred way to consume a server stream in C\# is by using an `await foreach` loop, which simplifies the process of reading from the stream.

### Client-Side Implementation

Here is the complete client-side code in `Program.cs` for calling the `GreetManyTimes` streaming method.

```csharp
using Grpc.Core;
using Greet;
using System;
using System.Threading.Tasks;

class Program
{
    const string Target = "localhost:50051";

    // Make the Main method 'async Task' to use await.
    static async Task Main(string[] args)
    {
        Channel channel = null;
        try
        {
            channel = new Channel(Target, ChannelCredentials.Insecure);
            await channel.ConnectAsync();
            Console.WriteLine("Client connected successfully.");

            var client = new GreetingService.GreetingServiceClient(channel);
            
            // 1. Create the single request message.
            var request = new GreetManyTimesRequest
            {
                Greeting = new Greeting { FirstName = "Nishant", LastName = "Sharma" }
            };

            // 2. Call the server streaming method.
            // This does not return a single response, but a call object with a stream.
            using (var call = client.GreetManyTimes(request))
            {
                // 3. Use 'await foreach' to iterate over the response stream.
                // The loop will continue as long as the server is sending messages.
                await foreach (var response in call.ResponseStream.ReadAllAsync())
                {
                    // 4. Process each response message as it arrives.
                    Console.WriteLine("Received from server: " + response.Result);
                }
            }
            
            Console.WriteLine("Server has finished streaming.");
        }
        catch (Exception e)
        {
            Console.WriteLine("An error occurred: " + e.Message);
        }
        finally
        {
            if (channel != null)
            {
                await channel.ShutdownAsync();
            }
            Console.ReadKey();
        }
    }
}
```


### Breakdown of the Streaming Call

1. **Create Request:** As with a Unary call, you first construct the request object (`GreetManyTimesRequest`).
2. **Initiate Call:** When you call `client.GreetManyTimes(request)`, the client sends the request to the server but does not block. Instead, it immediately returns an `AsyncServerStreamingCall<T>` object. This object contains the `ResponseStream` that you will read from.
3. **Iterate with `await foreach`:** The `await foreach` loop is the cleanest way to handle the stream.
    * `call.ResponseStream.ReadAllAsync()` provides an asynchronous sequence of all the messages the server will send.
    * The loop will `await` the next message from the server. If a message is available, it is assigned to the `response` variable, and the loop body executes.
    * If the server is still processing, the client will wait asynchronously without blocking the thread.
    * The loop automatically terminates when the server closes the stream.

### Alternative `while` Loop (As shown in the transcript)

Before `await foreach` was introduced, the common pattern was a `while` loop with `MoveNext()`. This is functionally equivalent but more verbose.

```csharp
using (var call = client.GreetManyTimes(request))
{
    // Manually iterate through the stream.
    while (await call.ResponseStream.MoveNext())
    {
        // Access the current message in the stream.
        var response = call.ResponseStream.Current;
        Console.WriteLine("Received from server: " + response.Result);
    }
}
```

# gRPC Client Streaming
