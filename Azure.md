This is a guide to setting up Cardinal as an orchestrator on Azure.

1. Azure Kubernetes Service - Creating the cluster
    * Login to your Azure account and navigate to your directory. If you are the root account, you should not have any permissions issues for the remaining steps. For IAM accounts, please make sure you have the "Contributor" and "User Access Administrator" roles.
    * Create a resource group for your cluster under "Resource Groups".
    * Create a cluster under "Kubernetes Services" - the default settings will work.
    * Once the cluster has been created, navigate to the "Virtual Machine Scale Sets" page and you should see a virtual machine scale set has been created for your cluster. Follow the instructions [here](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/qs-configure-portal-windows-vmss#enable-system-assigned-managed-identity-on-an-existing-virtual-machine-scale-set) to give it a Managed Identity. This will grant the cluster nodes permission to access Azure services.
    * Navigate to the "Resource Groups" page again. You should see a new resource group has been created for your cluster nodes as well. The name will have the form `MC_{cluster_resource_group_name}_{cluster_name}_{cluster_location_code}`. Please make note of this resource group name.

2. Docker

    **NOTE:** For setup in Azure, you can keep the cardinal repo on your local machine. We will be building a Docker image for cardinal locally and pushing it to an image repository. This is different from setup in Google Cloud.
    * Install [Docker Desktop](https://docs.docker.com/desktop/) onto your machine and make sure it is running.
    * Make a Dockerhub account if you don't have one already.
    * Clone the cardinal repo onto your machine and change directories into it.

    `git clone https://github.com/multiparty/cardinal.git`
    
    `cd cardinal`

    * Move the Dockerfile from the `aks_docker` directory to the main cardinal directory (either on your file system or it your terminal with the following line).

    `mv aks_docker/Dockerfile .`
    * Edit the Dockerfile to reflect the subscription ID and location of your cluster and Azure directory. For the `RESOURCE_GROUP` field, please fill it out with the node resource group name that you noted down from step 1. Then enter the AWS credentials for the account where your cardinal results will be sent. If you intend to start multiple clusters (i.e. one for each party) in this Azure directory, you will need to edit, build, and push this Dockerfile for each one under a different tag.
    * In the terminal, run `docker build -t {name_of_your_Dockerhub_repo}/cardinal:{tag} .` where `tag` can be any string that helps you identify what version of this image you are working with or building. (e.g. hicsail/cardinal:aks-east1)
    * Run `docker push {name_of_your_Dockerhub_repo}/cardinal:{tag}` to push the image you just made to your Dockerhub repository.

3. Kubernetes - Deploying your Cardinal image(s)
    * Install the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) locally. 
    * Please locate the file `cardinal-depl.yaml` in the top-level directory of the cardinal repo. Edit line 19 in the file to point to the image URI of the image you pushed in step 2 (e.g. docker.io/hicsail/cardinal:aks-east1). You may also edit any lines having to do with the deployment and service names if you wish, provided they are consistent across the file.
    * In the terminal, use `az login` to authenticate to your Azure account. If you have multiple subscriptions, you will want to run `az account set --subscription "{subscription_name}"` or you will need to include the `--subscription` option for future `az` calls.
    * Run `az aks get-credentials --resource-group {your_resource_group} --name {your_AKS_cluster}` to add the cluster configuration to your Kubernetes config file. This command should also switch your current context to your Azure cluster. Test that this worked by running `kubectl get pod` - you should not see anything as we haven't deployed anything to this cluster yet!
    * Make sure you are still in the top-level directory of the cardinal repo and run `kubectl apply -f role_def.yaml` and `kubectl apply -f role_binding_def.yaml` to give the cluster full Kubernetes API permissions.
    * Make sure you are still in the top-level directory of the cardinal repo and run `kubectl apply -f cardinal-depl.yaml`. This will create a Deployment of cardinal and a LoadBalancer Service with an external IP address that you can reach.
    * You can find the external IP address of the Service either in the terminal using `kubectl get service` or in the Azure console at **Kubernetes services > {your cluster} > Services and ingresses** (on sidebar). In the browser, if you navigate to that IP with the port 5000 and you see a page with just the word "homepage" on it, that means the cardinal server is up and running.


You are now set up to run workflows using Cardinal! You can follow the instructions at [[Workflows]] to begin.
