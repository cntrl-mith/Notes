---
aliases:
  - Data Dictionary
tags:
  - SAAD
---
# Data Dictionary
- aka **data repository**
- **def:** reference work of **metadata** (data about data) about the system's data
- document used to collect and coordinate ==specific data terms==, and confirm what the terms mean to different people in the organisation
- compiled by system analysts to guide them through analysis and design
- **functions:**
	- provide documentation 
	- eliminate redundancy
	- validate the [[C7 Logical Modelling#Data Flow Diagram (DFD)|Data Flow Diagram]] for completeness & accuracy
	- provide a starting point for developing screens and reports
	- determine the contents of data stored in files
	- develop the logic for data flow diagram processes
## Contents of a Data Dictionary
![[Data Dictionary Contents.png|550]]
### External Entity
- **Name:** *name as it appears on the DFD*
- **Description:** *of the external entity and its purpose*
- **Input data flows:** *the standard DFD names for the input data flows*
- **Output data flows:** *the standard DFD names for the output data flows*
#### Example Details
- **Name:** Customer
- **Description:** customer register details to obtain
- **Input data flows:** login details
- **Output data flows:** customer details
### Process
- **Name:** *process name and number as it appears on the DFD*
- **Description:** *brief statement of the process's general purpose*
- **Input data flows:** *the standard DFD names for the data flows entering the process*
- **Output data flows:** *the standard DFD names for the data flows leaving the process*
- **Process Description:** *document the detailed steps for the process- using Structured English*
#### Example Process
- **Name:** 1.0 Register Customer
- **Description:** Register customer details into the customer
- **Input data flows:** customer details, updated customer details
- **Output data flows:** login details, registration details
- **Process:** (Pseudocode)
### Data Flow
- **Name:** *name as it appears on the DFD*
- **Description:** *describes the data flow and its purpose*
- **Source/Origin:** *the source of the data flow, can be any other component, state the type (ex: process, data store, external entity)*
- **Destination:** *the ending point for the data flow, can be any other component, state the type*
- **Data Structure:** *aka record, the data that is being passed*
#### Example Data Flow
- **Name:** login details
- **Description:** to allow the customer to log into the system
- **Origin/Source:** register customer process
- **Destination/Sink:** customer external entity
- **Data Structure:** Login ID, Password
### Data Store
- **Name:** *name as it appears on the DFD*
- **Description:** *describes the data flow and its purpose*
- **Input Data Flow:** *names for the data flows entering*
- **Output Data Flow:** *names for the data flows exiting*
- **Data Structure:** *aka record, the data being stored*
#### Example Data Store
- **Name:** Customer Record
- **Description:** stores registration details and provide updated customer details for processes
- **Input Data Flows:** registration details
- **Output Data Flows:** updated customer details
- **Data Structure:** Customer ID, Name, Address, Phone No., Email
# Data Dictionary Contents
## Data Structure
- described using algebraic notations
- **symbols:**
	- `=`: is composed of
	- `+`: and
	- `{ }`: repetitive elements, repeating groups or tables
	- `[ ]`: either/or situation
	- `()`: an optional element
### Example Data Structure
Customer order = Customer Number +
				Customer Name +
				Address +
				Telephone +
				Order Date +
				{Available order items} +
				Merchandise Total +
				(Tax) +
				(Credit Card Type) +
				(Credit Card Number)

Method of payment  =  \[Check | Charge | Money Order]
## Data Elements
- Data Element Name: *name as it appears on DFD*
- Description: *describe the data element and its purpose*
- Element Characteristics:
	- Type: *what form it takes, like numeric, alphabets etc.*
	- Length: *how long it is*
	- Output format: 
	- \*other characteristics: 
### Example Data Elements
- Data Element Name: Login ID
- Description: used to unique identify the user of the system
- Element Characteristics:
	- Type: Alphanumeric
	- Length: 7
	- Output format: xxxxxxx
	- \*other characteristics: refer to MS Access
### Example Data Dictionary

![[Data Dictionary.png|500]]

# Entity Relationship Diagrams (ERD)
- model showing the logical relationships and interaction among system entities
- gives an overall view of the system 
- blueprint for creating the physical structures

![[Relationship#Connectivity]]

![[Relationship#Cardinality]]