<!-- TODO replace references to framework classes with links. -->
In this guide you will learn all basics that are necessary to install and use Agents.Net. Additionally while going through the guide you will learn about the basic concepts used in Agents.Net like agents, messages and so on.

# Contents
- [Concept](#concept)
- [Installation](#installation)
- [Scenario](#scenario)
- [Implementation](#implementation)
  * [Preparation](#preparation)
  * [Implementing the community](#implementing-the-community)
    + [Creating messages](#creating-messages)
    + [Creating Agents](#creating-agents)
  * [Gluing it all together](#gluing-it-all-together)
  * [Execute the program](#execute-the-program)
- [Further Resources](#further-resources)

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
[[/images/Implementation.png|Implemenetation]]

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
[[/images/HelloWorldMessages.png|Hello World Messages]]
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
<p><img src="https://github.com/agents-net/agents.net/wiki/images/Message.png"></p>
<p>
Messages are the communication/data objects that are passed between agents. Agents never interact directly with each other. All messages - except the <code>InitializeMessage</code> - have one or more predecessor messages. These are the messages that led to the current instance. More on that later in an example. Each message can contain additional information beside their semantical one - meaning the information that is transfered by their type. In this example the messages have the <code>Message</code> property as an additional information. In the <code>DataToString</code> method the additional information are stringyfied. This is useful to have better logs - more on that later too.
</p>
</details>

### Creating Agents
[[/images/HelloWorldAgents.png|Hello World Agents]]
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
<p><img src="https://github.com/agents-net/agents.net/blob/master/images/logo.png" width="100" height="100" alt="Agents.Net Logo"></p>
<p>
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
<p><img src="https://github.com/agents-net/agents.net/wiki/images/ParallelExecution.png"></p>
<p>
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
<p><img src="https://github.com/agents-net/agents.net/wiki/images/Collector.png"></p>
<p>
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

## Gluing it all together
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

## Execute the program
[[/images/ExecuteHelloWorld.gif|Executing Hello World]]

<details>
<summary><strong>Look into the execution log</strong></summary>
<p>
Here is the execution log that was generated for the execution of the implemented HelloWorldApp:
</p>
<div class="highlight highlight-source-json"><pre>{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8534304Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>WorldAgent<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Executing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>25ca3340-69c0-44b5-a538-0d97299499ec<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>InitializeMessage<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>c163f51a-c19b-42a3-aede-585186324d32<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span><span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}
{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8534661Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>HelloAgent<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Executing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>c531c6be-d4e0-421c-9bbb-6d64a5f5d7b6<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>InitializeMessage<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>c163f51a-c19b-42a3-aede-585186324d32<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span><span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}
{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8586857Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>WorldAgent<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Publishing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>25ca3340-69c0-44b5-a538-0d97299499ec<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>WorldConsoleMessage<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ca73e3bf-c380-4753-b7a8-987fca8ab56d<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[<span class="pl-s"><span class="pl-pds">"</span>c163f51a-c19b-42a3-aede-585186324d32<span class="pl-pds">"</span></span>],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Message: World<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}
{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8587656Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>HelloAgent<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Publishing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>c531c6be-d4e0-421c-9bbb-6d64a5f5d7b6<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>HelloConsoleMessage<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>78d499a5-c1fc-4ab2-9eec-b882617e1994<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[<span class="pl-s"><span class="pl-pds">"</span>c163f51a-c19b-42a3-aede-585186324d32<span class="pl-pds">"</span></span>],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Message: Hello<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}
{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8589578Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ConsoleMessageJoiner<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Executing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>961faab4-f394-4f70-83d2-79d5117e160d<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>WorldConsoleMessage<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ca73e3bf-c380-4753-b7a8-987fca8ab56d<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[<span class="pl-s"><span class="pl-pds">"</span>c163f51a-c19b-42a3-aede-585186324d32<span class="pl-pds">"</span></span>],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Message: World<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}
{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8589626Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ConsoleMessageJoiner<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Executing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>961faab4-f394-4f70-83d2-79d5117e160d<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>HelloConsoleMessage<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>78d499a5-c1fc-4ab2-9eec-b882617e1994<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[<span class="pl-s"><span class="pl-pds">"</span>c163f51a-c19b-42a3-aede-585186324d32<span class="pl-pds">"</span></span>],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Message: Hello<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}
{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8657758Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ConsoleMessageJoiner<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Publishing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>961faab4-f394-4f70-83d2-79d5117e160d<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ConsoleMessageCreated<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ec45ddf5-2baf-4062-8e22-78f3c498fc05<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[<span class="pl-s"><span class="pl-pds">"</span>78d499a5-c1fc-4ab2-9eec-b882617e1994<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>ca73e3bf-c380-4753-b7a8-987fca8ab56d<span class="pl-pds">"</span></span>],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Message: Hello World<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}
{<span class="pl-s"><span class="pl-pds">"</span>@t<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>2020-12-24T17:52:51.8659039Z<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@mt<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>{@log}<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>@l<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Verbose<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>log<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Agent<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ConsoleMessageDisplayAgent<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Executing<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>AgentId<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>67adf5b1-d286-4e3f-9069-07264fafac32<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Message<span class="pl-pds">"</span></span>:{<span class="pl-s"><span class="pl-pds">"</span>Name<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ConsoleMessageCreated<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Id<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>ec45ddf5-2baf-4062-8e22-78f3c498fc05<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Predecessors<span class="pl-pds">"</span></span>:[<span class="pl-s"><span class="pl-pds">"</span>78d499a5-c1fc-4ab2-9eec-b882617e1994<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>ca73e3bf-c380-4753-b7a8-987fca8ab56d<span class="pl-pds">"</span></span>],<span class="pl-s"><span class="pl-pds">"</span>Domain<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>3cf6acc6-a852-4c2e-a688-b247a94987eb<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Data<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>Message: Hello World<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>Child<span class="pl-pds">"</span></span>:<span class="pl-c1">null</span>,<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>MessageLog<span class="pl-pds">"</span></span>},<span class="pl-s"><span class="pl-pds">"</span>$type<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>AgentLog<span class="pl-pds">"</span></span>}}</pre></div>
<p>
This view is optimized for speed as even a short "Hello World" will produce quite a bit of logging. To make is easier to read the <a href="https://github.com/agents-net/agents.net.logviewer">Agents.Net.LogViewer</a> was created. The log viewer is still in its early alpha state. Still it is possible to use. Here is what the log would look like in the log viewer:
</p>
<p><img src="https://github.com/agents-net/agents.net/wiki/images/HelloWorldLogViewer.gif"></p>
</details>

# Further Resources

* read the [API Documentation][api-doc]
* take a look at the [BDD styled showcase tests][bdd-use-cases]
* ask a question in a new [discussion][agents-net-discussion]
* contact us via [email][mail-list]
* try and learn ;-)

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[github-package-auth]:https://docs.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-dotnet-cli-for-use-with-github-packages#authenticating-to-github-packages
[designer-website]:https://github.com/agents-net/agents.net.designer
[serilog-website]:https://github.com/serilog/serilog
[logviewer-website]:https://github.com/agents-net/agents.net.logviewer
[api-doc]:https://agents-net.github.io/api/Agents.Net.html
[bdd-use-cases]:https://github.com/agents-net/agents.net/blob/master/src/Agents.Net.Tests/Features/CoreUseCases.feature
[agents-net-discussion]:https://github.com/agents-net/agents.net/discussions
[mail-list]:mailto:agents-net@googlegroups.com