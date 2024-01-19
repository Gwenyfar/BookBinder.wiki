## Deployment to Azure App Service Using GitHub Actions
This Api was deployed to two azure app service plans, windows and Linux; the deployment process for both cases is described here.
### Prerequisites
- Ensure you have an azure account with an active subscription.
- On azure portal click on new resource and select web app.
- Ensure you have basic knowledge of GitHub actions.
### Basics
1. If you don't have an existing resource group on your account, create one for your web application. 
*Note that a resource group is used to classify a group of related azure resources that can exchange data between themselves. The resource group for this web app is named bookbinder.*
2. Choose the specifics of your application like the runtime stack e.g. `.NET 7`, for the publish options, choose `code`, then choose the region you want your datacenter to be located e.g. `central US`.
3. Pick windows as your operating system if you're deploying to a windows web server or Linux for a Linux web server.
4. Choose a pricing plan, select the free plan for development; find out more about pricing plans [here](https://azure.microsoft.com/en-us/pricing/details/app-service/windows/).
### Deployment
You can choose to enable GitHub actions from the deployment section, or you can configure this after you've created the web app on azure.
If you enable GitHub actions, a workflow automation file will be generated for you by default.
- Select the GitHub account containing the project repository.
- Select an organisation if the project belongs to one.
- Select the branch you want to deploy; in this case the main branch was deployed.
- Preview the workflow file created for you by default.
  - Ensure you have the appropriate trigger(s) for your workflow.
  - Declare any variables you want to use in your workflow file.
  - Change values of some variables to what you would prefer e.g. the output directory for the published application might not be in the directory of your preference.
  - Ensure you're using the correct versions of the actions with their correct inputs.
- You can go ahead and create your app service now.

### You can write the workflow yourself
  > *If you decide to not enable GitHub actions and you want to create the workflow file yourself, do so from GitHub as follows;*
  > - Without enabling GitHub actions, create the App service.
  > - Navigate to the newly created resource and click on **download publish profile**.
  > - Copy the downloaded data and enter it as a secret in your GitHub repository.
  > - You can now go to the `Actions` tab of your repo and create a workflow for deployment from scratch or using a template.
  > - In your deployment job section reference your publish profile in the appropriate section like so;
  >   
  > ```
  >   name: Deploy to Azure Web App
  >      uses: azure/webapps-deploy@v2
  >      with:
  >        app-name: 'YOUR_APP'
  >        publish-profile: ${{secrets.YOUR_APP_PUBLISH_PROFILE}}
  >        package: .
  > ```

Trigger the workflow to deploy your application.

> **Note**
> For a Linux application you follow basically the same steps as above, but **specify your `OS` as `Linux` both on azure portal and in your workflow file**.
>  - Lastly, in the `General settings` tab of your app configuration on azure portal, set the *start up command* to
>  - ```
>    dotnet your_app.dll
>    ```
>   + This is necessary for bash to known exactly what command to run in order to launch your application.
