This examples shows how to integrate with Jira using the EC-Jira Plugin

First created: 27th May 2022 (sbrown)
* CloudBees CD plugin [EC-Nexus - Version: 2.0.0.2022021822
* CloudBees CD version: 10.4.2.153852

Last update: 27th May 2022 (sbrown)
* as above

Last tested date: 27th May 2022 (sbrown)
* as above

## Setup

1. The EC-Nexus plugin needs to be already installed and promoted before importing the DSL, the plugin configuration used is called "nexus-default". Although the import process brings in the plugin configuration, the credential within the plugin configuration does not get set. The credential needs to be set manually within the configuration, when a new import occurs, that configuration gets reset. We wil make changes in due course to over come this 

## How to use

1. Run the pipeline to see the examples in action

https://flow.cloudbees.guru/flow/#pipeline-kanban/d59219de-dcd1-11ec-9927-42010a840017

