## Notes from the CERN Analysis Preservation/DASPOS/RECAST workshop  
February 2nd, 2016 at CERN

Agenda: 
https://github.com/cernanalysispreservation/analysispreservation.cern.ch/wiki/Joint-CERN-Analysis-Preservation-DASPOS-RECAST-workshop

Additional Materials (slides): 
https://indico.cern.ch/event/611389/

Attendees: Representatives from LHC experiments, CAP team, members from DASPOS and RECAST

## Notes
###Introduction 
* Reminder of the original use case: Preserving the analysis for later access and reuse. With researchers submitting content to CAP, it becomes an aggregator of analysis contents. Hence, use cases are extended for example to easier internal discoverability of analysis elements or better search functionalities. See [user stories](https://github.com/cernanalysispreservation/analysispreservation.cern.ch/wiki/User-Stories) for more details. 
* This mini workshop aimed at getting everyone involved onto the same page on what has been happening, see the latest prototype, give feedback and decide on the next steps
* The DASPOS project (presented by Mike Hildreth), consisting of a team of computer scientists, digital librarians and members of the scientists community, has been working very closely with CAP and RECAST recently. The focus has been on metadata aspects (i.e. Ontologies) and the reuse part (with Umbrella and RECAST). Another phase will focus on the integration of CAP into the research workflow, i.e. build connectors to it. 
* RECAST collaborates closely with CAP to build the “reuse” part of the CAP environment (see details below)
* Work on CERN Analysis Preservation is organized in three pillars:
    * Describe: In order to understand the steps and results of analysis it is crucial to identify the main elements of the analysis. This varies by collaboration/working group so there is a challenge to handle standardisation vs. completeness
    * Capture: To later access and use the content it is needed to capture the content. Additional challenge arise due to large files, reused information, versioning. 
    *Reuse: users accessing content on CAP should be able to instantiate it. 

### Describe Pillar
* Overview chart of the [describe pillar](https://github.com/cernanalysispreservation/analysispreservation.cern.ch/wiki/Overview#pillar-1-describe) 
* The description of the analysis is done in JSON format. A range of schemas exist for CAP now. The CAP team aims to standardize these as much as possible (with the limitation that only very few preservation standards exist) while allowing flexibility to adjust to community practices. Schemas are versioned. 
https://github.com/cernanalysispreservation/analysispreservation.cern.ch/tree/master/cap/jsonschemas
* The forms for each collaboration (accessible through CAP) are a representation of these JSON schemas. Depending on the preference and work environment of the collaboration, the functionalities of the form can be adjusted, i.e. to provide sufficient detail on the physics details and dependencies. 

### Capture Pillar
* Overview chart of the capture pillar:https://github.com/cernanalysispreservation/analysispreservation.cern.ch/wiki/Overview#pillar-2-capture
* The fundamental architecture to preserve files has been set up using CERN EOS, the Invenio Digital Library Software with e.g. JSON schema management and Elasticsearch and AngularJS for frontend
See slides: https://indico.cern.ch/event/611389/attachments/1406852/2150011/project_architecture.pdf
* The new web page has been set up and is now in a prototype state. Naturally, the prototype will evolve further during the next weeks and months so that it can be tested further and files are stored. Access restrictions are following those established through CERN SSO/Egroups.  


