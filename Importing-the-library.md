To import the library on your CloudBees CD/RO system, follow these steps:

1. Make sure git is installed on the CloudBees CD/RO server (where the local agent resides), e.g. by running 'yum install git'.

Steps 2 and 3 vary depending on the CD/RO version being used.

For CD/RO versions up to 10.2.x:
2. Go to DevOps Essentials->Platform Home page->Administration->Source Control and click 'Create Configuration'.  Enter the following details:
    1. SCM Type: Git
    2. Configuration name: Cloudbees
    3. Leave everything else empty and Save
3. Go to the Service Catalog in CloudBees CD/RO and use the item called "Import DSL from Git" with the following values:
   1. Git Plugin Configuration: CloudBees
   2. Git Repository: https://github.com/cloudbees-guru/cd-examples-library.git
   3. Repository Branch: main
   4. Resource Name: local
   5. Checkout Directory: /tmp/import-examples-library (or a path of your choice)
   6. Relative path to DSL files: cd-project-export
   7. Overwrite mode: true
   8. Delete directory after import: false

For CD/RO versions 10.3+, until EC-DslDeploy supports plugin configs in 10.3 the repo must be manually cloned locally:
2. Use git locally on the CD/RO server to clone the repo to a local directory, for example:
    1. cd /tmp
    2. git clone https://github.com/cloudbees-guru/cd-examples-library.git cd-examples-library
3. Go to the Service Catalog in CloudBees CD/RO and use the item called "Import DSL" with the following values:
   1. Resource Name: local
   2. Directory Path /tmp/cd-examples-library/cd-project-export (or similar depending on where you cloned the repo to)
   3. Overwrite: true
   4. Ignore Failed: false
   5. Local Mode: false
   6. Additional DSL Arguements: <empty>

Step 4 applies to all versions of CD/RO:
4. Go to DevOps Essentials->Procedures and run the 'ReCreateAndPublishArtifact' procedure with the following values:
   1. Upload from directory: /tmp/import-dsl-from-git (or the path you used in step 2 above)
   2. Upload filename: exampleapp.war
   3. Artifact Group: examplegroup
   4. Artifact Key: examplekey

You should now have a project in your system called 'Examples Library' with examples for you to explore.  Enjoy!

Note: Some examples use plugins that are not automatically installed with a new installation of CD/RO.  These examples should still import but will not work, and will show errors until the required plugins are installed.  Please check the individual Wiki pages for any examples you are interested in using to find out what the requirements are.  Once the required plugins are installed it may also be necessary to reimport the library.

Also note, some of the examples will not run immediately because they contain steps that require plugin configs to be created.  A plugin config contains the endpoint/URL and credentials of a working system being integrated to (e.g. a working Jenkins/CloudBees CI, JIRA etc).  Please contact your CloudBees representatives to discuss getting these examples in to a working stage in your system.  There are other examples that don't require plugins and should run immediately upon importing.
