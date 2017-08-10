## How to enable the Type Provider: 


You only need to build the project as to obtain a compiled version of the provider 
(Sast.dll). You need that in order to reference the type provider. 
Hence, open ScribbleGenerativeTypeProvider and build the solution. 
We use nuget package manager and it will install all needed packages.
In Visual Studio, click Tools > Extension and Updates.

**Prerequisites**: NuGet Package Manager for Visual Studio
Navigate to Tools/Online, then search for "NuGet Package Manager for Visual Studio" and click Download.
If you have a problem with the packages, all needed packages are in packet.references (Click Manag). 


How to use the type Provider: 
Option: ScribbleSource.FILE
as a first parameter give a file containing an fsm obtained from projecting the protocol

Option: ScribbleSource.LocalExecutable
This option uses a local intallation of Scribble. 
In the config file, you need to specify the path to scribble.bat file (that runs the local version of Scribble and resturns and fsm)
 
Option: ScribbleSource.WebAPI
Uses the online version of Scribble. 
You need to statr locally a web service that connects to it. 

Download: 
https://github.com/Lleutch/ScribbleApi
and from teh command line run the command : 
    `.\local.cmd` 
## Prerequisites: curl

There are example files in the Example folder
Let’s look at the Fibonacci example: 
First, specify the path to the ScribbleGenerativeTypeProvider.dll
For example, #r "../../src/Sast/bin/Debug/Sast.dll"
Then instantiate the type provider: 

