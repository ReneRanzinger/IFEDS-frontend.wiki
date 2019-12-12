This version is an extension of the [[prototype|Design:-Prototype]] to make it a solid deploy-able system.

# General changes
* Application will have a logo in the top left corner which can also be changed when setting up a system
* Application has a name that can be changed

# Public interface
no changes

# Account management
* Two permission levels (Admin, user)
* Sign up page (if its an open system)
* User profile page
* Change user profile information
* Change password
* Change email

# Administration
* User with the admin permission have additional settings page
  * Change Application name
  * Change between open and closed group system (open = everybody can register, closed = only Admins can register new people)
* Admins can register new people
* Admins can modify dictionaries

# Dashboard
* Tile with the number of samples (links to the sample list)
* Tile with the number of datasets (links to the dataset list)
* Tile with the basic user information (links to the user profile page)
* Tile with recent activity

# Database
* Timestamps (created/updated) for samples
* Timestamp (created/updated) for datasets

# Datasets
* Add an option to link a dataset to another dataset that link has a type (dictionary controlled)
  * Replicate
  * Same project