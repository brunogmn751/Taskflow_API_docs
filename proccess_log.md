## Target Audience

The API is aimed at developers who want to integrate it into Discord, Slack, or other messaging app bots, website back-ends, support systems that create tasks automatically from tickets, mobile app back-ends, scripts and automations, etc.

People reading the documentation have two goals, usually in this order:

- Evaluate: decide if the API is worth integrating into their project.
- Integrate: learn how to actually use it.

### Assumed technical level

What the reader is assumed to know:

- How to make an HTTP request
- HTTP methods (GET, POST, PATCH, DELETE), status codes, and JSON

What the reader is **not** assumed to know:

- Anything about TaskFlow or its workflow (project → task → update/delete)


### What developers need to know 

- **Data is not persistent:** projects and tasks are erased when the API goes idle.
- **Save the `project_id`:** there is no way to list or retrieve projects, so a lost `project_id` can't be recovered.
- **Cold start:** the first request after the API has been idle can take up to 60 seconds (measured: 12–22s).
- **Projects can't be updated or deleted.**
- **Empty PATCH returns 200:** sending an empty body to `PATCH /tasks/{task_id}` returns the task unchanged, even though the spec says at least one field is required (see `screenshots/empty_task_patch.png`).
- **`status` is case-sensitive:** `Done` is rejected; only `pending`, `in_progress`, and `done` are accepted.
- **`project_id` can't be changed:** sending it in a PATCH is silently ignored, so tasks can't be moved between projects.
- **Don't call the API from the browser:** the API key would be exposed, so calls should go through a back-end.

