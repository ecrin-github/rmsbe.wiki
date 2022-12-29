# RMS Deletions (and orphan control)

## Basic principles and assumptions: 

Entities should not be orphaned – i.e. left in the database without a matching parent entity. When deletion is allowed, objects dependent on a deleted object should therefore also be deleted.

Studies, objects and people are entered into the system before they are linked to any DTP or DUP, and so can exist independently of DTPs and DUPs. In most cases, in practice, they would only be entered initially with the expectation that they would be added to a specific DTP.

Objects are only transferred to the repository once, in the context of a specific DTP. (It is possible, but it seems unlikely, for an object to be transferred twice. If that happens that might require a revision of these arrangements). 

If an object has been transferred to the repository it cannot be deleted from the system unless the physical file is first deleted from the repository. At present, the repository manager will  manually make the decision about whether an object should or should not be deleted – the system itself will allow it, as long as the object has not already been involved in a DUP (see note on object status below).

N.B. I think at some point a ‘status field will need to be added to the object record (possible values – ‘with data provider awaiting transfer’, ‘in repository, in checking area’, ‘in repository, available for access’, ‘removed from repository’, ‘replaced by later version’ .) This would allow better tracking of where the object is and thus if it can be deleted or not. But it would be some work integrating the changes in this field – which should largely be automatic – with the rest of the DTP process.

## DTPs
Can only be deleted if no DTA agreed
Otherwise they must remain in the system as a ‘real’ DTP, even if no objects were ever transferred. Notes should explain any deviation from normal expectations following the DTA.
If deleted – all associated study links, object links, people links, agreement details, access requirements, dataset details, pre-requisites and notes also need to be deleted. 
Deleting the studies and objects themselves would be expected if a DTP was removed but that should be the decision of the repository manager (e.g. the deletion may have just been part of correcting an error).
UI needs a check on DTP agreed date being present, and a corresponding ‘Sorry, you cannot delete this DTP’ message. The current cancel / confirm message box only displayed if deletion possible. Check can be achieved by bringing back the DTP details (GET {{base_url}}data-transfers/:dtp_id) and checking the statusId field. If 14, 15 or 16 the DTA has been agreed and deletion should be prevented. If 11, 12, 13 then it can proceed.
API has a ‘full’ DTP delete, including all attributes (DELETE {{base_url}}data-transfers/full/: id).

## DUPs
Can only be deleted if no DUA agreed
Otherwise remain in system as a ‘real’ DUP, even if no objects were ever accessed. Notes should explain any deviation from normal expectations following the DUA..
If deleted – all associated study links, objects links, people links, agreement details, pre-requisite met records and notes also need to be deleted. The studies and objects themselves would stay in the system.
UI needs a check on DUP agreed date being present, and a corresponding ‘Sorry, you cannot delete this DUP’ message. The current cancel / confirm message box only displayed if deletion possible. Check can be achieved by bringing back the DUP details (GET {{base_url}}data-uses/:dup_id ) and checking the statusId field. If 14 or 16 the DTA has been agreed and deletion should be prevented. If 11, 12, 13 then it can proceed.
API has a ‘full’ DUP delete, including all attributes (DELETE {{base_url}}data-uses/full/: id ).

## Studies
Can only be deleted if not included in any DTP or DUP (at any stage), and there are no linked objects in the system. Linked objects will therefore need to be deleted first.
UI needs a check on study involvement in DTPs / DUPs, and on linked object numbers, and a corresponding ‘Sorry, you cannot delete this Study’ message. The current cancel / confirm message box only displayed if deletion possible. 
Study involvement API call already exists, e.g. GET {{base_url}}studies/RMS-NCT00380393/involvement
This provides 2 ‘statistic’ objects, one that gives the number of linked DTPs, the other that number of linked DUPs:
<pre>
{
    "total": 2,
    "statusCode": 200,
    "messages": null,
    "data": [
        {
            "statType": "DtpTotal",
            "statValue": 1
        },
        {
            "statType": "DupTotal",
            "statValue": 3
        }
    ]
}
</pre>

In addition the call to bring back a study’s linked objects, e.g. {{base_url}}studies/’RMS-NCT00291876/objects can be used to check if there are any such objects.
There is a ‘full’ study delete that deletes all study attributes as well (but no linked objects) -, e.g. DELETE {{base_url}}studies/full/RMS-ISRCTN59878178

## Objects
Can only be deleted if not included in any DTP or DUP (at whatever stage). Linked pre-requisites must also be deleted. If a dataset any dataset details also need to be deleted.
UI needs a check on object involvement in DTPs / DUPs, and a corresponding ‘Sorry, you cannot delete this Object’ message. The current cancel / confirm message box only displayed if deletion possible. 
Object involvement API call already exists, e.g.
GET {{base_url}}data-objects/RMS-NCT01165138::80::Individual participant data/involvement which gives the same statistic pair result as the study involvement call.
API has a ‘full’ Object delete, that deletes the data object and all its direct attributes – 
DELETE {{base_url}}data-objects/full/RMS-NCT01165138::80::Individual participant data 
but at the moment NOT the associated pre-requisites and dataset details. This needs to be added to the delete call.

## Study-DTP, Study-DUP links
Can only be deleted if no objects linked to the study are linked to the corresponding DTP / DUP
UI needs a check on linked object involvement in the specified DTP or DUP.
The relevant check call needs to be added to the API

## Object-DTP link
Usually only as a precursor to deleting the object (unless simply correcting an error). Can be deleted at any time. If deleted linked pre-requisites must also be deleted (because they only exist in the context of a specific DTP-object link). If a dataset any dataset details also need to be deleted (for the same reason). This duplicates the cascade deletes when deleting the object itself but is additional insurance that records are not orphaned.
If a link is deleted as part of correcting an error, so that the object itself is not deleted, than the pre-requisites and any dataset details will need to be input again.
Deleting pre-requisites, dataset details need to be added to the deletion process.
N.B. Originally, pre-requisites and  dataset details were linked only to the objects. I added the DTP reference in the belied that objects would only ever be transferred once, and to make the structures and calls more consistent across the different DTP related attributes. That is not problematic unless an object is assigned to a DTP in error and is then required in another DTP, when some input will have to be duplicated. If that proves to be a problem then the DTP reference in these tables could be removed, but all related code would then need to be modified.

## Object-DUP link
Can be deleted at any time, but if deleted linked pre-requisites met must also be deleted. No expectation the object itself will be deleted.
Deleting pre-requisites met records needs to be added to the deletion process

## People
Can only be deleted if not linked to any DTP or DUP, whatever its status, and is not a user with a current role.
UI needs a check on person involvement in DTPs / DUPs, and a corresponding ‘Sorry, you cannot delete this Person’ message. The current cancel / confirm message box only displayed if deletion possible. 
There is an ‘involvement’ call that produces an analogous result as for DTPs and DUPs, e.g. {{base_url}}people/involvement/400100, so links to DTPs and DUPs can be checked.
Checking if a person has a current role exists in the data layer but needs to be added to the controller as a separate API call.
N.B. At the moment both the person delete call and the person ’full’ delete call delete both the person and any associated roles. The person delete call will need to be removed for greater clarity.  A person full deletion should only ever be applicable to someone who has never been involved in an DTP or DUP, either as a signatory or a data editor, and who cannot now provide any input. In that context deleting both person and role makes sense.
The API needs to be modified so that a Person delete, the person ‘full’ delete would continue to delete both person and role(s), but obviously should only ever be called with care!

## Person-DTP link, Person-DUP link
Can only be deleted if the person is not a signatory in any DTA or DUA (respectively), and is not someone who has edited details of a metadata table.
These check needs to be added to the API

## Person Role
Cannot be deleted directly, but can be revoked so that the role is not current. Will only be deleted if the person themselves are deleted (see above).

