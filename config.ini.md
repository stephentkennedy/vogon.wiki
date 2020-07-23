# Configuration File

**Location:** /main/config.ini

> ### Not directly accessible

> The default behavior of the provided Apache .htaccess file means that this config file cannot be accessed. In an apache configuration that honors .htaccess files, it should be safe to put sensitive data into this file despite the .ini format. If you are worried, please test it to ensure that behavior is correct.

The file is divided into two sections [app_constants] and [database] which are self-explanatory, but are further defined below.

## App Constants

Any entries in this section will be converted into PHP constants at loadtime. The most important of these is the URI constant, which tells vogon where it is installed relative to the $_SERVER['DOCUMENT_ROOT']. (If you installed Vogon or a Vogon project via an installer, this should be already configured for you)

## Database

These entries correspond to the information needed by the database connection.