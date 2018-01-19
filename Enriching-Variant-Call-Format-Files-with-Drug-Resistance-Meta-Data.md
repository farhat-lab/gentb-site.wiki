DRAFTv1, MARTIN OWENS 2018-01-12

This document defines how the VCF genetic format should be extended to include a concise set of useful meta data about the genetic records in the rest of the document. This enriched format is documented here to help create an agreed exchange of data in studies.

This extends version 4.2[1] of the VCF format with new and useful field formats for add in-place meta data about strains.

[1] https://gist.github.com/inutano/f0a2f5c219ab4920c5b5

Preface
=======

Meta data in the VCF format is stored in the header file and should follow these instructions (see vcf 4.2 for reference). Each new field format below this adds it's data to the header of a VCF format using the standard VCF header data format that should already be readable by most VCF reading modules.

It's not expected that researchers would write these files manually but use provided tools and modules to add and modify data mechanically. This description is thus given to help programmers make compatible readers and writers.

 * Lines must appear after the `##fileformat` directive and before Record header line.
 * Each header line starts with two hash symbols `##`
 * Each header lines should contain a name, value pair sperated by an equals sign.
 * All names together should be collected into a dictionary/hash structure.
 * Names should conform to the range of upper case A-Z and the under-line symbol
 * Names may appear multiple times, in this case each value should be collected into a list.
 * Simple Values are string values that continue until the end of the line.
 * Complex Values may be dictionary/hash structures specified as:
  * Name value pair seperated by an equals sign
  * Multiple pairs, each pair seperated with commas
  * The whole list of value pairs between a less than and greater than sign.
  * Names and values must not contain any of the symbols used in definition.
  * No escaping feature is provided in the VCF format but strings in this format can be escaped using RFC-3986 and compatible readers should be able to decode these strings.

Enriched Data
=============

The version and use of this format is noted in the ENRICHED header and should be used as the indicator to quickly tell if the file has been enriched with meta data in the given format. If it is missing, the file is considered just a normal vcf file.

|Key|Count|Required|Data|Description|
|---|-----|--------|----|-----------|
|ENRICHED|One|Yes|String|version of the standard being used. The format noted here should simply say '1.0'|

Strain Data
===========

Provide information about where the strain was processed, how the data may have been collected and formatted and it's origin.

|Key|Count|Required|Data|Description|
|---|-----|--------|----|-----------|
|`STRAIN_NAME`|One|*Yes*|String|Unique name used to identify the strain.|
|`LABORATORY_NAME`|One|No|String|Name of the lab this strain is from.|
|`RUN_ID`|Many|No|String|The unique IDs used for each of the RUNS this strain is created from.|
|`BIOPROJECT`|Many|No|Dictionary|See below|

|Key|Required|Data|Description|
|---|--------|----|-----------|
|`PROJECT_ID`|No|String|The Bio-project ID|
|`SAMPLE_ID`|No|String|The Bio-sample ID, for example on NCBI|

Location Data
=============

This required data should contain location information for the sample/strain about where it was collected (not where it was sequenced or where it was analysed). It should NOT include data specific to a patient or otherwise identifiable information.

|Key|Count|Required|Data|Description|
|---:|-----|--------|----|-----------|
|LOCATION|One|Yes|Dictionary|see below|

|Key|Required|Data|Description|
|---|--------|----|-----------|
|COUNTRY|If no ISO|String|Name of the country from the UN Countries List.|
|ISO|If not COUNTRY|String|The ISO code of the country.|
|REGION|No|String|Sub-country geographic region.|
|CITY|No|String|Name of the city inside the Country given above.|

Resistance Data
===============

Resistance information is used to describe real world tests conducted against this strain to decide if the strain is resistant to a drug.

 Key: DRUG
 Count: None or Many
 Required: No
 Data: List of Dictionaries
  NAME - Name of the drug or common abbreviation. (required)
  STATUS - A single letter saying if this strain was found to be resistant. S=Sensitive, R=Resistant, U=Unknown (required)
  MEDIA - Growth media used, string. (optional)
  CRITCON - The critical concentration considered for this test. An decimal number of µg/ml. (optional)
  METHOD - The test method used, can be (DST=Drug Suseptibility Testing, MIC=Minimal Inhibitory Concentration)
  NOTE - A single string about the test performed. (optional)

Patient Data
=============

 Key: PATIENT
 Count: None or One
 Required: No
 Data: Dictionary
 Dictionary Values:
  ID - A non-identifyable patient ID used in data collation (optional)
  SEX - Single letter sex of the patient. M=Male,F=Female,U=Unknown,O=Other (optional)
  AGE - Age or Age range given as an integer or two integers seperated with a dash symbol. (optional)
  HIV - Patients HIV status as a single letter. U=Unknown,P=Positive,N=Negative. (optional)
  NOTE - Single note string about the patient (optional)

Study/Paper Data
================

Store any and all papers or non-paper study this data is used in, if there's existing papers, keep them and add another entry for your own paper reference as you use the data.

* Key: STUDY
* Count: None or more
* Required: No
* Data: List of Dictionaries
* Dictionary Values:
 * NAME - None unique name of the paper or study (required)
 * URL - Internet address where the paper or study is hosted (required)
 * DOI - The Paper's DOI (optional)

Strain/Sample Notes
===================

Any other information about the strain/sample can be given in the notes section. These notes should be specific to the strain as a whole and not to the study or resistance sub-data.

 Key: NOTE
 Count: None or more
 Required: No
 Data: String
