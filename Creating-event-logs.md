Using MINERful to create synthetic event logs
=========================

MINERful can be used also to create event logs that comply with a given declarative workflow specification.
There are two ways to do that: either via command line, or using MINERful as a Java package to be integrated in your software project.

# Creating event logs via command line

Suppose you have a declarative process specification as follows:
```JSON
{ name: "Scientific paper evaluation process",
  constraints: [
				 {template: "respondedexistence", parameters: [["Submit abstract"],["Write new paper"]]},
				 {template: "response", parameters: [["Submit paper"],["Send confirmation email"]]},
				 {template: "succession", parameters: [["Submit paper"],["Review paper"]]},
				 {template: "precedence", parameters: [["Review paper"],["Accept paper"]]},
				 {template: "notsuccession", parameters: [["Reject paper"],["Submit paper"]]},
				 {template: "notcoexistence", parameters: [["Accept paper"],["Reject paper"]]}
] }
```
Let us assume this file is saved in `/home/claudio/Desktop/exampleprocess.json`.
To generate an event log consisting of 2000 traces, the length of whose traces is between 2 and 24 tasks, and store it in [XES](http://www.xes-standard.org/) format in `/home/claudio/Desktop/examplelog.xes`, run the following command
```
run-MINERfulEventLogMaker.sh --input-model-file '/home/claudio/Desktop/exampleprocess.json' --input-model-encoding json  --size 2000 --minlen 2 --maxlen 24 --out-log-encoding xes --out-log-file '/home/claudio/Desktop/examplelog.xes'
```
The same result can be achieved with a short hand notation for passing parameters:
```
run-MINERfulEventLogMaker.sh -iMF '/home/claudio/Desktop/exampleprocess.json' -iME json -oLL 2000 -oLm 2 -oLM 24 -oLE xes -oLF '/home/claudio/Desktop/examplelog.xes'
```
The rationale for those abbreviations is that the parameter prefixes pertain to the context: `-iM` for the `i`nput `M`odel, `-oL` for the `o`utput (event) `L`og.
As usual, to have an overview of the parameters, their meaning and their default, you can run:
```
run-MINERfulEventLogMaker.sh -h
```
Indeed one can use other formats for the input process model (for instance, the native MINERful XML format, just out of a previous mining task) or the output log (for instance, the [MXML](http://www.processmining.org/logs/mxml) old process mining input format).
Because the event log is for all means and purposes a full-fledged [XES](http://www.xes-standard.org/) event log, you can run the discovery algorithm of MINERful to see what model comes out. This turns out to be very useful for testing purposes:
```
run-MINERful.sh -iLF '/home/claudio/Desktop/examplelog.xes'
```

# Creating event logs via API

- [logmaking.FromDeclareMapToLog](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/logmaking/FromDeclareMapToLog.java) demonstrates how to generate XES logs from an existing Declare map XML file. It is worth having a look at it to see how to convert process models from the Declare Maps Miner format, for those who used that tool in [ProM](http://www.promtools.org).
- [logmaking.FromJsonProcessModelToLog](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/logmaking/FromJsonProcessModelToLog.java) demonstrates how to generate XES logs starting with the definitions of constraints specified with [JSON](http://www.json.org/) objects.
- [simplification.MinerFulSimplificationInvokerOnDeclareMapFile](https://github.com/cdc08x/MINERful/tree/master/src/minerful/examples/api/simplification/MinerFulSimplificationInvokerOnDeclareMapFile.java) demonstrates how to load a Declare Map file as a process model, then run the simplification engine of MINERful to remove the redundant constraints.

# Publications

For more information on how the log generator works, or how it has been used, feel free to refer to the following publications:

  - Simulation of declarative models:

    Claudio Di Ciccio, Mario Luca Bernardi, Marta Cimitile, Fabrizio Maria Maggi: Generating Event Logs Through the Simulation of Declare Models. EOMAS@CAiSE 2015: 20-36
    - DOI: [10.1007/978-3-319-24626-0_2](https://doi.org/10.1007/978-3-319-24626-0_2)
    - Pre-print: [diciccio.net/claudio/preprints/DiCiccio-etal-EOMAS2015.pdf](http://diciccio.net/claudio/preprints/DiCiccio-etal-EOMAS2015.pdf)

  - Testing the sensitivity of constraints to noise:

    Claudio Di Ciccio, Massimo Mecella, Jan Mendling: The Effect of Noise on Mined Declarative Constraints. SIMPDA 2015: 1-24
    - DOI: [10.1007/978-3-662-46436-6_1](https://doi.org/10.1007/978-3-662-46436-6_1)
    - Pre-print: [diciccio.net/claudio/preprints/DiCiccio-etal-SIMPDApp2015-EffectofNoise.pdf](http://diciccio.net/claudio/preprints/DiCiccio-etal-SIMPDApp2015-EffectofNoise.pdf)