Repository Management System - Overview
The diagram below is a high level schematic of the repository, as a whole, and in particular the main entities within the RMS, between the dashed lines.

 
![image](https://user-images.githubusercontent.com/1004258/200610844-6934683b-0d7a-4654-b16d-e5f34f891e76.png)

It can be seen that:
a)	There are various ‘actors’ in the (overall) system, that need to be given different roles, as users, within the RMS. 

b)	There are two central processes that need to be tracked within the RMS – corresponding to the repository’s two main functions – storing data objects and allowing access to them. These are the Data Transfer Process (DTP) and the Data Use Process (DUP). These processes require corresponding objects and data tables within the RMS, and they are fundamental to any discussion of the RMS’s functioning and design. 

They not only link users and objects together, in the context of either depositing or accessing data objects, they also allow progress to be recorded within the system (e.g. recording that QC checks have been carried out), and at any time can indicate the status and history of the relevant process. They can also be used to generate summary statistics and other ‘management’ information.

c)	There are the accompanying legal agreements (Data Transfer Agreements, DTAs) and Data Use Agreements (DUAs). For simplicity, and because they will probably need ‘wet signatures’, these are assumed to be stored outside the RMS – though if electronic signatures were allowed they could instead be stored inside it, as ‘blobs’ and / or structured documents. Key details about these agreements (dates, signatories, possibly customised or additional paragraphs, etc.) could be stored within the RMS, however, linked to or as part of the parent DTP or DUP record.

d)	There are the data objects themselves, the files stored in TSD’s repository. All metadata about each of these objects needs to be stored within the RMS, forming in effect a ‘virtual’ repository inside the system.

Note that the metadata is of two types: there is the system independent discovery-access-provenance metadata provided by the ECRIN metadata schema, for both data objects and the source studies, and there is the system specific metadata that describes the access requirements, (type, pre-requisites, embargo periods, etc.) and specific object status, within this particular repository. It will be important to keep the management of these two forms of metadata separated within the RMS, including the use of different screens, allowing the system for managing ECRIN metadata to be more easily extracted from the RMS if and when required.

Taken together, these components should allow the RMS to support both ECRIN and the University of Oslo in 
a)	Managing repository content and its associated metadata.
b)	Setting up users with the necessary roles and monitoring their actions.
c)	Tracking the transfer of data objects into the repository, including ensuring that all requirements relating to access control have been specified.
d)	Supporting the quality control processes applied to uploaded data objects, 
e)	Handling data requests, in particular tracking the responses of the repository to those requests.
f)	Keeping records of the usage of all types of stored data objects.
g)	Assessing the repository’s performance against pre-agreed quality criteria.
Roles and security

All users will require initial authentication (though during developments it is often useful to skip this step, or allow the system to create credentials automatically).
1.	System Administrator – The traditional ‘God’ role required by all systems, with access to all screens, all data and all functions. Initially only applicable to the system’s developers, but it may be useful to make this role available to one or two others, after suitable training. 
Possession of this role would allow all authorisation checks to be skipped.

2.	ECRIN Repository co-ordinators – these are the system’s ‘super-users’, the main direct users of the system. In normal use may only apply to one or two individuals, perhaps with some additional ‘back up’ for continuity reasons. Their functions would include
•	Setting up Data Transfer Processes (DTPs) and Data Use Processes (DUPs) within the system. This includes ensuring that the correct users, objects, agreements etc. are linked to each process.
•	Resolving any issues with user details or their authorisations to view specific process / object details. Even if most of these authorisations can be set up automatically,  this role therefore needs access to, and edit capability within, user detail screens.
•	For DTPs, carrying out, and recording the results of, QC checks on the supplied ECRIN metadata.
•	For DTPs, carrying out, and recording the results of, QC checks on the system specific (access requirements) metadata.
•	Recording the location and other details of DTAs, once agreed.
•	Signalling to TSD that the objects in a specific DTP can be uploaded so that the specified users can be given the necessary rights.
•	For DTPs, carrying out, and recording the results of, QC checks on the uploaded data objects.
•	If and when necessary, recording the nature and completion of additional services requested by data providers (e.g. support in de-identification).
•	Indicating the ‘acceptance’ by the repository of objects, so that their presence becomes publicly available, and liaising with TSD to confirm this has happened (if the latter cannot be done automatically).
•	For DUPs, carrying out, and recording the results of, pre-requisite checks against access requests.
•	For DUPs, carrying out, and recording the results of any requested input from a Data Access Committee.
•	Recording the location and other details of DUAs, once agreed.
•	Indicating to TSD that the specified users have been granted access to specified objects, so that access can be arranged (if the latter cannot be done automatically).
•	For DUPs, carrying out, and recording the results of, secondary usage and attribution checks used material
•	Running reports that provide a description of objects and / or activity within the repository, e.g. for management purposes.

These users would have access to most of the functions of the system administrator, and there may be little difference between the roles in practice – in most contexts authorisation checks could be skipped. In general, however, these users could not access the ‘back end’ data, e.g. they should not be able to modify the lookup values available for any category-based fields (but they should be able to request such a change from the system administrator).

3.	TSD staff – Also direct users but they should not be directly involved in most of the activities listed above. Their access should therefore be largely a read only version of that provided to the ECRIN RMS co-ordinators, with a few exceptions.

The interface between the RMS and TSD is yet to be clarified, in terms of both workflow and systems. There has been discussion around the system automatically signalling to selected TSD staff that certain milestones have been reached (e.g. uploaded access for files can now be given, and to whom) but at this stage it seems safer to regard that as a version 2.0 feature, and assume instead that the ECRIN co-ordinator will provide the information manually, e.g. through email. 

It would be useful, however, and easier for all concerned, if TSD staff could use the RMS to indicate directly when they have carried out any of 3 tasks:
•	Provided access for file upload, for specified users and specified objects, as part of a DTP (this message also sent to the external users concerned).
•	Made uploaded files available for access (i.e. after all checks have been successfully completed), as part of a DTP.
•	Provided access for on-screen access and / or download to managed access files, as part of a DUP (this message also sent to the external users concerned)..
This role should therefore provide edit access to the relevant indicator fields in the DTP / DUP records, and any associated textual comment fields. Authorisation mechanisms would need to be in place to allow these features – which might need to be applied at the level of individual items to allow the edit capability described above.

4.	Data Provider external users  – These are all the staff from a data provider organisation that are involved in one or more DTPs. For simplicity there is no distinction between scientific staff, who probably generated the data, and who would be expected to complete the required metadata details, and ‘central’ staff of the parent organisation – who could be involved in agreeing a DTA. (If it became apparent that this caused problems in practice it could be changed later).

Any member of staff from a data provider could be given this role, on request, though a brief explanation would be expected. It should also be possible to add people to the system who are not direct ‘users’, e.g. a legal representative who signed the DTA (and whose basic details should be recorded) but who had no interest in using the system themselves. A DTP would therefore have several linked people listed, some or all of whom would have user ids and passwords.

Where one of these people is a user, they should only see the details of the DTP, and the details of the agreement and objects linked to that DTP. One individual may be involved in one or more DTPs. Access to the DTP and agreement details should be read-only (these are updated by the RMS co-ordinators) but access to the object metadata should be read / write, as the users will be expected to provide much of this data. 

Authorisation mechanisms will need to be developed to allow this specific access, and these are likely to include the use of specific ‘external user’ and ‘internal user’ screens – in other words the navigation possible within the system will differ substantially for external and internal users. The authorisation should be automatic – using the DTP as the bridge between the person and the linked agreement and object details but capable of being monitored and edited by co-ordinator staff.

5.	Data Requester external users  – These are all the staff from a data requester organisation that are involved in one or more DUPs. The role has analogous features to that described above – it includes both researchers and central administrative roles within the organisation, and it can include people who are not direct users but where it is useful for the system to have their personal details. Where access is required it needs to be limited to the details of the specific DUP, the linked agreement and the details of the data objects (e.g. specific pre-requisites). In general the access need only be read-only, as little or no direct input is required. A possible exception might be to confirm successful receipt, or on-screen access, of the requested material.

In summary:
•	The ECRIN repository co-ordinators work mainly with the DTP and DUP records in the system (which they set up) to track the progress of each data transfer or secondary use request. 
•	External users should be set up automatically by the system but the co-ordinators should be able to monitor this and resolve any issues.
•	The data object metadata is provided chiefly by external data provider users but is checked by the ECRIN co-ordinators. The external users only have access to ‘their’ data objects for this purpose.
•	External data provider staff should only be able to view (but in general not edit) the details of the DTPs they are directly involved with. 
•	External data requester staff should only be able to view (but in general not edit) the details of the DUPs they are directly involved with. 
•	ECRIN co-ordinators should be able to view and edit the details of any DTP or DUP, together with lists or summary screens that show all DTPs or DUP.
•	TSD staff should be able to view, but not edit, (with some exceptions), the details of any DTP or DUP, together with lists or summary screens that show all DTPs or DUP. 
•	The exceptions where TSD staff can edit data relates to reporting that they have carried out specific functions within a specific DTP or DUP.
•	The ECRIN metadata, once complete, will become publicly available through the MDR.

Note on AAI usage – Although we have briefly discussed using an external system for authorisation as well as authentication, and provided detailed requirements, no meaningful response has been received. It therefore seems necessary to build the authorisation mechanisms directly into the RMS, (e.g. with a user – role table supplying ‘claims’ data) though authentication can almost certainly be carried out using existing external systems.
 
Organisation and Screens
The following remains an initial suggestion and may need to be modified – but it is a starting point. In general there is a need to distinguish between
•	Summary screens – which may list all the examples of a particular entity (e.g. all the DTPs)
•	Details screens – which allow the details of an entity to be edited (e.g. ECRIN study metadata) or added (e.g. a new DUP).
In general internal users will be able to see both types of screen, while external users will see selected details screens (often only for editing, not for adding). In addition the ‘home screen’ seen immediately after logging-in will need to be completely different for external and internal users, as the navigation mechanisms open to each will be similarly different. 
The diagram on the next page illustrates this, while the descriptions below refer to the screen numbers provided on that diagram.
1.	Landing page – the landing page for the system’s URL. Should contain a log-in panel, along with some explanatory text, logos etc.

2.	Home page (internal)  – Has the navigation options for internal (ECRIN and TSD) users. Links are to the various different summary pages – one for each of the main entities. Could also be used to summarise current repository content and usage statistics, of access, transfer etc. Should also include access data (number of downloads) for non-managed public resources. In some ways a system ‘dashboard’.

3.	Home page (external)  – Has a welcome message and the navigation options for external (data provider or requester) users. Lists only the specific DTPs and/or DUPs that the user is involved in, and provides links to the summary pages for those processes. Also lists the data objects associated with DTPs and DUPs, and for DTPs provides links to the metadata detail pages. Also links to the details of that user’s user details page.

4.	DTP summaries screen – Lists all past and ongoing data transfer processes. Data transfers should be identifiable, for instance, by status (current versus completed), by provider organisation and by date. For each listed DTP, a link should exist to the DTP summary screen, so that it is possible to drill down into the into the details – objects, people involved, access arrangements etc.

5.	DUP summaries screen – Lists past and ongoing data request processes, for objects with managed access. Data accesses should be identifiable, for instance, by status (applied for, current, completed), by requester organisation and by date. Should be possible to drill down into data use details – objects, people involved etc. – by providing links to the DUP summary screen.

6.	Reports list page – Lists the available reports in the system. Clicking on a specific report should either generate a spreadsheet or a pdf, depending on the report, and show it in another tab, and make it available for download (or cause a download automatically). Some reports may need additional parameters. Defining the exact reports will require further work, but obvious examples would include download statistics (e.g. per month) for all data objects, DTPs and DUPs (as per the summary screen), and metadata summaries of the data objects in the ‘system’.

 
![image](https://user-images.githubusercontent.com/1004258/200611223-abc8e56e-e340-46be-930b-7f4a0e95440f.png)

  
7.	Study / data Object summary page – a listing of the data objects that have been deposited, arranged under the relevant source study. Links should allow a drill down to the metadata details.

8.	People / users summary screen – a listing of people known to the system (most of whom will be system users), with their associated organisation affiliation. The list should be sortable by last name or by organisation. Links should provide a drill down into details of each individual.

9.	DTP details page – Details of the Data Transfer Process, including linked people, objects and transfer agreement, dates of key stages in the DTP process, and overall status of the transfer. Note – if details of the DTA are to be stored (or even edited) within the RMS this will   require an additional screen. Such a feature would be useful but is probably a version 2.0+ addition.

10.	DUP details page – Details of the Data Use Process, including linked people, objects and data use agreement, dates of key stages in the DUP process, and overall status of the transfer. Note – if details of the DUA are to be stored (or even edited) within the RMS this will   require an additional screen. Such a feature would be useful but is probably a version 2.0+ addition.

11.	Access metadata details page – used for capture and editing of the system specific metadata about each data object to be uploaded. Includes the exact access type required, any embargo period, any pre-requisites for consideration of access requests (for managed data objects), requested use of a data access committee, etc. These data points are not part of the ECRIN metadata schema but are required for the repository to be clear about the data provider’s requirements.

12.	ECRIN study metadata page – used for the capture or more usually the editing of study metadata in the ECRIN DAP schema. In general this data should be loaded from the MDR, but could be edited / updated in the context of the RMS. Because of the relatively large number of data points required a tabbed page structure (or equivalent) will be necessary if only a single page is to be used.

13.	ECRIN data object metadata page – used for the capture and editing of data object metadata in the ECRIN DAP schema. Although the basic type and name of data objects will have been captured early in the DTP process it will be necessary to complete the other  metadata points to enrich the data in the MDR. Because of the relatively large number of data points required a tabbed page structure (or equivalent) will be necessary if only a single page is to be used. Because many metadata points are likely to be the same for all data objects, from the same study, there should be the opportunity to mark some values as ‘the default’ and apply them across all of the linked data objects.

14.	Person / user details page – used to capture and edit the details of people in the system. Should contain name, affiliation and email address as a minimum, plus the currently linked DTPs / DUPs. For users, the dates RMS and TSD system access was granted / revoked should also be included.

