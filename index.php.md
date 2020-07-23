# First in the stack

**Location:** /index.php

This document is incredibly simple.

It looks for a file named "new_install" in the root directory it is in, loads installer.php if it finds it, and /main/bootstrap.php if it doesn't.

I strongly recommend not altering this logic, as much of Vogon relies on there not being any output too early. It will still work, but it may break default behavior, and will certainly break how your Views render.