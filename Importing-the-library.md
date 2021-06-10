To import the library on your CloudBees CD/RO system, follow these stesp:

1.  Go to DevOps Essentials->Platform Home page->Administration->Source Control and click 'Create Configuration'.  Enter the following details:
  a. SCM Type: Git
  b. Configuration name: Cloudbees
  c. Leave everything else empty and Save
2. Go to the Service Catalog in CloudBees CD/RO and use the item called "Import DSL from Git" with the following values:
  a.  Git Plugin Configuration: CloudBees
  b.  Git Repository: https://github.com/cloudbees-guru/cd-examples-library.git
  c.  Repository Branch: main
  d.  Resource Name: local
  e.  Checkout Directory: /tmp/import-examples-library (or a path of your choice)
  f.  Relative path to DSL files: cd-project-export
  f.  Overwrite mode: true

The repo should be cloned locally, the DSL imported and the files cleaned up again (unless you unticked 'Delete directory after import'.  You should now have a new project in your system called 'Examples Library' with examples for you to explore.
