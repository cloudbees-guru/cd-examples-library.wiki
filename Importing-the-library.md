To import the library on your CloudBees CD/RO system, follow these steps:

1. Go to DevOps Essentials->Platform Home page->Administration->Source Control and click 'Create Configuration'.  Enter the following details:
   1. SCM Type: Git
   2. Configuration name: Cloudbees
   3. Leave everything else empty and Save
2. Go to the Service Catalog in CloudBees CD/RO and use the item called "Import DSL from Git" with the following values:
   1. Git Plugin Configuration: CloudBees
   2. Git Repository: https://github.com/cloudbees-guru/cd-examples-library.git
   3. Repository Branch: main
   4. Resource Name: local
   5. Checkout Directory: /tmp/import-examples-library (or a path of your choice)
   6. Relative path to DSL files: cd-project-export
   7. Overwrite mode: true

The repo should be cloned locally, the DSL imported and the files cleaned up again (unless you unticked 'Delete directory after import').  You should now have a project in your system called 'Examples Library' with examples for you to explore.  Enjoy!
