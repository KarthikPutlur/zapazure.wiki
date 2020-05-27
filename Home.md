                           **** **OWASP ZAP automated scan using Azure DevOps pipelines******


**Prerequisites**
●	Azure Devops Project to create a build pipeline for the zap container
●	Azure Devops Project repo to push the scan report.
●	Git Credentials for the Azure Devops Project which stores the scan report.
●	“Dockerfile” and Zap context file.
●	Zap context file - “<file>.context” generated using manual configuration on a ZAP tool running on a local machine and then exported as a file. This context file includes the authentication information as well.

