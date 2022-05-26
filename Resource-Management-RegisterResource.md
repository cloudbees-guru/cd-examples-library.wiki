### This SSC and its associated Procedure allows a user without full permissions to create resources and add an ACL entry to the resource associated an existing or new group.

[[https://github.com/cloudbees-guru/cd-examples-library/blob/main/wiki-images/resource-man-1.png]]

### Parameters explained

Parameter | Description | Default
--- | --- | ---
`Resource Name` | Name of the resource to be created, this is validated to ensure the resource does not already exists | `none`
`Zone name to create the resource` | The list is populated with current zones visible to the user  | `"default"`
`Register with existing or new group` | Once the resource is created, an ACL entry is added to the resource so the requester can configure the resource, options are existing, new, don't register | `none`
`Agent Host Name` | The actual hostname that the resource can be connected to, this is optional as at the time of creation this information may not be known  | `none`
`HostType` | `Depending on the licence used with CD, the appropriate HostType must be set, if set incorrectly the creation of the resource will fail` | `"REGISTERED"`
`Default Workspace` | Optionally supply workspace name, the list is populated with current workspaces visible to the user | `none`
`Default Workspace` | Optionally supply default shell | `none`
`Default Workspace` | Optionally supply repository names, the list is populated with current repositories visible to the user | `none`
`Default Workspace` | Optionally supply pool name to associate, the list is populated with current pools visible to the user | `none`
`Default Workspace` | Optionally supply pool name to associate, the list is populated with current pools visible to the user | `none`


### We can see options available for registering

[[https://github.com/cloudbees-guru/cd-examples-library/blob/main/wiki-images/resource-man-2.png]]

### If create a new group is selected, an additional text entry is displayed, this is validated to ensure the group does not exist 
[[https://github.com/cloudbees-guru/cd-examples-library/blob/main/wiki-images/resource-man-3.png]]