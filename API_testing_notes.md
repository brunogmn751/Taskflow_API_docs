# What the API does (after reading yaml file)


This API allows the developer to create a project and manage the tasks within it, you're able to create, update and delete the tasks.

**Observations:**

- Seems that you can't delete a project 
- There is no way to GET a single task by it's ID, only a list of tasks from the project
- There is no way to retrieve the project if you lose its id
- At this moment there is no way to change the project's name or description
- The API erases all projects and tasks when it goes idle
 

### /projects (POST)

A post request to this endpoint creates a new project, the request requires a body with a **name** and description(optional).

### /tasks (POST)

A post request to the task endpoint creates a new task within a project, the request requires a body with the **project_id**, from the project this task will be part of, a **title** and description(optional).

### /projects/{project_id}/tasks (GET)

A request to this endpoint retrieves an object with the id of the project, number of tasks and an array with all the tasks, the request requires the **project_id** parameter from the project you want to retrieve.

### /tasks/{task_id} (PATCH)

A patch request to this endpoint updates one or more properties of the task, the title, status or description. at least one of them is required on the body of the request and the task_id is required as a parameter.

### /tasks/{task_id} (DELETE)

A delete request to this endpoint erases the task permanently. The task_id is required as a parameter.

*****************

# Testing

url: https://test-writechoice.onrender.com/

API key: tf-live-4a8f2c1e9b3d7e6a 

**First request**: took 22.5s, other requests took .3s. Waking up the API a second time took 12s

trying to send a request without an API key returns 401

    "error": "Unauthorized",
	"message": "Missing or invalid API key. Provide a valid key in the Authorization header as: Bearer <api_key>"

trying to alter the key or not using the Bearer token preset in insomnia also returned this error

### Creating a project

Sending request with an empty body returns 400

    "error": "Bad Request",
	"message": "The 'name' field is required and must be a non-empty string."

Sending a body with a name returned the object and code 201:

    {
	"project_id": "94468e0b-d429-4115-93cd-1721084a5652",
	"name": "Teste",
	"description": null,
	"created_at": "2026-12-01T11:26:23.727Z"
    }

Description works as well, this will be the project used for further testing:

    {
	"project_id": "a814c1be-6437-49dd-9888-9ab458db6eb8",
	"name": "Teste 2",
	"description": "Descrição",
	"created_at": "2026-12-01T11:28:37.484Z"
    }

my project_id: a814c1be-6437-49dd-9888-9ab458db6eb8

Creating a project fails with code 400 if the name string is empty, as expected:

    {
	"error": "Bad Request",
	"message": "The 'title' field is required and must be a non-empty string."
    }

### Adding tasks

400 codes work as expected, empty body request asks for project_id and resquest with only project_id asks for a title.

A request with the project_id and title is successful and returns the task object:

    {
	"task_id": "53935fae-feb0-43fb-8177-76b553025025",
	"project_id": "a814c1be-6437-49dd-9888-9ab458db6eb8",
	"title": "testar a API",
	"description": null,
	"status": "pending",
	"created_at": "2026-12-01T11:37:35.131Z",
	"updated_at": "2026-12-01T11:37:35.131Z"
    }

Adding a description also works:

    {
	"task_id": "8c48a194-87ef-4c13-905d-38638d1bdf21",
	"project_id": "a814c1be-6437-49dd-9888-9ab458db6eb8",
	"title": "testar o endpoint de tasks",
	"description": "Descrições funcionam?",
	"status": "pending",
	"created_at": "2026-12-01T11:39:29.505Z",
	"updated_at": "2026-12-01T11:39:29.505Z"
    }

Using a project_id that doesn't exist returns a 404 code as expected

    {
	"error": "Not Found",
	"message": "No project found with project_id 'a814b458db6eb8'. Create a project first using POST /projects."
    }

All tasks are created with "pending status"

Creating a task fails with code 400 if the title string is empty as expected: 

    {
	"error": "Bad Request",
	"message": "The 'title' field is required and must be a non-empty string."
    }


### Getting Task List

Get request to the url https://test-writechoice.onrender.com/projects/a814c1be-6437-49dd-9888-9ab458db6eb8/tasks returned an object with the id of the project, number of tasks, and an array with all of my objects inside:

    {
        "project_id": "a814c1be-6437-49dd-9888-9ab458db6eb8",
        "total": 3,
        "tasks": [
            {
                "task_id": "53935fae-feb0-43fb-8177-76b553025025",
                "project_id": "a814c1be-6437-49dd-9888-9ab458db6eb8",
                "title": "testar a API",
                "description": null,
                "status": "pending",
                "created_at": "2026-12-01T11:37:35.131Z",
                "updated_at": "2026-12-01T11:37:35.131Z"
            },
            {
                "task_id": "8c48a194-87ef-4c13-905d-38638d1bdf21",
                "project_id": "a814c1be-6437-49dd-9888-9ab458db6eb8",
                "title": "testar o endpoint de tasks",
                "description": "Descrições funcionam?",
                "status": "pending",
                "created_at": "2026-12-01T11:39:29.505Z",
                "updated_at": "2026-12-01T11:39:29.505Z"
            },
            {
                "task_id": "6186dc75-5561-461d-a958-d82bf867388c",
                "project_id": "a814c1be-6437-49dd-9888-9ab458db6eb8",
                "title": "task 3",
                "description": "mais tasks",
                "status": "pending",
                "created_at": "2026-12-01T11:41:57.066Z",
                "updated_at": "2026-12-01T11:41:57.066Z"
            }
        ]
    }

Using a non-existent project_id respond with 404 code as expected.

It works even if there are no tasks in the project yet

    {
	"project_id": "c3859fcc-964b-4324-9be6-4c0b12824fc4",
	"total": 0,
	"tasks": []
    }



### Updating tasks

**previous project was erased when the API went idle, a new one was created for further testing**

Updating tasks works but **sending an empty body with the request still responds with code 200 and returns the tasks as it is**

![Empty body request being ignored](screenshots/empty_task_patch.png)

Trying to update the task with an invalid status gives the expected error code and message

updating works:

    {
	"task_id": "ca2ee288-0133-42ed-ba20-39d4e8034eb4",
	"project_id": "8b42f897-655b-4052-8941-7a6912ea3f02",
	"title": "task 2",
	"description": "descrição atualizada",
	"status": "done",
	"created_at": "2026-12-01T12:38:50.830Z",
	"updated_at": "2026-12-01T12:43:43.356Z"
    }

updating a task that doesn't exist returns the expected 404 code

Tasks can go straight from 'pending' to 'done' and vice-versa with no problem

status updates don't allow capital letters:

    {
	"error": "Bad Request",
	"message": "Invalid status 'Done'. Allowed values are: pending, in_progress, done."
    }

project_id can't be updated, trying to move a task from a project to another just ignored the body of the request as if it was empty

### Deleting tasks

trying to delete a task worked, and returned code 200:

    {
	"message": "Task '8fadeb93-723f-453a-a61f-11560a7a7275' was successfully deleted."
    }

trying to delete a task that doesn't exist or that was deleted exist returns the expected 404 code



