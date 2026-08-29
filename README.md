Name: Beatrice Peter
Email: bp548468@gmail.com

TASK A- Setting up Github Repository
Prerequisites:
A github account (github.com) - signed in
Git installation on your computer- you can check for typing git –version in terminal
A computer with internet and a web browser 
A code editor like vs code
Steps:
On GitHub dashboard, click the green "New" button -> Expected result: "Create a new repository" form opens
Enter repository name (e.g., my-first-project) -> Expected: Name field is filled, no error about duplicate name
Leave it Public and click "Create repository" -> Expected: Empty repository page with quick setup instructions appears
Click Code button and copy HTTPS URL -> Expected: URL copied to clipboard
Open terminal and run git clone [paste URL] -> Expected: Folder downloads to your computer
Create a file README.md with some text -> Expected: File appears in folder
Run git add . -> Expected: File staged (no error)
Run git commit -m "Initial commit" -> Expected: Commit created
Run git push origin main -> Expected: Code appears on GitHub website





Troubleshooting: Most common error = authentication failed when pushing. Fix: Check login, use Personal Access Token.

B) API Reference Entry
Create a New Task
HTTP Method: POST
Endpoint: /api/v1/projects/{projectId}/tasks
Description
This endpoint allows an authenticated user to create a new task within a specific project. The user must have permission to create tasks in the project. A task contains a title, an optional description, an assignee, a due date, and a priority level.

Request Parameters
Path Parameter
Name
Data Type
Required
Description
projectId
String
Yes
The unique ID of the project where the new task will be created.

Query Parameters
This endpoint does not use any query parameters.
Body Parameters
Name
Data Type
Required
Description
title
String
Yes
The title or name of the task.
description
String
No
Additional information about the task.
assigneeId
String
Yes
The unique ID of the user assigned to the task.
dueDate
String
Yes
The date when the task should be completed, using the YYYY-MM-DD format.
priority
String
Yes
The priority level of the task. Accepted values are low, medium, or high.


Request Headers
Header
Required
Description
Authorization
Yes
Contains the authentication token. The format is Bearer <access_token>.
Content-Type
Yes
Specifies that the request body is in JSON format.
Accept
Yes
Specifies that the client expects a JSON response.


Example Request Body
{
  "title": "Prepare project presentation",
  "description": "Create the slides and prepare notes for the final project presentation.",
  "assigneeId": "user_2048",
  "dueDate": "2026-09-15",
  "priority": "high"
}


Possible HTTP Response Codes
Status Code
Explanation
201 Created
The task was successfully created.
400 Bad Request
The request contains invalid data, missing required information, or incorrectly formatted JSON.
401 Unauthorized
The authentication token is missing, invalid, or expired.
403 Forbidden
The user is authenticated but does not have permission to create a task in the project.
404 Not Found
The specified project or assignee user could not be found.
409 Conflict
The request conflicts with an existing resource or project rule.
422 Unprocessable Entity
The request is correctly formatted, but one or more values fail validation, such as an invalid priority level.
500 Internal Server Error
An unexpected error occurred on the server.
503 Service Unavailable
The API is temporarily unavailable because of maintenance or server overload.


Example Successful Response
HTTP Status: 201 Created
{
  "id": "task_78901",
  "projectId": "proj_1024",
  "title": "Prepare project presentation",
  "description": "Create the slides and prepare notes for the final project presentation.",
  "assignee": {
    "id": "user_2048",
    "name": "Jane Mwangi"
  },
  "dueDate": "2026-09-15",
  "priority": "high",
  "status": "pending",
  "createdAt": "2026-08-29T18:45:00Z",
  "updatedAt": "2026-08-29T18:45:00Z"
}


Response Fields
Field
Data Type
Description
id
String
The unique ID of the newly created task.
projectId
String
The ID of the project containing the task.
title
String
The title of the task.
description
String
Additional information about the task.
assignee
Object
Contains information about the user assigned to the task.
assignee.id
String
The unique ID of the assigned user.
assignee.name
String
The name of the assigned user.
dueDate
String
The task's due date.
priority
String
The task's priority: low, medium, or high.
status
String
The current status of the task. A newly created task has a status of pending.
createdAt
String
The date and time when the task was created.
updatedAt
String
The date and time when the task was last updated.

Summary
The POST /api/v1/projects/{projectId}/tasks endpoint is used to create a new task in a project management application. The request requires authentication and includes the task title, assignee, due date, and priority. The description is optional. When successful, the API returns a 201 Created response containing the details of the newly created task.
