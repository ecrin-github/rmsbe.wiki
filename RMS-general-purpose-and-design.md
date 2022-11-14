Repository Management System (RMS) for the COVID-19 Data Repository
## Overall Purpose
The RMS is intended to provide, for ECRIN and TSD, a system to support:
a)	the management of repository content and its associated metadata, 
b)	the transfer of data objects into the repository, including details of data contributors and their requirements, 
c)	the quality control processes applied to uploaded data objects, 
d)	the handling of data requests, in particular the responses of the repository in responding to data requests
e)	usage of all types of stored data objects
f)	the repository’s performance against pre-agreed quality criteria
g)	interfacing with other systems, e.g. at TSD and ECRIN’s MDR.
The aim is to provide a single system, available to both organisations, to support and record all the workflows associated with managing the repository.

## Overview of functionality
The ways in which the RMS could be used in repository workflows is described below: 
1.	When establishing contact with people and organisations that wish to transfer data objects into the repository, the RMS is used
a)	To store contact details of the people making the initial contact.
b)	To record that guidance information has been sent to the initial contacts, outlining the expectations on contributor organisations (e.g. retention of the data controller role, de-identification of data, preparation of metadata etc.). and the role of the repository.
c)	To confirm that the data contributor organisation is aware of and has agreed, or not, to the conditions of transfer, (as explained in the guidance material) 

2.	Once data transfer is confirmed as going ahead, the RMS needs:
a)	Establish a new ‘Data Transfer Process’ entity in the system – all data relating to the transfer will be linked to this entity (see Data Required).
b)	To store the details of the contacts who will be users of the RMS, to allow them to upload details of both the data objects and the access arrangements required.
c)	To store the details of people in the data contributor organisation who will act as the legal representative of the organisation, and of any other people who need to be aware of and agree to the data transfer process.
d)	To store the and names and types of data object for transfer, and the name(s) of the associated studies. 
e)	If registered, (it is hoped that most studies will be), the registry Ids of the associated studies. 

3.	Using the information gathered in 2d) and 2e), the RMS is used:
a)	To set up metadata record structures for the studies and the data objects, and make these available to the contributor organisation’s users.
b)	Retrieve details of registered studies from the MDR. These details should be editable by the users from the contributing organisations. If not all details will need to be input.
c)	Receive further details of data objects, as input  by the external users.
d)	To indicate the degree of completion of these tasks.

4.	In parallel with 3, the RMS is also used:
a)	To collect and record the legal basis under which the data objects to be loaded can be transferred, and shared with others. The legal basis is as defined by the Data Contributor organisation. 
b)	To record a statement from the Data Contributor, for any datasets within the data object collection, as to whether they are considered anonymised or pseudonymised under applicable data protection legislation.  
c)	To gather, per data object, the access arrangements required, selecting from those offered by the repository and including any embargo period.
d)	To gather, for managed access objects, any pre-conditions deemed as necessary by the data contributor before data access would be considered.
e)	To gather, for managed access objects, whether the contributor wishes to make use of the recommendations of the repository’s Data Access Committee.
f)	To indicate the degree of completion of all of these tasks.

5.	Once 3 and 4 are signalled as complete, the RMS can be used:
a)	To generate a Data Transfer Agreement, (DTA) inserting transfer specific material into ‘boilerplate’ standard text. This will need manual checking and possibly editing, but the system can do much of the work once the contributor’s wishes have been recorded by the system.
b)	To store, within the Data Transfer Process data, the status of the DTA and in particular to record when it is returned signed.
c)	To store the complete text of the DTA after it has been manually checked and edited.

6.	Once the DTA has been returned, the RMS can be used:
a)	To  set up the necessary users within TSD, and record that this has happened.
b)	To record the upload of material to TSD, initially into a temporary ‘waiting area’.
c)	To record a unique Id given to each data object by TSD.

7.	Once the data objects are uploaded, the RMS is used:
a)	By ECRIN staff to record the presence of suitable descriptive metadata for data sets. 
b)	By ECRIN staff to record the presence of a de-identification description, and to confirm the de-identification meets the minimum standard required.
c)	To record the outcome of the quality checking process. If there are issues that prevent the data objects from being transferred to the main repository are the reasons are recorded and messages sent back to the data contributor.

8.	Once the data objects are approved for inclusion in the repository, the RMS needs:
a)	To record the changed status of the data objects.
b)	To send new / updated metadata to the MDR.
c)	To send metadata to TSD cataloguing systems.
d)	To inform the data contributor organisation that transfer is complete.

9.	When establishing contact with people and organisations that wish to access non-public data objects in the repository, via the repository, the RMS is used
a)	To store contact details of the people making the initial contact.
b)	To record the data objects for which access is requested.
c)	To look up the access arrangements previously defined for the data objects.
f)	To establish a new ‘Data Use Process’ entity in the system – all data relating to the access will be linked to this entity (see Data Required).

10.	Where data access requires the data users to fulfil particular criteria, the RMS is used to:
a)	Set up data structures to monitor how and when these criteria are fulfilled.
b)	Record the meeting of the criteria, (e.g. the reception of a protocol, or ethical approval documents).

11.	Where data access requires recommendation from a DAC, the RMS is used to:
a)	Record that the relevant material has been sent to DAC members
b)	Record the recommendation of the DAC.

12.	Once any pre-defined criteria have been met, if the data contributor wishes to review the request, the RMS is used to
a)	Record that the request and any supporting material (e.g. DAC recommendation) has been sent to the Data Contributor.
b)	Record the decision of the Data Contributor.

13.	Once all requirements have been met, the RMS is used to
a)	To inform the data contributor (the data controller) of the request details.
b)	To store the details of people in the data requester organisation who will act as the legal representative of the organisation, and of any other people who need to be aware of and agree to the data access process.
c)	To generate a Data Use Agreement, (DUA) inserting access specific material into ‘boilerplate’ standard text (unless the Data Contributor does not wish to use this service). 
d)	To send the DUA to the legal personnel of both Data Controller and Requester.

14.	Once the DUA has been agreed, the RMS is used to:
a)	Request the contact details of those requiring access, if not already in the system
b)	Define the appropriate access for the users, i.e. for download and / or for on screen access, for the specific data objects 
c)	Record the granting of access, by TSD staff, according to the definitions in the system.
d)	Receive usage data from TSD systems in order to monitor the access / download.

15.	Once access has been achieved, in the longer term, the RMS is used 
a)	To record the eventual outputs of the secondary usage, including publications
b)	To record the appropriate citation of the secondary use within any resultant papers

16.	The RMS should also be used to
a)	Monitor the general level of data transfer into the repository and the volumes of data objects involved, in order to provide reports to repository managers.
b)	Monitor the general level of usage requests and the outcomes of secondary use, in order to provide reports to repository managers.
c)	Record the repository’s performance against pre-defined quality criteria, , in order to provide reports to repository managers.

## Data required
To carry out the functions listed above, the RMS will need to store details on:
1.	People - Basic personal details of individuals in contact with the repository – their given and family names, titles if they wish to use one, email address, and employing organisation. Optionally, phone contact number, department, and job title. Storing this information, and sharing it between ECRIN and TSD, is a legitimate requirement for the conduct of the repository’s business, and can be justified on those terms under the GDPR.

2.	Organisations – name, type, and URLs of the organisations in contact with the repository. As far as possible, ROR organisation data and Ids should be used.

3.	Users – For those contacts that need to be able to access the RMS to input data (e.g. metadata of data objects, access requirements, usage requests), the system needs to be able to link the person Id with a system user Id and the authorisation details required, status of the user (active / inactive) and relevant dates and audit data.

4.	Data Transfer Processes (DTPs) – each data transfer will need to be a distinct process entity within the system, linked to the relevant organisations and people, data objects and studies, and access arrangement required, with key dates and stages recorded, including the results of QC checks, the status of the transfer and any associated Data Transfer Agreement. The DTP entity provides an overview of each transfer process.

5.	Study Metadata – The study details recorded using ECRIN’s DAP metadata schema

6.	Data Object Metadata – The data object details recorded using ECRIN’s DAP metadata schema. It is suggested that the data storage of ECRIN metadata points, and associated screens, be kept relatively separate from other parts of the RMS system, so that these parts can more easily be used in isolation. In that sense the RMS should include a separate ECRIN metadata system, rather than having the two components tightly integrated together.

7.	Access Arrangements – For each data object being transferred the access arrangements required. These will include broad access type, embargo period, use of in situ (on screen) access, use of a DAC, etc. This material is in addition to that captured by the ECRIN metadata schema (which is designed mainly for retrospective data capture from external repositories).

8.	Legal attributes – The legal basis of each data transfer process needs to be stored in the system. For each dataset, the legal status (anonymised versus pseudonymised) claimed for it by the data contributor organisation needs to be stored. Can probably be combined with the access arrangement data.

9.	Data Transfer Agreements – The final text of all Data Transfer Agreements, as a linked file or a ‘blob’ within the system.

10.	Data Use Processes (DUPs) – each data access of a managed data object, if managed by the repository, will need to be a distinct process entity within the system, linked to the relevant organisations and people, data objects, and pre-requisites for data access, with key dates and stages recorded, the status of the access and any associated Data Use Agreement. The DUP entity provides an overview of each access process.

11.	Data Use Agreements – The final text of all Data Use Agreements, as a linked file or a ‘blob’ within the system.

12.	General usage data – Includes access to data objects with non-managed access.

13.	Quality indicators – Deriving indicators periodically, e.g. from usage data, to create values against pre-defined quality indicators.


## User Roles
There are various stakeholder roles that need to be supported by the RMS, but only some are seen as direct users of the system. The possible roles are listed below:
1.	ECRIN Repository co-ordinators – these are seen as the main direct users of the system, and would be involved in most of the general data entry tasks described in the functionality section. This role is also seen as being responsible for the QC check on the uploaded data.

2.	TSD staff – Also direct users but mostly around the granting of access for external users, who either provide metadata about data to be transferred, or access data objects once a data use agreement is completed.

3.	Repository managers – Mostly as recipients of reports from the RMS. May be direct users but probably more likely to receive the reports from the repository co-ordinator role.

4.	Data Generators – The representatives of the Data Contributor organisation that provide the metadata on the data objects to be transferred once their access has been established. Usually but not always the data generators, I.e. the original researchers.

5.	Data Contributor representatives – The individuals who have to ‘sign off’ any data transfer agreement with the repository. Most likely to be indirect users, dealing with documents and emails rather than with the RMS itself.

6.	Data Users – logs in the gain access to managed access data objects. Rights restricted to those set up for them 

7.	Data Requester representatives – The individuals who have to ‘sign off’ any data use agreement with the data controller. Most likely to be indirect users, dealing with documents and emails rather than with the RMS itself.
Note that there are no public roles for the RMS and all users are required to authenticate within an AAI mechanism.

## Navigation and Screens
At this stage only preliminary suggestions are offered about what the system should look like, and how screens and navigation could be organised. A standard layout – with logos, title, and a top level navigation bar at the top and / or left of each screen, with the content filling the rest of the screen seems a reasonable starting point.  The system should be designed for laptop / desktop screens. Responsive design to accommodate mobile phones would be nice to have but is not seen as essential.
Some possible screens are listed below…
1.	Home screen – the landing page for the system. Could perhaps include a log-in panel if this was not handled by a modal dialog.

2.	Usage screen – Used to summarise current repository content and usage statistics, of access, transfer etc. Should include access data for non-managed resources. Perhaps better integrated into the home screen above, as a system ‘dashboard’.

3.	Data Transfers screen – handles details of past and ongoing data transfer activities. Data transfers should be identifiable, for instance, by status (current versus completed), by contributor organisation and by date. Should be possible to drill down into data transfer details – objects, people involved, access arrangements etc., and open up the associated data transfer agreement.

4.	Data Accesses screen – handles details of past and ongoing data access activities, for objects with managed access. Data accesses should be identifiable, for instance, by status (applied for, current, completed), by requester organisation and by date. Should be possible to drill down into data access details – objects, people involved etc., and open up the associated data use agreement.

5.	Study metadata – used for the capture or more normally the editing of study metadata in the ECRIN DAP schema. Most external users should only have access to ‘their’ study or studies, repository co-ordinators should see all.

6.	Data Object metadata – used for the capture of data object metadata in the ECRIN DAP schema. Most external users should only have access to ‘their’ data objects, repository co-ordinators should see all. The screen should allow users to assign the same metadata values to all objects associated with a study when appropriate.

7.	Users screen – used for the listing of users and their details, the definition of required rights for external users and the recording of those rights being assigned. 

8.	Context screen – With a series of tabs that allows system contextual data to be viewed and edited (at least by some users). Should include a tab for the display and edit of organisations so they can be available through a drop down on the user screen. Other controlled vocabularies used within the system should be editable here (e.g. available access types, 

9.	Reports screen – A screen with a list of predefined reports, available in a variety of formats, e.g. of usage statistics over time, repository contents by type or source, etc. The list would almost certainly grow over time.
