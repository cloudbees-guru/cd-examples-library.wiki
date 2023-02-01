These instructions are intended for CloudBees staff only.

In order to export the library follow these instructions:

Option 1 - using Out Of The Box Service Catalog item

1. Go to the Service Catalog in CloudBees CD/RO and use the item called "Export DSL" with the following values:
   1. Resource Name: local
   2. Directory Path: /tmp/exports (or a path of your choice)
   3. Object Type: Project
   4. Project: Examples Library
   5. Suppress Nulls: true
   6. Suppress Defaults: true
   7. Suppress Parent: false
   8. Include ACLs: true
   9. Export ACLs to Separate DSL files: true
   10. Include All Child Objects: true
   11. Include all Child Objects in a Single DSL File: false
   12. Child Object Types to Export to Separate DSL Files: <empty>
2. SSH on to the CloudBees CD/RO server and run the following commands:
   1. cd /tmp/exports (or the path you chose above)
   2. cd projects/Examples Library/
   3. sudo tar -czvf $(date +"examples-project-%Y-%m-%d").tar.gz *
3. Download that tar file to your local machine
4. Clone this repo locally
5. Extract the tar file you created in step 2 and copy the files in to the local clone at this location: cd-project-export/projects/Examples Library
6. Commit your changes

Option 2 - using the "Export Examples Library" Service Catalog item

1. Go to the Service Catalog in CloudBees CD/RO and use the item called "Export Examples Library"
2. In the job report, go to Properties and copy the value shown for "zip_location"
3. Paste the above value into your browser and save the file
4. Clone this repo locally
5. Extract the tar file you downloaded in step 3 and copy the files in to the local clone at this location: cd-project-export/projects/Examples Library (`tar -xf examples-library-....tar.gz`)
6. Commit your changes
