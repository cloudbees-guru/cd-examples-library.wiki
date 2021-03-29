# Triggered by Jenkins example

This examples shows a Jenkins/CloudBees CI job triggering a CloudBees CD/RO release.

First created: 29th March 2021 (pcherry)
* Jenkins version: 2.277.1.2-rolling
* CloudBees CD plugin for Jenkins: 1.1.19
* CloudBees CD version: 10.1.0.145850

Last update: 29th March 2021 (pcherry)
* as above

Last tested date: 29th March 2021 (pcherry)
* as above

## Setup

Assuming all the CD DSL has been imported from this project.

1. Install the CloudBees CD plugin for Jenkins
2. Configure a CD configuration for this plugin
3. Import the Jenkins job contained [here](https://github.com/cloudbees-guru/cd-examples-library/blob/main/jenkins-jobs/pipeline-triggers-cd-release.xml).  Call it "pipeline-triggers-cd-release" and put it in a folder called "cd-example-library"

## How to use

1. In Jenkins/CloudBees CI run the created job (e.g. /cd-example-library/job/pipeline-triggers-cd-release)
2. In CloudBees CD open the release "Triggered by Jenkins" in the "Examples Library" project
3. Show the automatically created Built Details view (by clicking on the Jenkins icon in the pipeline run line)
4. Show the additional information created by "Get Build Details" by opening the stage summary view

## Screenshots

![ciBuildDetails](https://github.com/cloudbees-guru/cd-examples-library/blob/main/wiki-images/triggered-by-jenkins-01.png)

## For CloudBees SA EMEA team
This has been set up on Guru CI (shared demos controller) and CD (Examples Library project)