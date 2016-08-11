# Introduction

The database of official productions of the LHCb real data and simulated data. It includes meta data of the LHCb software stack and dependencies between the components.

# Use-cases

1. Storing information for simulation and the real data production. These information include software applications and versions that were used, configuration string, input files etc.
2. Graph mining, eg. identifying legacy (the most used) software.
3. Recommending the latest "strippings".
4. Data source for CERN analysis preservation (CAP) portal.
5. Search engine for processing passes and database tags.
6. Finding all components (dependencies) in the software stack that one needs in order to run an application.
7. Finding all applications that are supported by a low-level component.
8. Displaying and searching through all the LHCb projects.
9. Identifying obsolete software that should be archived.

# Implementation

Implemented in Neo4j 2.3.1