This page collects tips on how to create clean architecture.

## Non-functional requirements

The main non-functional requirements for our project are:

* easy to understand (and pleasure to read the code)
* easy to extend (and pleasure to write the code)
* easy to test (and really tested)

## Top-level package design

Top-level packages (= Django apps) should follow this architecture:

TBA diagram

Component     | Description | Interface | Size
------------- | ----------- | --------- | ----- 
views         | web controllers | http request, http response | as thin as possible
management    | console controllers | command line arguments, console output | as thin as possible
services      | use cases (procedural glue) | arguments, DB, file system |  as thin as possible
core          | algorithms (data transformations) | pure functions | the more the better
models        | entities and their managers | method arguments, DB | as thin as possible


You should strive to put as much functionality as possible into pure functions (in the core sub-package). Pure functions depend only on their input parameters and have no side-effects. The advantage of pure functions is that they are easy to understand, easy to test and it's also easy to create new functionality by combining pure functions.

### References
[The Clean Architecture in Python (video)](https://www.youtube.com/watch?v=DJtef410XaM)