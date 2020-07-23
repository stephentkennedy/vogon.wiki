# Logic starts here

This document parses the URI and loads a controller based on the first variable piece. The controller it loads is defined in the route table.

Its default behavior is to spit out the database error it encounters if a route cannot be found. This can easily be replaced with 404 logic if you're building a project that requires it.