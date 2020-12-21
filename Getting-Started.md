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

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[github-package-auth]:https://docs.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-dotnet-cli-for-use-with-github-packages#authenticating-to-github-packages