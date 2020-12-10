# Purpose of Project
Create an application that can allow organizations that are administering or know about the administration of COVID-19 vaccinations to submit this information to their local Immunization Information System (IIS). This will allow Employee Health Systems that currently do not report immunizations to quickly convert and report them to their IIS. 

# Major Functions

* Read data in flat-file format, one patient and one vaccination per row
* Verify that data meets minimum IIS requirements
* Convert to HL7 format, one patient and one vaccination per message
* Send to configured IIS end point

# Projects to Leverage

* MQE Validator: For verifying that data meets minimum standards and converting to HL7
* SMM/Tester: For sending data to IIS using CDC SOAP WSDL or other local standard for exchange

# Requirements

## Flat File Requirements

* Tool should default to use CVRS 2.5 Pharmacy edition
* Assume that the data has first been entered in Excel and exported in a text format
* Tool will auto-detect tab, comma, or pipe-delimited
* Tool will trim double quotes if they start and end a field, and then after that trim any spaces
* The tool will read the header line and use this to determine what values are in the column, the reader will not assume a column order
* The tool will use the CVRS format as the specification for format

## Error Reporting

* All lines that cannot be accepted should be outputed as they were with an additional field(s) that indicate the issue
* If there are 0 errors then no file should be created
* If there are 1+ errors then a file should be created with a similar name as the source file with only the errors
* This will allow for correction and resubmission

## HL7 requirements

* Tool should create HL7 messages that will be transmitted and save them so they can be inspected
* HL7 message created will be generic without local requirements (local changes will be applied when sending)
* HL7 message should follow HL7 2.5.1 specification and format of message should meet NIST validation
* There should be a configuration item that specifies whether the vaccination should be administered or historical

## Transmission requirements

* Tool will send to an endpoint configured by a smm.config.txt as is used by the SMM/Tester
* Transmission status failures should be recorded in the error spreadsheet
* Transmission success should be recorded in success spreadsheet