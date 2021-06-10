These instructions are intended for CloudBees staff only.

In order to export the library follow these instructions:

1. Go to the Service Catalog in CloudBees CD/RO and use the item called "Export DSL" with the following values:
   1. Resource Name: local
   2. Directory Path: /tmp/exports (or a path of your choice)
   3. Object Type: Project
   4. Project: Examples Library
   5. Suppress Nulls: true
   6. Suppress Defaults: true
   7. Suppress Parent: false
   8. Include ACLs: false
   9. Include All Child Objects: true
   10. Include all Child Objects in a Single DSL File: false
   11. Child Object Types to Export to Separate DSL Files: <empty>