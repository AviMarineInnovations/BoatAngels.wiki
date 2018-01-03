## development process
* each push to master will be reviewed by a peer. We will use the pull request on shared repository method as described [here](https://yangsu.github.io/pull-request-tutorial/)
* the code will be written according to Android studio standard style guide - https://google.github.io/styleguide/javaguide.html.
* The code will contain no errors or warnings

## Architecture
* the application will be designed for the minimum Android version X
* no heavy libraries will be used unless absulutely necessary (for instance Guava)
* the code will be properly unit tested 
* the code will be designed as decoupled as possible. Interfaces will be used where necessary for instance the DAL
* no direct access to the DB by the developer will be made. The application shall be able to start working from an empty DB.

## version control
* no passwords or private tokens will be uploaded to git
* no large files or dependencies will be saved to git (larger than 500kb)