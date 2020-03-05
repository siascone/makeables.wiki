# Frontend Routes
Component organization:

* `Root`
    * `App`
        * `NavBar`
        * (main component)
        * `Footer`

The following routes, defined in `App`, will render components between the `NavBar` and the `Footer`.
* `/`
    * `Home`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/projects`
    * `ProjectsIndex`
* `/projects/:id`
    * `ProjectShow`
* `/projects/create`
    * `ProjectForm`
* `/projects/:id/edit`
    * `ProjectForm`