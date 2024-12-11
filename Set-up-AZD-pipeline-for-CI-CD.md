Following the azd doc: [Configure a pipeline and push updates](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/configure-devops-pipeline?tabs=GitHub)

1. Create a pipeline definition `azure-dev.yml`.
    + You can refer to the following samples:
        + [Create a pipeline definition](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/configure-devops-pipeline?tabs=GitHub#create-a-pipeline-definition)
        + [todo-nodejs-mongo](https://github.com/Azure-Samples/todo-nodejs-mongo/blob/main/.github/workflows/azure-dev.yml)
        + [spring-petclinic-microservices](https://github.com/azure-javaee/spring-petclinic-microservices/blob/sjad/.github/workflows/azure-dev.yml)
2. Run `azd pipeline config` command to configure a CI/CD pipeline, in which 
    + Creates and configures a service principal for the app on the Azure subscription.
    + Steps you to create and configure a GitHub or Azure DevOps repository and commit code to it.
    + Creates a secure connection between Azure and your repository.
    + Runs the GitHub action when you check in the workflow file.
3. You can check the environment variables in the repository settings, and view the federated credentials of the AAD application on Azure.
    ![image](https://github.com/user-attachments/assets/b62703fe-e0db-45e3-b112-7f97e4963979)

    ![image](https://github.com/user-attachments/assets/ea29c43e-0f2d-49db-868a-e3e2829ce83d)

