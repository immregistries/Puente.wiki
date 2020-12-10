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

# Flat File Requirements

* Tool should default to use CVRS 2.5 Pharmacy edition
* Assume that the data has first been entered in Excel and exported in a text format
* Tool will auto-detect tab, comma, or pipe-deliminted
