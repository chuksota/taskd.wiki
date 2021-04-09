# API-Routes

This app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Lists
  * A logged in user may create a new list, adding it to a profile without causing a refresh/redirect.
    * `POST /api/lists`
  * A logged in user may update a list, without causing a refresh/redirect.
    * `PUT /api/lists/:id`
  * A logged in user may delete a list, without causing a refresh/redirect.
    * `DELETE /api/lists/:id`

## Tasks
 * A logged in user may create a new task, adding it to a profile without causing a refresh/redirect.
    * `POST /api/lists/:id/tasks`
  * A logged in user may update a task, without causing a refresh/redirect.
    * `PUT /api/tasks/:id`
  * A logged in user may delete a task, without causing a refresh/redirect.
    * `DELETE /api/tasks/:id`

## Search
 * A logged in user may search for lists, displaying lists that match the search parameters.
    * `GET /api/search/lists/:input`
 * A logged in user may search for tasks, displaying tasks that match the search parameters.
    * `GET /api/search/tasks/:input`