This procedure pulls Docker images from public/private registries using Credentials that can be created at any level in CloudBees CD

First created: 10th June 2021 (fgibelin)
* CloudBees CD version: 10.1.0.145850

Last update: 10th June 2021 (fgibelin)
* as above

Last tested date: 10th June 2021 (fgibelin)
* as above

## Setup
- A CloudBees CD agent must be installed on the target maching, hosting the Docker daemon
- Credentials have to be created to be used for the docker login process

## How to use
You can use this procedure in
- a component process
- an application process
- a pipeline step task

## For CloudBees SA EMEA/APAC team
This has been set up on Guru CD (Examples Library project)