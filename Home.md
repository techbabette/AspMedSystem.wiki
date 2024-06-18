The system represents a simplified version of a medical system, following the least-privilege principle.

The process of a user getting a treatment prescribed follows this flow:
An examination term for an examiner is published, the user schedules an examination on that term, the examiner marks the examination as complete and can now write a report, once a report is made, the examiner can prescribe treatments based on it.

The system starts out with the following four groups after the initial data load:

* Registered, who's members have the standard permissions of a medical patient, 
* Scheduler, who's members have those same permissions but can also publish examination terms,
* Doctor, who's members can perform examinations, write reports and prescribe treatments
* Admin, who's members can view all data, review audit logs and add or remove treatments.

Every user can have permissions outside of their group and can also have their group permissions limited.