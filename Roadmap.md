# Roadmap
Plan-belt is a set of planning/GIS/spatial analysis tools for anyone to use. 

## Near term (May - July 2023)
* Work with OMAD to refine synchro summary module, test on many different types of synchro outputs
* Build a front-end for synchro summary, perhaps house it with [TMC Lite](https://github.com/dvrpc/tmc_lite). Will behave similarly.
* For front-end, determine if internal or external. City might use it, but that requires more security and other considerations
* Conflate module: document and expand. 

## Midterm (July - September 2023)
* Census module: Decision: tidycensus wrapped in Python, or build out Census module using raw census API. New CTPP API also perhaps of use or to be incorporated.
* Isochrones module: refactor isochrone from new LTS repo or from network routing. Decision: network_routing (pandana network based) or simpler pg_routing command used in LTS repo?

## Long term (Beyond October 2023, less pressing)
* Automap: build module to automatically produce maps using QGIS api. Roll into command line tools. 
* Indesign or Scribus tools: module to generate Indesign templates with some ease, or based on formatted words docs. 
* Turn setback sonar into module
* Additional synchro / vissim tools, likely housed with TMC tool and SynchroSum tool. 


Key decisions: PG_routing: dvrpc to maintain a fork? A few of these depend on it

To be continued..



