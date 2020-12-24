<!-- TODO replace references to framework classes with links. -->
In this guide you will learn all basics that are necessary to install and use Agents.Net. Additionally while going through the guide you will learn about the basic concepts used in Agents.Net like agents, messages and so on.

# Concept
[[/images/Agents.Net.Concept.gif|Agents.Net Concept]]

The basic idea of the framework is this. Each agent does one thing (connects to a database, reads console input, verifies some values, ...). For that it needs specific information (location of the database, the raw console input, ...). Additionally it provides all the information it knows (the active database connection, single console arguments and their values, ...). All information are handled in for of messages. The agent is not concerned where the information comes from or who needs the information provided. Based on that idea alone the system will organize all agents automatically simply based on who needs a specific information which was provided.

# Installation
[[/images/InstallAgentsNet.gif|Install Agents.Net]]

To use the current release simply add it via NuGet:
```sh
dotnet add package Agents.Net
```
To use to latest version from master use the latest NuGet package from github:

 1. [Authenticating to github packages for this repository][github-package-auth]
 2. Add package via NuGet
```sh
nuget install Agents.Net -prerelease
```

# Scenario
[[/images/HelloWorldCommunity.png|Hello World Community]]

The image above shows the scenario that we are about to implement in this guide. The illustration of the agent community was generated with the [Agents.Net.Designer][designer-website] which is currently still in its early alpha state. In this guide we will not use the designer but implement the community ourselves.

The goal of the community is to print "Hello World" to the console. But it will not do it directly. Rather at the start there are two agents (`HelloAgent` and `WorldAgent`), which provide the two words for the console. The `ConsoleMessageJoiner` combines both words to the sentence "Hello World" and finally the `ConsoleMessageDisplayAgent` will print the message to the console and terminate the program.

# Implementation
<!-- Add symbol idea to implementation -->

In this chapter we will implement the above defined scenario.

## Preparation
1. Create a new .NET Core Console application named "HelloWorldApp"
2. In the directory of the HelloWorldApp.csproj execute the command
```sh
dotnet add package Agents.Net
```
3. Open the project in your favorite IDE

## Implementing the community
[[/images/ImplementHelloAgent.gif|Implementing HelloAgent]]

### Creating messages
Create the message classes `HelloConsoleMessage`, `WorldConsoleMessage` and `ConsoleMessageCreated` with the following content
```C#
public class <MessageName>: Message
{
    public <MessageName>(string message, Message predecessorMessage)
		: base(predecessorMessage)
    {
        Message = message;
    }

    public <MessageName>(string message, IEnumerable<Message> predecessorMessages)
		: base(predecessorMessages)
    {
        Message = message;
    }

    public string Message { get; }

    protected override string DataToString()
    {
        return $"{nameof(Message)}: {Message}";
    }
}
```
<details>
<summary><strong>What are messages?</strong></summary>
<p>
<!-- Add symbol for messages -->
Messages are the communication/data objects that are passed between agents. Agents never interact directly with each other. All messages - except the <code>InitializeMessage</code> - have one or more predecessor messages. These are the messages that led to the current instance. More on that later in an example. Each message can contain additional information beside their semantical one - meaning the information that is transfered by their type. In this example the messages have the <code>Message</code> property as an additional information. In the <code>DataToString</code> method the additional information are stringyfied. This is useful to have better logs - more on that later too.
</p>
</details>

### Creating Agents
1. Create the class `HelloAgent` with the following content
```C#
[Consumes(typeof(InitializeMessage))]
[Produces(typeof(HelloConsoleMessage))]
public class HelloAgent : Agent
{
    public HelloAgent(IMessageBoard messageBoard) : base(messageBoard)
    {
    }

    protected override void ExecuteCore(Message messageData)
    {
        OnMessage(new HelloConsoleMessage("Hello", messageData));
    }
}
```
<details>
<summary><strong>What are agents?</strong></summary>
<p>
<!-- Add symbol for agents-->
Agents are the acting objects in the system. All logic is contained within agents and only agents should execute any logic. They need specific information in form of messages. In this example the agent needs the <code>InitializeMessage</code> as a trigger to execute its code. Additionally agents produce messages about the logic that was executed, containing the data that was generated. In this case the agent produces a <code>HelloConsoleMessage</code> with the data "Hello".
</p>
</details>

2. Create the class `WorldAgent` with the following content
```C#
[Consumes(typeof(InitializeMessage))]
[Produces(typeof(WorldConsoleMessage))]
public class WorldAgent : Agent
{
    public WorldAgent(IMessageBoard messageBoard) : base(messageBoard)
    {
    }

    protected override void ExecuteCore(Message messageData)
    {
        OnMessage(new WorldConsoleMessage("World", messageData));
    }
}
```
<details>
<summary><strong>What is implicit parallel execution?</strong></summary>
<p>
<!-- Add symbol for parallel execution - maybe a highlighted graph-->
The agent framework allows for implicit parallel execution. In case of this scenario, the <code>HelloAgent</code> as well as the <code>WorldAgent</code> will react on the <code>InitializeMessage</code> that is send, when the message board starts. That means both agents can do their work parallel, although no code explicitly specifies that they can. The message board is designed in a way that these accidental potentials for parallel execution are used - meaning both agents will run parallel.
</p>
</details>

3. Create the class `ConsoleMessageJoiner` with the following content
```C#
[Consumes(typeof(WorldConsoleMessage))]
[Consumes(typeof(HelloConsoleMessage))]
[Produces(typeof(ConsoleMessageCreated))]
public class ConsoleMessageJoiner : Agent
{
    private readonly MessageCollector<HelloConsoleMessage, WorldConsoleMessage> collector;

    public ConsoleMessageJoiner(IMessageBoard messageBoard) : base(messageBoard)
    {
        collector = new MessageCollector<HelloConsoleMessage, WorldConsoleMessage>(OnMessagesCollected);
    }

    private void OnMessagesCollected(MessageCollection<HelloConsoleMessage, WorldConsoleMessage> set)
    {
        OnMessage(new ConsoleMessageCreated($"{set.Message1.Message} {set.Message2.Message}", set));
    }

    protected override void ExecuteCore(Message messageData)
    {
        collector.Push(messageData);
    }
}
```
<details>
<summary><strong>How to safely consume more than one message?</strong></summary>
<p>
<!-- Add symbol for collector/joiner-->
The class above does consume two messages <code>HelloConsoleMessage</code> and <code>WorldConsoleMessage</code>. It is impossible to tell when an agent receives a specific message. It is possible to publish 1.000 messages at once. But the order in which they are executed is completely dependent on the whims of the <code>ThreadPool</code>. Additionally, it is possible that any agent object executes multiple messages parallel. Because of that it is important to be extra careful, when storing something as a state of an agent. Agents.Net comes with two helper classes for this case: <code>MessageCollector</code> and <code>MessageAggregator</code>. In this scenario we will only use the <code>MessageCollector</code> to safely collect the two consumed messages. Only when both messages were received, the passed action will be executed.
</p>
<p>
In this example we see the definition for the predecessor messages. In the first two agents above there was only one predecessor message - <code>InitializeMessage</code>. Now with the collector, the message has two predecessor message <code>HelloConsoleMessage</code> and <code>WorldConsoleMessage</code>. The predecessors are important, because the message domain is derived from the predecessors. Message domains are not scope of this guide.
</p>
</details>

4. Create the class `ConsoleMessageDisplayAgent` with the following content
```C#
[Consumes(typeof(ConsoleMessageCreated))]
public class ConsoleMessageDisplayAgent : Agent
{
    private readonly Action terminateAction;

    public ConsoleMessageDisplayAgent(IMessageBoard messageBoard, Action terminateAction) : base(messageBoard)
    {
        this.terminateAction = terminateAction;
    }

    protected override void ExecuteCore(Message messageData)
    {
        Console.WriteLine(messageData.Get<ConsoleMessageCreated>().Message);
        terminateAction();
    }
}
```
This agent prints the message that was generated by the `ConsoleMessageJoiner` to the actual console and afterwards terminates the program by executing the `terminateAction`. The `terminateAction` will later be passed to the agent.

### Gluing it all together
Here we will look at all the classes that are necessary to glue together all classes we created previously. For that we will not use a DI framework, as it is easier to show what we need to setup with this. Additionally we will configure [Serilog][serilog-website] to log the execution as this is important in order to "debug" Agents.Net.
1. Add Serilog to the project
```sh
dotnet add package Serilog
dotnet add package Serilog.Sinks.Async
dotnet add package Serilog.Sinks.File
dotnet add package Serilog.Formatting.Compact
```

2. Configure Serilog using the following code in the program's `main` method
```C#
//Setup logging
File.Delete("log.json");
Log.Logger = new LoggerConfiguration()
            .MinimumLevel.Verbose()
            .WriteTo.Async(l => l.File(new CompactJsonFormatter(), "log.json"))
            .CreateLogger();
```

This will ensure that all Agents.Net message are logged - by setting the minimum level to verbose. Additionally this ensures that the impact on the execution time is minimal.

3. Setup the agent community using the following code in the program's `main` method
```C#
//Setup community
using ManualResetEvent finishedEvent = new(false);
IMessageBoard messageBoard = new MessageBoard();
messageBoard.Register(new HelloAgent(messageBoard),
                      new WorldAgent(messageBoard),
                      new ConsoleMessageJoiner(messageBoard),
                      new ConsoleMessageDisplayAgent(messageBoard,
                                                     () => finishedEvent.Set()));
```

4. Write start code in the program's `main` method
```C#
//Run
messageBoard.Start();
```

5. Run the code
<!-- Gif of execution-->

# Further Resoures

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[github-package-auth]:https://docs.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-dotnet-cli-for-use-with-github-packages#authenticating-to-github-packages
[designer-website]:https://github.com/agents-net/agents.net.designer
[serilog-website]:https://github.com/serilog/serilog