# API Guidelines

The backend endpoints for the BRH registration site uses the REST API best practices found [here](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/). The general gist of the guidelines are as follows:
- The API should (almost) always accept and return JSON data. There are some exceptions such as submitting forms, but this should hold for the vast majority of cases.
- Endpoint paths should be named after a plural noun that identifies the resource that is being accessed/manipulated 
    - Ex: endpoints that act on students (adding students, updating student data, reading student info, etc.) should fall under the `/students` endpoint
- The action that a certain endpoint performs should be identified by the HTTP request method (POST, GET, PUT, DELETE). These methods map onto the CRUD methods Create, Read, Update, and Delete respectively 
    - Ex: to create a new student, a POST request should be sent to the `/students` endpoint
- If an error occurs, return a standard error code and `{error: <helpful error message>}` as the body of the response
    - Ex: return response code 404 if a resource is not found and something like `{error: <resource> with id <id> was not found }` for the body