# Create new endpoint in the `{Controller Name}Controller` based on following spec:

## {Project Name} API layer project:
* Request method: {HTTP method}.
* Request path: `/api/v{version:apiVersion}/{relative path name}`.
* Request path params:
  * `{param name}` ({type}, {optional/required}): {param description}. Default {value}.
* Request body payload:
  * JSON object containing the following fields:
    * `{field name}` ({type}, {optional/required}): {field description}. Default {value}.
  * `{header}`: {header description}. 
* Request query params:
  * `{param name}` ({type}, {optional/required}): {param description}. Default {value}.
* Request headers:
  * `{header}`: {header description}.
* Response body payload:
  * JSON object containing the following fields:
    * `{field name}` ({type}): {field description}.
* Response headers:
  * `{header}`: {header description}.
* Response status codes:
  * `{code}`: {expected result description}.
* Service layer exceptions handled by `{IExceptionHandler} implementation name`.
 
## {Project Name} service layer project:
* Handler service: `{service implementation name}`.
* Handler service method: `{method name}`.
* Request model name : `{request model name}`.
* Response model name : `{response model name}`.
* Validation rules:
  * `{field name}`: {validation rule}.
* Validation errors localised using `{IStringLocalizer<marker type>}` and returned as a `ValidationException` with a list of validation errors.
* Handler exceptions:
  * `{exception type}` condition description.
 
## Tests: 
* None: The tests for this endpoint will be implemented in a separate test project.

## Documentation:
* Include XML documentation on all new added interfaces, classes and methods.

## Boundary conditions:
* Projects:
  * {Project Name}.
* Controllers:
  * {Controller Name}.
* Services:
  * {Service Name}.
