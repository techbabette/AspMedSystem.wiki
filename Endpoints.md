The following is a list of exposed endpoints with short descriptions, they can also be found at localhost:<port>/swagger when running locally.

### Initial:
GET /api/initial
<br>
Initializes data

### UseCases:
GET /api/usecases
<br>
Uses reflection to return all usecases made available by the system

### AuditLogs:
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

### Groups:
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


### Examination_terms
GET /api/examination_terms
<br>
Used for searching examination terms
<br>