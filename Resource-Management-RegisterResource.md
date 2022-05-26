

[[https://github.com/cloudbees-guru/cd-examples-library/blob/main/wiki-images/resource-man-1.png]]

Parameter | Description | Default
--- | --- | ---
`Resource Name` | Name of the resource to be created, this is validated to ensure the resource does not already exists | `none`
`Zone name to create the resource` | The list is populated with current zones visible to the user ` | `"default"`
`ssl.certificate.secretName` | kubernetes secret name containing the certificate. The secret needs to be created manually | `cje.example.com`
`ssl.redirection` | if certificates are not used its lilely you will want to disable ssl redirection | `true`
`storageClass.create` | if you wish for the chart to create a storage class select yes. This is a prereq of the core installation | `false`
`storageClass.name` |a name associates with the storage class | `"ssd"`
`storageClass.provisioner` | The full name of the storage class to be created, examples are (for GKE `kubernetes.io/gce-pd`), (for EKS `kubernetes.io/aws-ebs`) | `"none"`
`storageClass.type` | Type is the underlying provider, however this may not be enforced ? for now its the second part of the provisioner type | `"none"`



[[https://github.com/cloudbees-guru/cd-examples-library/blob/main/wiki-images/resource-man-2.png]]
[[https://github.com/cloudbees-guru/cd-examples-library/blob/main/wiki-images/resource-man-3.png]]