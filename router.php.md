# Logic starts here

**Location:** /main/router.php

This document parses the URI and loads a controller based on the first variable piece. The controller it loads is defined in the route table. If the route is '', as it would be for someone accessing the vogon root, it will look for the blank entry in the route table.

Its default behavior is to spit out the database error it encounters if a route cannot be found. This can easily be replaced with 404 logic if you're building a project that requires it.