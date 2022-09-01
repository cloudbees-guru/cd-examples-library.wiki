# Overview & Context
This pipeline is there to demonstrate how to implement blue-green-deploymet scenarios.

There are two "productive" environments involved: An active (blue) and a standby (green) production environment.

# How to use
Run the pipeline & approve the approval.

# What is demonstrated
The pipeline first determines which of the two environments is the standby environment by reading the property /myPipeline/ProductionColor. It will then deploy to this one.
After the deployment, there is a manual approval (going to the "admin" group) as exit gate.
After this, the traffic is then routed to the now new "active" environment and the label ("/myPipeline/ProductionColor").