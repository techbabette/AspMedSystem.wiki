The following is a list of exposed endpoints with short descriptions, they can also be found at `localhost:<port>/swagger` when running locally.

The swagger page allows for testing all endpoints, including ones that require authentication.

The expected request formats can be found on the swagger page.

### Initial
GET /api/initial
<br>
Initializes data

### UseCases
GET /api/usecases
<br>
Uses reflection to return all usecases made available by the system

### AuditLogs
GET /api/auditlogs
<br>
Used for searching audit logs
<br>
GET /api/auditlogs/{id} 
<br>
Used for showing one audit log including data
<br>

### Auth
POST /api/auth/register
<br>
Used for user registration
<br>
POST /api/auth/login
<br>
Used for user authentication
<br>

### Groups
GET /api/groups 
<br>
Used for searching groups
<br>
GET /api/groups/{id} 
<br>
Used for showing information about a single group
<br>
POST /api/groups
<br>
Used for creating a group
<br>
PUT /api/groups/{id}
<br>
Used for updating a group, including permissions
<br>
DELETE /api/groups/{id}
<br>
Used for deleting a group
<br>

### Users
GET /api/users
<br>
Used for searching users
<br>
GET /api/users/me/information
<br>
Shows the active user information about themselves
<br>
PUT /api/users/me/information
<br>
Allows the user to change information about themselves
<br>
GET /api/users/{id}/information
<br>
Used for showing other users' information
<br>
PUT /api/users/{id}/information
<br>
Used for updating other users' information
<br>
GET api/users/me/permissions
<br>
Shows the active user their permissions
<br>
GET api/users/{id}/permissions
<br>
Used for showing other users' permissions
<br>
PUT /api/users/{id}/permissions
<br>
Used for updating users' permissions (including your own :D)
<br>
PUT /api/users/{id}/group
<br>
Used for updating users' groups
<br>
DELETE /api/Users/{id}
<br>
Used for deleting users

### Examiners
<br>
GET /api/examiners
<br>
Shows all users that can perform examinations
<br>
GET /api/examiners/{id}
<br>
Shows additional information about a user that can perform examinations.
<br>

### Examination_terms
GET /api/examination_terms
<br>
Used for searching examination terms
<br>
POST /api/examination_terms
<br>
Used for publishing examination terms
<br>
PUT /api/examination_terms/{id}
<br>
Used for updating examination terms
<br>
DELETE /api/examination_terms/{id}
<br>
Used for deleting examination terms
<br>

### Examinations
GET /api/examinations
<br>
Used for searching all examinations
<br>
GET api/examinations/{id}
<br>
Used for showing any examination
<br>
GET api/examinations/me/examiner
<br>
Used for searching examinations where the current user is the examiner
<br>
GET api/examinations/me/examinee
<br>
Used for searching examinations where the current user is the examinee
<br>
GET api/examinations/me/examiner/{id}
<br>
Used for showing examinations where the current user is the examiner
<br>
GET api/examinations/me/examinee/{id}
<br>
Used for showing examinations where the current user is the examinee
<br>
POST /api/examinations
<br>
Used for scheduling an examination (occupying a term)
<br>
POST /api/examinations/{id}/performed
<br>
Used for marking an examination as performed
<br>
DELETE /api/examinations/{id}
<br>
Used for unscheduling an examination
<br>

### Reports
GET /api/Reports
<br>
Used for searching reports
<br>
GET /api/reports/{id}
<br>
Used for showing reports
<br>
GET /api/reports/{id}/pdf
<br>
Used for showing reports in PDF form
<br>
GET /api/reports/me/examinee
<br>
Used for searching reports where the current user is the examinee
<br>
GET /api/reports/me/examiner
<br>
Used for searching reports where the current user is the examiner
<br>
GET /api/reports/me/examinee/{id}
<br>
Used for showing reports where the current user is the examinee
<br>
GET /api/reports/me/examiner/{id}
<br>
Used for showing reports where the current user is the examiner
<br>
POST /api/reports
<br>
Used for creating reports
<br>
PUT /api/reports
<br>
Used for updating reports
<br>
DELETE /api/reports
<br>
Used for deleting reports

### Treatments
<br>
GET /api/treatments
<br>
Used for searching treatments
<br>
GET /api/treatments/{id}
<br>
Used for showing treatments
<br>
POST /api/treatments
<br>
Used for creating treatments
<br>
PUT /api/treatments/{id}
<br>
Used for updating treatments
<br>
DELETE /api/treatments/{id}
<br>
Used for deleting treatments
<br>

### Prescriptions
GET /api/prescriptions
<br>
Used for searching prescriptions
<br>
GET api/prescriptions/me/prescribee
<br>
Used for searching prescriptions where the current user is the prescribee
<br>
GET api/prescriptions/me/prescriber
<br>
Used for searching prescriptions where the current user is the prescriber
<br>
GET api/prescriptions/{id}
<br>
Used for showing prescriptions
<br>
<br>
GET api/prescriptions/me/prescribee/{id}
<br>
Used for showing prescriptions where the current user is the prescribee
<br>
GET api/prescriptions/me/prescriber/{id}
<br>
Used for showing prescriptions where the current user is the prescriber
<br>
POST api/prescriptions
<br>
Used for creating prescriptions (prescribing treatments)
<br>
PUT api/prescriptions/{id}
<br>
Used for updating prescriptions
<br>
DELETE /api/prescriptions/{id}
<br>
Used for stopping prescriptions (sets the EndsAt property)