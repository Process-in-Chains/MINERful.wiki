# A running example
Download from the [4TU datacenter website](http://data.4tu.nl/) the real-world event log of the [Business Process Intelligence Challenge (BPIC) 2012](http://www.win.tue.nl/bpi/2012/challenge). Let us consider this log to be saved under the path `logs/BPIC2012/financial_log.xes.gz`.

To run MINERful, we locate our command shell in the working directory, and launch `run-MINERful.sh` as follows.

```bash
./run-MINERful.sh --in-log logs/BPIC2012/financial_log.xes.gz --evt-class 'logspec' --support 0.95 --confidence 0.5 --interest-factor 0.125 --post-processing 'hierarchyconflictredundancydouble' --save-as-csv models/bpic2012-declarative-model.csv --save-as-xml models/bpic2012-declarative-model.xml --save-as-json models/bpic2012-declarative-model.json
```

The mandatory `--in-log` option locates the input event log. It should be in the XML-based [XES format](http://www.xes-standard.org/). The `--evt-class` option dictates whether to consider as classifiers for events the sole activity names (default), or the pattern specified within the event log itself (in this case, the junction of activity name and lifecycle transition). The default thresholds for support, confidence level and interest factor of the returned constraints are by default 0.95, 0.25, and 0.125, respectively, but can be modified with the `--support`, `--confidence-level`, and `--interest-factor` option. More information on these metrics and how they are computed can be found in the paper at [DOI:10.1145/2629447](http://doi.acm.org/10.1145/2629447). Some post-processing can be required to polish the returned set of constraints from redundancies or possible internal inconsistencies (the lower the thresholds, the higher their amount). Here we select the most effective and time consuming strategy, that is to say, the double-pass `hierarchyconflictredundancydouble`. The `--save-as-csv`, `save-as-xml` , and `save-as-json` state where the CSV, XML, and JSON versions of the discovered constraints should be saved. The CSV file should show something like this:

| Constraint | Template | Activation | Target | Support | Confidence level | Interest factor |
| -----------|----------|------------|--------|--------:|-----------------:|----------------:|
| AlternatePrecedence(A_PARTLYSUBMITTED+COMPLETE, A_ACCEPTED+COMPLETE) | AlternatePrecedence | A_ACCEPTED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 0.391 | 
| AlternatePrecedence(W_Completeren aanvraag+START, A_ACCEPTED+COMPLETE) | AlternatePrecedence | A_ACCEPTED+COMPLETE | W_Completeren aanvraag+START | 1 | 0.563 | 0.22 | 
| AlternatePrecedence(A_PARTLYSUBMITTED+COMPLETE, A_ACTIVATED+COMPLETE) | AlternatePrecedence | A_ACTIVATED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 0.172 | 
| AlternatePrecedence(A_PARTLYSUBMITTED+COMPLETE, A_APPROVED+COMPLETE) | AlternatePrecedence | A_APPROVED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 0.172 | 
| AlternatePrecedence(A_PARTLYSUBMITTED+COMPLETE, A_CANCELLED+COMPLETE) | AlternatePrecedence | A_CANCELLED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 0.214 | 
| AtMostOne(A_DECLINED+COMPLETE) | AtMostOne | A_DECLINED+COMPLETE |  | 1 | 0.583 | 0.34 | 
| NotSuccession(A_DECLINED+COMPLETE, W_Completeren aanvraag+START) | NotSuccession | A_DECLINED+COMPLETE | W_Completeren aanvraag+START | 1 | 0.563 | 0.328 | 
| AlternatePrecedence(A_PARTLYSUBMITTED+COMPLETE, A_FINALIZED+COMPLETE) | AlternatePrecedence | A_FINALIZED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 0.383 | 
| AlternatePrecedence(W_Completeren aanvraag+START, A_FINALIZED+COMPLETE) | AlternatePrecedence | A_FINALIZED+COMPLETE | W_Completeren aanvraag+START | 1 | 0.563 | 0.216 | 
| AtMostOne(A_PARTLYSUBMITTED+COMPLETE) | AtMostOne | A_PARTLYSUBMITTED+COMPLETE |  | 1 | 1 | 1 | 
| Succession(A_PREACCEPTED+COMPLETE, W_Completeren aanvraag+COMPLETE) | Succession | A_PREACCEPTED+COMPLETE | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.317 | 
| CoExistence(A_PREACCEPTED+COMPLETE, W_Completeren aanvraag+SCHEDULE) | CoExistence | A_PREACCEPTED+COMPLETE | W_Completeren aanvraag+SCHEDULE | 1 | 0.563 | 0.317 | 
| ChainResponse(A_PREACCEPTED+COMPLETE, W_Completeren aanvraag+SCHEDULE) | ChainResponse | A_PREACCEPTED+COMPLETE | W_Completeren aanvraag+SCHEDULE | 1 | 0.563 | 0.317 | 
| AlternatePrecedence(A_PARTLYSUBMITTED+COMPLETE, A_REGISTERED+COMPLETE) | AlternatePrecedence | A_REGISTERED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 0.172 | 
| Init(A_SUBMITTED+COMPLETE) | Init | A_SUBMITTED+COMPLETE |  | 1 | 1 | 1 | 
| ChainSuccession(A_SUBMITTED+COMPLETE, A_PARTLYSUBMITTED+COMPLETE) | ChainSuccession | A_SUBMITTED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 1 | 
| AlternatePrecedence(A_PARTLYSUBMITTED+COMPLETE, O_ACCEPTED+COMPLETE) | AlternatePrecedence | O_ACCEPTED+COMPLETE | A_PARTLYSUBMITTED+COMPLETE | 1 | 1 | 0.171 | 
| Precedence(W_Completeren aanvraag+START, O_CREATED+COMPLETE) | Precedence | O_CREATED+COMPLETE | W_Completeren aanvraag+START | 1 | 0.563 | 0.216 | 
| Precedence(W_Completeren aanvraag+START, O_SELECTED+COMPLETE) | Precedence | O_SELECTED+COMPLETE | W_Completeren aanvraag+START | 1 | 0.563 | 0.216 | 
| Precedence(W_Completeren aanvraag+START, O_SENT+COMPLETE) | Precedence | O_SENT+COMPLETE | W_Completeren aanvraag+START | 1 | 0.563 | 0.216 | 
| Precedence(W_Completeren aanvraag+COMPLETE, O_SENT_BACK+COMPLETE) | Precedence | O_SENT_BACK+COMPLETE | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.14 | 
| NotChainSuccession(W_Completeren aanvraag+COMPLETE, A_DECLINED+COMPLETE) | NotChainSuccession | W_Completeren aanvraag+COMPLETE | A_DECLINED+COMPLETE | 1 | 0.563 | 0.328 | 
| Precedence(W_Completeren aanvraag+START, W_Completeren aanvraag+COMPLETE) | Precedence | W_Completeren aanvraag+COMPLETE | W_Completeren aanvraag+START | 1 | 0.563 | 0.317 | 
| AtMostOne(W_Completeren aanvraag+SCHEDULE) | AtMostOne | W_Completeren aanvraag+SCHEDULE |  | 1 | 0.563 | 0.317 | 
| NotSuccession(W_Completeren aanvraag+START, A_PREACCEPTED+COMPLETE) | NotSuccession | W_Completeren aanvraag+START | A_PREACCEPTED+COMPLETE | 1 | 0.563 | 0.317 | 
| Response(W_Completeren aanvraag+START, W_Completeren aanvraag+COMPLETE) | Response | W_Completeren aanvraag+START | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.317 | 
| Precedence(W_Completeren aanvraag+COMPLETE, W_Nabellen offertes+COMPLETE) | Precedence | W_Nabellen offertes+COMPLETE | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.216 | 
| Precedence(W_Completeren aanvraag+START, W_Nabellen offertes+SCHEDULE) | Precedence | W_Nabellen offertes+SCHEDULE | W_Completeren aanvraag+START | 1 | 0.563 | 0.216 | 
| Precedence(W_Completeren aanvraag+COMPLETE, W_Nabellen offertes+START) | Precedence | W_Nabellen offertes+START | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.215 | 
| Precedence(W_Completeren aanvraag+COMPLETE, W_Valideren aanvraag+COMPLETE) | Precedence | W_Valideren aanvraag+COMPLETE | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.138 | 
| Precedence(W_Completeren aanvraag+COMPLETE, W_Valideren aanvraag+SCHEDULE) | Precedence | W_Valideren aanvraag+SCHEDULE | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.14 | 
| Precedence(W_Completeren aanvraag+COMPLETE, W_Valideren aanvraag+START) | Precedence | W_Valideren aanvraag+START | W_Completeren aanvraag+COMPLETE | 1 | 0.563 | 0.138 | 

Alternatively, short names for options can be used:

```bash
./run-MINERful.sh -iLF logs/BPIC2012/financial_log.xes.gz -eC 'logspec' -s 0.95 -c 0.5 -i 0.125 -ppAT 'hierarchyconflictredundancydouble' -CSV models/bpic2012-declarative-model.csv -oMF models/bpic2012-declarative-model.xml -JSON models/bpic2012-declarative-model.json
