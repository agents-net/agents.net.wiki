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
1. Create the class `HelloConsoleMessage` with the following content
```C#
public class HelloConsoleMessage : Message
{
    public HelloConsoleMessage(string message, Message predecessorMessage)
		: base(predecessorMessage)
    {
        Message = message;
    }

    public HelloConsoleMessage(string message, IEnumerable<Message> predecessorMessages)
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
Messages are the communication/data objects that are passed between agents. Agents never interact directly with each other. All messages - except the <code>InitializeMessage</code> - have one or more predecessor messages. These are the messages that lead to actual instance. More on that later in an example. Each message can contain additional information beside their semantical one - meaning the information that is transfered by their type. In this example the <code>HelloConsoleMessage</code> has the <code>Message</code> property as an additional information. In the <code>DataToString</code> method the additional information are stringified. This is useful to have better logs - more on that later too.
</p>
</details>

2. Create the class `WorldConsoleMessage` with the following content
```C#
public class WorldConsoleMessage : Message
{
    public WorldConsoleMessage(string message, Message predecessorMessage)
        : base(predecessorMessage)
    {
        Message = message;
    }

    public WorldConsoleMessage(string message, IEnumerable<Message> predecessorMessages)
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

3. Create the class `ConsoleMessageCreated` with the following content
```C#
public class ConsoleMessageCreated : Message
{
    public ConsoleMessageCreated(string message, Message predecessorMessage)
		: base(predecessorMessage)
    {
        Message = message;
    }

    public ConsoleMessageCreated(string message, IEnumerable<Message> predecessorMessages)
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
Agents are the acting objects in the system. All logic is contained within agents and only agents should execute any logic. They need specific information in form of messages. In this example the agent needs the <code>InitializeMessage</code> as a trigger to execute its code. Additionally agents produce messages about the logic that was executed, containing the data that was generated. In this case the agent produces a <code>HelloConsoleMessage</code> with the data "Hello".
</p>
</details>

World Message -> Parallel execution.
ConsoleJoiner -> Best practices -> only one thing executed. Always mention all produced messages.

# Further Resoures

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[github-package-auth]:https://docs.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-dotnet-cli-for-use-with-github-packages#authenticating-to-github-packages
[designer-website]:https://github.com/agents-net/agents.net.designer