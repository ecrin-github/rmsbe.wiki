User Roles in the RMS
The following roles are proposed, and are very similar to what has been described and discussed before. 
The roles are split into two main groups – those for ‘internal’ users, who can see and sometimes edit data across the whole RMS , and those for ‘external’ users, who will only see / edit data associated with ‘their’ organisation. The Ids are as in the rms_user_roles lookup table.
A. Internal Roles
11	System Administrator
This is essentially the ‘God’ role in the system, and is reserved for system developers. The Sys Admin should be able to do anything within the RMS system – i.e. see all data and all screens – though in practice they would not be expected to be involved in updating real data. They can also access the underlying databases, so can therefore also modify (directly, in the database) the data, including contextual data such as lookup tables. 
12	RMS Manager	
This is the main operational role of the system, and will be held by one or two ECRIN staff. The role holder should be able to do anything within the RMS, and see and edit all data. They should also be able to grant and revoke user roles to any other person in the system, including making someone else an RMS manager. They therefore have equivalent functionality within the system as a SysAdmin – they just do not have direct access to the underlying system or data.
16 	RMS Viewer
This role is intended for ECRIN and possibly other staff who will be able to view any of the data in the system, including running reports, but not edit any of that data. It is intended to allow key staff access to the repository’s functioning without the need for them to explicitly request data from the RMS manager. 
The only edit functionality available to this person is of their own personal details. They cannot edit their role within the system.
13	TSD staff
At least initially this is the same as the RMS Viewer role, i.e. it is a read only RMS wide role. It may be that later some edit functionality can be added to this role, dealing with TSD reporting their tasks, but this will be for the RMS manager to request and negotiate with TSD, if it ever seems like a good idea.
The only edit functionality available to this person is of their own personal details. They cannot edit their role within the system.
B. External Roles
14	Data provider	
Can view all data relating to DTPs, DUPs, DTAs, studies, objects relating to their organisation – i.e. that has been provided by their organisation. Can also view details of any people belonging to the same organisation.
Can edit data relating to studies and objects relating to (i.e. provided by) their organisation, as well as their own personal details. The key function of this role is to complete metadata requirements for studies and objects to be transferred to the system. This includes repository specific access requirements as well as the more general ECRIN schema metadata. The decisions about the progress of any transfer process, and its record in the system, will remain, however, the responsibility of the RMS manager, not the data providers.
15	Data requester
Can view all data linked to the DUPs and DUAs relating to their organisation. Can also view details of any people belonging to the same organisation. The role is designed only to help requesters monitor the progress of their request processes.
Cannot edit data, other their own personal details.

Users and People
The users at any one time will be a subset of ‘people’, which is the collection of all people who are, or have been, important to the RMS. This may include, for example, lawyers and administrators who are involved in DTAs but who do not use the RMS directly themselves, as well as past users.
Users may (and will) have their rights revoked but people should never be deleted from the system, their names and details are required to support record data.
The ‘source of truth’ about people is the people data, not the user data. The people table will hold details of the person’s name, contract emails / phones, job designation, organisation name and id. It is the people data that is viewed and edited as the person’s details within the RMS.
Someone must be a ‘person’, i.e. have a record in the people table, before they can become a user. People will initially be established by the RMS manager, as required.
If and when a person is made a user they will be given a role (maintained in the user system) and their names, person id, organisation name and id must be transferred to the user management system, where it can be made part of the available ‘claims’ for that user. 
The user role given to the person, together with an indication of whether it is active, should also be recorded in or at least available to the persons table, to make information retrieval easier. If a person’s user status changes (is revoked, or the role changes) that change should be immediately available to, or transferred to, the people table.
Similarly if the person’s details change any changes to the claims data should be transferred to the user service so that claims data can be kept up to date.
After initial authentication, the front end system should be able to obtain user details from the people table (as well as the user service). The backend system should be able to obtain details of the current user (as scoped per API request) from the user authentication service.
To be clear, the people data should be held within the RMS system and database. The user data should be within the user service and associated user authorisation service. This makes life a little more complex but the distinction is necessary because the user service and authorisation may be changed (e.g. to an external service) in the future.
N.B. #1 Additional end points required include those related to viewing / editing people details and also: DTPs by organisation, DUPs by organisation (and associated data), Studies by organisation, Objects by organisation, and People by organisation.
N.B. #2 Some aspects / implications of viewing of people data will need to be checked with Mihaela to ensure legal compliance.
