# We need to deliver a searchable catalog of questionnaires
* The questionnaires conform to panels in LOINC and the questions conform to LOINC measurements/observations
* LOINC measurements come with a concept and an enumeration (standardised answer list) or not. 
   * Think of the LOINC stuff as an implementation pattern
* The actual representation will use [schema.org](http://schema.org/) JSON-LD
* The catalog has two uses:
   * It will be used to create a new OHDSI standard vocabulary for standard mental health questionnaires developed and used in the African context
   * It will be used with questionnaire data collected by research organizations to create OMOP CDM MEASUREMENTs and OBSERVATIONs. They take concepts for both the question and the answer.
# We need to deliver a data cube of selected SDG 3 and other indicators pertaining to mental health 
* Think of SDG indictors like suicide, alcohol abuse and malnutrition for countries in Africa disaggregated by location, time, gender, urban/rural and so forth.
   * Disaggregation by location will be in line with the [SDG Geospatial Roadmap](https://unstats.un.org/UNSDWebsite/statcom/session_54/documents/BG-3a-Examples-of-the-implementation-of%20the-Geospatial-SDG-Roadmap-E.pdf)
   * Subnational locations are the product of small area estimates
* This data cube has two uses:
   * When doing research with questionnaire measurements in OMOP we need to pull from the cube temporally and geospatially the best that we can in line with person-level questionnaire data and use the indicators as SDoMH covariates.
   * We also need to push into the cube indicators that the research creates using the CDM and one or more data analysis workbenches that run on top of it. The thought here is that these indicators will come from multiple OMOP CDM instances distributed geospatially as in federated research
# We need to create a reference application 
* It uses/pulls location and time specific indicators from the data cube using its API and associates them with study subjects by way of their location over time for use in analysis 
* It pushes indicators produced during data analysis into the data cube using its API
* The reference application is created during a series of hackathons whose larger purpose is capacity strengthening