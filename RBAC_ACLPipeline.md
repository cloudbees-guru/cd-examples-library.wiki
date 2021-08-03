# Overview & Context
This pipeline is there to demonstrate RBAC capabilities of CD, specifically
* Members of the group "Developers" can edit the steps inside certain stages, but not in all of them.
* Members of the group "Developers" cannot delete a certain stage.
* Members of the group "Developers" cannot add additional stages to the pipeline (consequence of the above limitations)
* Members of the group "Developers" can execute non-prod stages but cannot execute a prod stage.

# Setup
To work properly, this requires a group called "Developers" to exist and a user that is (only) member of that group. The group needs to be configured properly:
1) Create Group "Developers"
2) Navigate to Administration > Server > Choose "Session" > "Add Group", type/search "Developers" > Set to "Allow/Allow/Allow/Deny".

# How to use