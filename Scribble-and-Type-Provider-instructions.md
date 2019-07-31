# How to install Scribble: 
* repo: https://github.com/rumineykova/scribble-java.git
  * branch: ext-annot

* build scribble 
`` mvn clean install -Dmaven.test.skip=true -Dlicense.skip ``
* Extract the lib folder from the zip provided in scribble-dist\target (All .jars should be in scribble-java\scribble-dist\target\lib folder)
* check your local maven repo: 
Note: The local maven repo will most likely be in ``C:\Users\{your-username}\.m2``

* add scribble to your path or set scribble as an environmental variable:  
  * name: scribble
  * path: the path to the scribblecass.bat file,  which is in the parent scribble-java directory (the path should include the file name)

# How to test that Scribble is working: 
Execute the following: 
`` %scribble% Scribble_file -ass ProtocolName -ass-fsm LocalRole -Z3 ``

For example: 
`` %scribble% Adder.scr -ass Adder -ass-fsm A -Z3 ``

# You do not need Scribble to test the type provider! 
The type provider works with either Scribble or with a local CSFM file.   
* Examples of such files can be found in the FSMs folder under every Example.  
For example: see Examples/Adder/FSM/FsmAsstC.txt (the file has a .dot representation of the CFSM for the role C)  
* To modify the type provider to work with a local file and not with Scribble modify:  
as a first argument gave the path to the FSM file (and not a path to a Scribble file).   
add/change the optional argument ``ScribbleSource``.    
 * for a FSM file it is should be:  `` ScribbleSource= ScribbleSource.File ``
 * the default option is (to work with a locally installed Scribble): 
`` ScribbleSource = ScribbleSource.LocalExecutable ``
                                              
# Using the Type Provider (generative):  
*  clone from: https://github.com/rumineykova/Sast
   * branch: master 
   * tag: beta  
* install dependencies: 
``.paket/paket.exe install ``
This should install all needed dependencies 

* build the project (with a debug option)
* you can test the code generation and execution by opening: 

``Examples/Adder/Scripts/AdderServer.fsx and  
Examples/Adder/Scripts/AdderClient.fsx ``

# Using the Type Provider (erased with events):
*  clone from: https://github.com/rumineykova/Sast
   * branch: events 
 
* install dependencies: 
``.paket/paket.exe install ``
This should install all needed dependencies 

* build the project (with a debug option)
* you can test the code generation and execution by opening: 

``Examples/Fibonacci/Scripts/FibClient.fsx ``

* Note that the script expects a config file (Examples/Fibonacci/Config/ConfigC.yaml)
below is an example content of such file: 

``` 
Partners:
    - Name: S
      IP: 127.0.0.1
      Port: 5005

LocalRole:
  Name: C
  IP: 127.0.0.1
  Port: 5006
```

* ``Examples/Fibonacci/Config/ConfigC.yaml`` is in the repository as an example. As a general practice such config files should not be added to the repository (please configure your .gitignore to account for that).