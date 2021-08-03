# Overview & Context
This pipeline is there to demonstrate RBAC capabilities of CD, specifically
* Members of the group "Developers" can edit the steps inside certain stages, but not in all of them.
* Members of the group "Developers" cannot delete a certain stage.
* Members of the group "Developers" cannot add additional stages to the pipeline (consequence of the above limitations)
* Members of the group "Developers" can execute the whole release pipeline, but before the prod stage there is a mandatory approval.

# Option 1: Manual Setup
To work properly, this requires a group called "Developers" to exist and a user that is (only) member of that group. The group needs to be configured properly:
1) Create Group "Developers"
2) Navigate to Administration > Server > Choose "Session" > "Add Group", type/search "Developers" > Set to "Allow/Allow/Allow/Deny" and save.

# Option 2: Imported Setup

# How to use
1) Create a new user and assign it to the group Developer.
2) Log in with that user, navigate to Release Orchestration > Pipelines
3) Open RBAC_ACLPipeline
4) Try to modify the name of a step in the first stage "Optional Stage A" (works) and add a step to that stage (works)
5) Try to modify the name of a step in the second stage "Mandatory Stage" (not allowed) and try to add a step to that stage (not allowed)
6) Run the pipeline; take care of manual steps.