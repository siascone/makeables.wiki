# Backend Routes
## HTML
* `GET/` `StaticPagesController#root`
## API Endpoints
### users
* `GET /api/users/:id` - returns user info: username, project list
* `POST /api/users` - sign up
### sessions
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### projects
* `GET /api/projects` - returns relevant projects(filtered by data/params)
* `GET /api/projects/:id` - returns project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - delete a project
### comments
* `GET /api/comments` - returns relevant comments(filtered by `project_id`)
* `POST /api/comments` - creates a comment
* `DELETE /api/comments/:id` - deletes a comment
