## HTML
* `GET` / `StaticPagesController#root`

## Frontend Routes

* `/` - splash page before sign in
* `/signup`
* `/signin`
* `/lists` - homepage for current user after sign in
* `/lists/new` - create new list
* `/lists/:listId` - show the current list and tasks
* `/lists/:listId/:taskId` - show the details of the selected task
* `/tags/:tagId` - show the tasks with this tag
* `/s` - search a task

## API Endpoints

### users

* `POST /api/users` - sign up

### session
* `POST` `/api/session` - sign in
* `DELETE` `/api/session` - sign out

### lists

* `GET /api/lists` - returns relevant lists (filtered by data/params)
* `GET /api/lists/:list_id` - returns a list
* `POST /api/lists` - creates a list
* `PATCH /api/lists/:list_id` - edit a list
* `DELETE /api/lists/:list_id` - remove a list

### tasks

* `GET /api/lists/:list_id/tasks` - returns relevant tasks of a list (filtered by data/params)
* `POST /api/lists/:list_id/tasks` - creates a new task under the current list
* `GET /api/tasks/:task_id` - return a task
* `PATCH /api/tasks/:task_id` - edit a task
* `DELETE /api/tasks/:task_id` - delete a task

### tags
* `POST` `/api/tags` - add a tag
* `DELETE` `/api/tags` - remove a tag
