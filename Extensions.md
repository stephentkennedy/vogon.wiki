# Modularity

Extensions are intended to be completely self contained modules that can be dropped in and out of a Vogon project without much additional work.


## Structure

Modules should have the following folder structure. All folders are optional, if you don't have any relevant files, simply omit the folder.

-Main Folder

--Class (Any classes your extension needs that are not in Vogon Core)

--Controller

--Model

--View


## Dependencies

Extensions should, for the most part, only be dependent on Vogon core. If they require additional classes, controllers, models, or views to function they should all be included within the Extension's folder, as Vogon functions can be provided extensions to load resources from them.

If you have multiple Extensions using the same dependency consider forking Core and then adding your dependency to it, but keep in mind your extensions will have to update their logic to reflect this.


## Installation

Extensions should be placed into the "/main/ext" folder, and any controllers that should be routable should be added to the "route" database table.