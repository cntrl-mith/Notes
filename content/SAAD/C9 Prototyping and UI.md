---
tags:
  - SAAD
---
# Three Steps of the System Design Phase
## 1. Review System Requirements
Become familiar with the logical design.
## 2. Design the System
- **User Interface**
	- screens
	- commands
	- controls
	- features enabling users to interact with applications.
- **Input Processes**
  Determine how data will be *inputted* into the system and design necessary source documents.
- **Input & Output Formats and Reports**
  Design the physical layout for each input & output screen and printed report.
- **Data**
  Determine how data will be organised, stored, maintained, updated, accessed and used.
- **System Architecture**
	- processing strategies and methods
	- client/server interactions
	- network configuration
	- internet/intranet interface issues
## 3. Present the Systems Design
Create the **systems design specification document**, which describes:
-  proposed system design
- the anticipated benefits
- estimated development & implementation costs
# Logical and Physical Design
## Logical Design
- **def:** logical/conceptual relationships among the components of the IS
- defines all the **outputs, inputs and processes** needed
- primarily concerned with what the system must accomplish
- completed during [[C3 System Development Life Cycle (SDLC)#System Analysis|systems analysis phase]] 
## Physical Design
- **def:** plan for ==actual implementation== of the [[#Logical Design|logical design]] of the system
- completed during [[C3 System Development Life Cycle (SDLC)|systems design phase]]
- *ex:*
	- *describes the actual process of entering, verifying, and storing data;*
	- *the physical layout of the files;*
	- *the sorting procedures;*
	- *the exact format of the reports*
## Difference between Logical and Physical Design

| Logical                                     | Physical                                          |
| ------------------------------------------- | ------------------------------------------------- |
| concerned with what is required             | concerned with how the requirements are satisfied |
| what data will be inputted                  | how the data is inputted                          |
| what process will be performed              | how is the data stored and processed              |
| what info will be outputted                 | how the output is processed                       |
| what constraints must be met                | how the constraints are met                       |
| completed during **systems analysis phase** | completed during **systems design phase**         |
# Input Design
## Input Design Objectives
- **ease of use**
  Forms & displays are *straightforward*; users can easily decipher.
- **effectiveness**
  Input forms, input displays and fill-in forms on the Web all serve *specific purposes* for users of the information system
- **accuracy**
  Design ensures proper *completion*.
- **attractiveness**
  Users enjoy using input forms due to their *appealing* designs.
- **simplicity**
  Keeping designs *uncluttered* in a way that focuses user attention.
- **consistency**
  All input forms group data *similarly* from one application to the next.
## Forms
- **def:** preprinted or duplicated ==papers== that requires people to fill in responses in a standardized way
- may serve as:
	- source documents for data entry personnel
	- input to e-commerce applications
- **source document:** collects input data, triggers or authorizes an input action, and provides a record of the original transaction
![[SAAD Paper Form Example.png|500]]
### Guidelines for Form Design
#### 1. Make Forms Easy to Fill In
- reduces error
- ensures fast completion
- facilitates the entry of data
- **electronic submission** can eliminate the process of transcribing data into the system
##### Images of Easy to Fill in Forms
![[Illogical Form Flow.png|300]]![[Logical Information Flow.png|300]]
![[Proper vs Improper Grouping of Information.png|600]]
![[Line Captions.png|600]]
![[Boxed Captions.png|600]]
![[Check Off Captions.png|600]]
![[Input Validation, Hints and Labels.png|600]]

#### 2. Ensure Forms meet the Purpose they're Designed for
- Forms serve one or more purposes in the recording, processing, storing, and retrieving of information for businesses.
- *ex: provide different information to different departments/users*
#### 3. Design Forms to Ensure Accurate Completion
- ensure people do the right thing with the form whenever they use it
- error rates typically associated with collecting data will drop sharply
#### 4. Keep Forms Attractive
- forms should look **uncluttered**
	- appear organised and logical; provide enough space
	- follow a special order:
	  *ex: name, street address, city, state, zip code, country*
	- ==relevant== data elements only
- **suggestions:**
	- use different fonts for type within the same form
	- separate categories & subcategories with thick & thin lines
## Input Technology and Input Device
### Input Technology
![[Input Technology.png|600]]
### Input Device
![[Input Device.png|600]]
![[Input Device 2.png|600]]
## Guidelines for Screen Design
- **keep the screen simple**
  The display should show only that which is necessary for the particular action being undertaken.
- **keep the screen presentation consistent**
  Information that *logically* belongs together should be consistently grouped together.
  *ex: name and address, not name and zip code*
- **facilitate user movement along the screen**
	- Through the use of hyperlinks to other web pages.
	- Scrolling using arrows.
	- context-sensitive pop-up windows
	- onscreen dialog
- **create an attractive screen**
  Should draw users into them and hold their attention.
### Screen Design Example
**Incorrect Screen Design:**
![[Incorrect Screen Design.png|500]]

**Correct Screen Design:**
![[Correct Screen Design.png|500]]
# Output Design
## Output Design Objectives
- Designing output to serve a specific purpose
- Making output meaningful to the user
- Delivering the appropriate quantity of output
- Providing appropriate output distribution
- Providing output on time
- Choosing the most effective output method
## Output Design Guidelines
### Report Design Principles
- must be attractive, professional, and easy to read
- should provide **totals** and **subtotals** for numeric fields
- consider ==design features==, like:
	- report headers and footers
	- page headers and footers
	- column headings and alignment
	- column spacing
	- field order
	- grouping of detail lines
### Report Headers and Footers
- required on every ==report==
- **Report Header**
  identifies the report, and contains the report title, date, and other necessary information
- **Report Footer**
  includes grand totals for numeric fields and other end-of-report information
### Page Headers and Footers
- required on every ==page==
- **Page Header**
  Includes the column headings that identify the data. The headings should be short but descriptive.
- **Page Footer**
  Used to display the report title and the page number.
### Repeating Fields
 ask users what they think and be guided accordingly
### Consistent Design
Look and feel are important to users, so reports should be uniform and consistent.
## Considerations in Output Design
**Main requirement:** meets user requirements
**Major function of output:** convey the information required by the user
Therefore, the layout and design of the output is important.
## Output Methods

| Information Delivery Methods    | Description                                                                                                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Audio                           | speech & sound stored digitally and reproduced                                                                                               |
| Automated Facsimile             | allow users to request and receive specific info by facsimile                                                                                |
| Computer Output Microfilm (COM) | records info as images on microfilm rolls or microfiche sheets                                                                               |
| E-mail                          | support internal and external business communications using LAN/WANs                                                                         |
| Internet-based                  | web-based information delivery used by companies to support business operations, manage enterprise and provide an information infrastructure |
| Other specialised device        | diverse business operations require specialised devices<br>*ex: ATMs, special-purpose printers, plotters, visual displays on machines*       |
| Printer                         | prints text and graphics onto paper                                                                                                          |
| Screen                          | display text and graphics on a computer monitor or terminal                                                                                  |
## Types of Reports
### Detail Reports
- **def:** produces one or more lines of output for each record processed
- Can be quite lengthy
 - [[#Exception Reports]] might be a better alternative

![[Detail Reports.png|600]]
### Exception Reports
- **def:** displays only those records that meet a specific condition or conditions
- **use case:** the user wants information only on records that might require action, but does not need to know the details
![[Exception Report Example.png|500]]
### Summary Reports
- displays total figures without supporting details 
- for upper-level managers
![[Summary Report Example.png|500]]