# Usage

You can run MINERful as a stand-alone software by [invoking the command shell scripts](#minerful-as-a-stand-alone-application-with-sh-files) or directly [running the JAR](#usage-examples-of-minerful-as-a-stand-alone-application-running-the-jar) with your Java installation. If you are a developer, you can include the JAR in your Java project and use [use the MINERful APIs](#minerful-apis).

## MINERful as a stand-alone application (with `.sh` files)
The easiest way to launch MINERful is to make use of the `.sh` files.
  - To launch the miner: `run-MINERful.sh`
  - To create synthetic logs: `run-MINERfulTracesMaker.sh`
  - To run tests (as we did for the evaluation sections of our papers): `test-launchers/*.sh`

Each of those launchers can be invoked with the `-h` parameter. An explanation of all possible parameters that can be passed is written there (beware, they are quite an amount so take your time). Depending on the case, some parameters are specified in the `.sh` files, whereas others are left free.
In case, feel free to modify the constants declared at the beginning of the script, so as to customise them.

The scripts that end with the `-unstable.sh` suffix do not launch MINERful via its JAR, but directly using bytecode files. In this way, we can immediately try the modified source code without overwriting the JAR version.
### Usage examples of MINERful as a stand-alone application (with `.sh` files)
- Mine an `XES` log file located in `/home/user/file.xes`:

      run-MINERful.sh -iLF '/home/user/file.xes' 

- Display the help screen:

      run-MINERful.sh -h
  
 Mine an `XES` log file located in `/home/user/file.xes` and export the discovered model in an `XML` file located in `/home/user/model-condec.xml`, formatted as Declare/ConDec. Set a support threshold of 0.95, a confidence level threshold of 0.25, and an interest factor threshold of 0.125 (if you have no idea what these parameters are about, check [this paper](http://doi.acm.org/10.1145/2629447) out):

      run-MINERful.sh -iLF '/home/user/file.xes' -condec '/home/user/model-condec.xml' -s 0.95 -c 0.25 -i 0.125
  
- Mine an `XES` log file located in `/home/user/file.xes`, with comprehensive debug lines

      run-MINERful.sh -d all -iLF '/home/user/file.xes' 
  
- Mine an `XES` log file located in `/home/user/file.xes`, with comprehensive debug lines. Let results be exported in a `CSV` file located in `/home/user/output.csv`:

      run-MINERful.sh -d all -iLF '/home/user/file.xes' -CSV '/home/user/output.csv'
    
- Mine an `XES` log file located in `/home/user/file.xes`, with comprehensive debug lines. Set a support threshold of 0.95, a confidence level threshold of 0.25, and an interest factor threshold of 0.125 (if you have no idea what these parameters are about, check [this paper](http://doi.acm.org/10.1145/2629447) out). Let results be exported in a `CSV` file located in `/home/user/output.csv`:

      run-MINERful.sh -d all -iLF '/home/user/file.xes' -CSV '/home/user/output.csv' -s 0.95 -c 0.25 -i 0.125

### Usage examples of MINERful as a stand-alone application (running the JAR)

This is a little bit trickier, but necessary, in case you have a Microsoft Windows system.
From your prompt, type:

      java -jar MINERful.jar minerful.<LAUNCHER_CLASS> -h

where the LAUNCHER_CLASS can be either `MinerFulMinerStarter` to launch the miner, or `MinerFulTracesMakerStarter` to launch the builder of synthetic logs.

The `-h` parameter appended at the end of the prompt shows and explains the parameters you can pass. They are exactly the same as the Linux/MacOS version.

## MINERful APIs
For advanced users: You can use MINERful as a Java package and integrate it with your software! Check out the [minerful.examples.api](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api) source code to see some examples.
In particular:
- [discovery.MinerFulObserverInvokerOnXesFile](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/discovery/MinerFulObserverInvokerOnXesFile.java)  demonstrates how to invoke the MINERful miner as an API, and subsequently observe the changes that are applied to the process model in a [publish/subscribe](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) fashion. Lastly, the model is saved as a Declare Map file.
- [discovery.MinerFulCallerOnStringFile](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/discovery/MinerFulCallerOnStringFile.java) demonstrates how to call MINERful to discover a process model out of strings saved on a file.
- [io.FromDeclareMapToJSONandXMLandCSV](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/io/FromDeclareMapToJSONandXMLandCSV.java) demonstrates how to call MINERful to load a process model stored as a Declare map XML file, and then store it converted into MINERful XML, CSV, and JSON formats.
- [logmaking.FromCharactersProcessModelToLog](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/logmaking/FromStringsProcessModelToLog.java) demonstrates how to generate XES logs starting from the definitions of new constraints. It can be interesting also because it shows how to create a process model on the fly.
- [logmaking.FromStringsProcessModelToLog](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/logmaking/FromStringsProcessModelToLog.java) demonstrates how to generate XES logs starting from the definitions of constraints exerted on activities identified by single characters (more or less the same as above).
- [logmaking.FromDeclareMapToLog](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/logmaking/FromDeclareMapToLog.java) demonstrates how to generate XES logs from an existing Declare map XML file. It is worth to see how to convert process models from the Declare Maps Miner format, for those who used that tool in [ProM](http://www.promtools.org).
- [logmaking.FromJsonProcessModelToLog](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/logmaking/FromJsonProcessModelToLog.java) demonstrates how to generate XES logs starting with the definitions of constraints specified with [JSON](http://www.json.org/) objects.
- [simplification.MinerFulSimplificationInvokerOnDeclareMapFile](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/simplification/MinerFulSimplificationInvokerOnDeclareMapFile.java) demonstrates how to load a Declare Map file as a process model, then run the simplification engine of MINERful to remove the redundant constraints.