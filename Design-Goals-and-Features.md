Our NextGen data processing application POC should have the following design goals and features:

Design Goals
* Easy maintenance
* Near 1=1 mapping rule to code function, generic & feed specific
* Clean separation between re-usable & generic framework and application
* Simple source, mapping, target structure
  - Source will encapsulate join and filter rules
  - Mapping will contain the composition of generic and feed specific rules
  - Target will handle house keeping and other generic rules
* Data pipeline architecture that can operate with batch and streams

Features
* Logging
* Exception handling
* Data warning/error logging
* Lineage

