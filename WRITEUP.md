# Write-up Template

### Analyze, choose, and justify the appropriate resource option for deploying the app.

*For **both** a VM or App Service solution for the CMS app:*
- *Analyze costs, scalability, availability, and workflow*
- *Choose the appropriate solution (VM or App Service) for deploying the app*
- *Justify your choice*

For an Azure VM to be used for the CMS app, the cost would be higher and the availability would be lower. Maximum scalability, and customization of the environment is higher than if an Azure App Service is used. The workflow would be more complicated, requiring the developer (me) to configure the entire VM that the app would run in, configure a Python environment within the VM, and ensure the necessary flask endpoints were accessible over the web. For an Azure App Service, the cost is lower and the availability is higher. Though the maximum scalability of an Azure App Service is lower and the environment is less customizable than an Azure VM, the workflow is much simpler. Based on the previous analysis of pros and cons of Azure VMs vs Azure App Services, I chose an Azure App Service to host this app. This was chosen because of the reduced cost, workflow complexity, and increased out of the box capability of an Azure App Service. Using an Azure App Service allowed me to configure the runtime environment automatically with build pipelines whenever the app was redeployed through the use of YAML files, which was increcibly helpful. In addition, whenever new code was pushed these pipelines automatically rebuilt the app and synced it to Azure, saving on time (and if this was a business, developer hours spending). 

### Assess app changes that would change your decision.

*Detail how the app and any other needs would have to change for you to change your decision in the last section.* 

If the app had needs to integrate to other Linux based analytics sofware, this would have been something that affected my decisison to choose an Azure App Service to host this app. It would be much better to have the app and the required analytics software running on the same Azure VM than having each of them run in separate Azure App Services. Additionally, if increased customization of the runtime environment was needed for anything I would have chosen an Azure VM to host this app. 