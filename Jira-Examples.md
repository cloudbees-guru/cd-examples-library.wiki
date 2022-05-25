This examples shows how to integrate with Jira using the EC-Jira Plugin

First created: 25th May 2022 (sbrown)
* CloudBees CD plugin [EC-Jira - Version: 2.0.3.2022021536
* CloudBees CD version: 10.4.2.153852

Last update: 25th May 2022 (sbrown)
* as above

Last tested date: 25th May 2022 (sbrown)
* as above

## Setup

1. The EC-Jira plugin needs to be already installed and promoted before importing the DSL, the plugin configuration used is called "examples-lib-default". Although the import process brings in the plugin configuration, the credential within the plugin configuration does not get set. The credential needs to be set manually within the configuration, when a new import occurs, that configuration gets reset. We wil make changes in due course to over come this 

## How to use

1. Run the pipeline to see the examples in action

https://cbcd-examples.cloudbees.guru/flow/#pipeline-kanban/b41e22de-dc24-11ec-9e12-42010a840047

