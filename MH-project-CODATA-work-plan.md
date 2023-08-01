# We need to deliver a searchable catalog of questionnaires
* The questionnaires correspond to [panels](https://loinc.org/panels/) in LOINC and the questions correspond to [LOINC measurements/observations](https://loinc.org/get-started/loinc-term-basics/)
* Each LOINC measurement (test ordered/reported, survey question, clinical document) is given a LOINC code that uniquely distinguishes it across six dimensions that LOINC calls "parts":
   * They are the analyte or, again, the entity being analysed; the characteristic or attribute of the analyte; the interval of time over which an observation was made; the specimen or thing upon which the observation was made; the scale or unit of measurement; and, optionally, a method or, again, a high-level classification of how the observation was made. 
   * In questionnaire panels, a measurement has an additional LOINC part called an answer list
   * Think of the LOINC parts as an implementation pattern we will follow in the actual representation of questions in a questionnaire

     <img width="562" alt="image" src="https://github.com/aphrc-inspire/east-africa-mental-health-data-science-platform/assets/137520893/991716f8-fca4-4c8a-9424-8ea13849a296">
    * Note that the LOINC parts are not unlike parts found in the [I-ADOPT](https://i-adopt.github.io) and the [Observations & Measurements](https://en.wikipedia.org/wiki/Observations_and_Measurements) frameworks

* The actual catalog representation is a structured set of [schema.org](http://schema.org/) JSON-LD resources that conforms to the [CDIF discoverability recommendation](https://github.com/Cross-Domain-Interoperability-Framework/Discovery/blob/main/discoverability.md#discoverability)
* The representation has layers: 
   * The topmost layer is a structured collection of questionnaires. This is the protocol layer. It describes the orchestration of questionnaires and/or tests and/or [clinical documents](https://en.wikipedia.org/wiki/Continuity_of_Care_Document) collected from one visit to the next in a longitudinal study
   * The protocol layer refers to individual panels. Panels may be individual questionnaires, batteries of tests and/or clinical documents with various sections
   * The panel layer refers to questions in a questionnaire, a lab or standardised test in a battery of tests or a section of a clinical document. This is the measurement layer
   
* The catalog is populated using forms:
   * The forms capture metadata first at the protocol level, next at the questionnaire/panel level and, finally, at the question/measurement level in line with the schema.org JSON-LD catalog representation
   * The forms for each catalog entry will undergo a quality review
   * Completion of the forms is iterative
   * The larger purpose of the quality review is capacity strengthening 
* The catalog has two uses:
   * It will be used to create a new OHDSI standard vocabulary for standard mental health questionnaires developed and used in the African context
   * It will be used with questionnaire data collected by research organizations to create OMOP CDM MEASUREMENTs and OBSERVATIONs. They take concepts for both the question and the answer.
# We need to deliver a data cube of selected SDG 3 and other indicators pertaining to mental health 
* Think of SDG indicators like suicide, alcohol abuse and malnutrition for countries in Africa disaggregated by location, time, gender, urban/rural and so forth.
   * Disaggregation by location will be in line with the [SDG Geospatial Roadmap](https://unstats.un.org/UNSDWebsite/statcom/session_54/documents/BG-3a-Examples-of-the-implementation-of%20the-Geospatial-SDG-Roadmap-E.pdf)
   * Subnational locations are the product of [small area estimates](https://www.adb.org/sites/default/files/publication/609476/small-area-estimation-guide-nsos.pdf)
   * This would be the same data cube APHRC INSPIRE is using in another funded project that hosts location-specific climate indicators like temperature over time. There may be value in linking these indicators with questionnaire data in downstream analyses:

     <img width="500" alt="image" src="https://github.com/aphrc-inspire/east-africa-mental-health-data-science-platform/assets/137520893/d7805fca-fd02-4cfa-a3fe-c1ac9678891c">

* This data cube has two uses:
   * We can use the SDG and climate indicators to produce person-level EXPOSUREs in OMOP as appropriate based on each PERSON'S LOCATION_HISTORY. These exposures can, in turn, be used as covariates in predictive and causal analyses
   * We also need to push into the cube indicators that the research creates using the CDM and one or more data analysis workbenches that run on top of it. The thought here is that these indicators will come from multiple OMOP CDM instances distributed geospatially as in federated research
# We need to create a reference application 
* The reference application will link place-based, time-specific social determinants of mental health (SDoMH) and climate indicators with PERSONs in one or more OMOP CDM instances in a research network and produce, as a result, appropriate person-level EXPOSUREs for use in downstream analyses
* The reference application will create a protocol that marries these exposures with questionnaire observations and measurements in at least one analysis using the [ATLAS](https://ohdsi.github.io/TheBookOfOhdsi/OhdsiAnalyticsTools.html#atlas) data analysis workbench that runs on top of the OMOP CDM
* The reference application will push indicators produced during data analysis into the data cube using its API
* The reference application will be constructed during a series of hackathons whose larger purpose is capacity strengthening