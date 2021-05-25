This is a guide to setting up a Cardinal cluster as an orchestrator on Google Cloud.

These steps are adapted from Google's [docs](https://cloud.google.com/kubernetes-engine/docs/tutorials/hello-app?hl=en_US#building_the_container_image) with some Cardinal-specific steps.

1. Repo setup
    * Log into your Google Cloud account and navigate to your project. If you are the root account, you should not have any permissions issues for the remaining steps. If working with an IAM account, make sure the account has "Editor" permissions at least.
    * Open the shell in your project ("code" icon at the top right of the page).
    * Clone this repo into your project workspace using the shell, and change directories into it.

        `git clone https://github.com/multiparty/cardinal.git`

        `cd cardinal`

2. Docker
    * Run the following command to set your project ID to make future steps easier. (You can find your project ID on the landing page of the project under "Project Info" on the top left)

        `export PROJECT_ID={PROJECT_ID}`
    * Move the Dockerfile in the `gke_docker` directory into the main `cardinal` directory.

        `mv gke_docker/Dockerfile .`

   * Edit the Dockerfile to reflect the project and region of the cluster you will create. Then enter the AWS credentials for the account in which your dataset is stored, the bucket and key names for your dataset, and the bucket name to write the output of the computation to. If you intend to start multiple clusters (i.e. one for each party) in this project, you will need to edit, build, and push this Dockerfile for each one.
    * The easiest way to work with Docker images in GCP is using Google's Container Registry, so we will be pushing our image(s) to that. If prompted, authorize Cloud Shell to make Google Cloud API calls.
        * Run `docker build -t gcr.io/${PROJECT_ID}/cardinal:{tag} .` where `tag` can be filled with anything that helps you identify what version of this image you are using.
        * Run `gcloud services enable containerregistry.googleapis.com` to enable the Container Registry API.
        * Run `gcloud auth configure-docker` to authenticate to the Container Registry API
        * Run `docker push gcr.io/${PROJECT_ID}/cardinal:{tag}` to push the image to the Container Registry.

3. Google Kubernetes Engine - Creating the cluster

    Now that the image(s) you will use are ready, we can create clusters and deploy the images there.
    * Navigate to the "Kubernetes Engine" tab from the menu on the left side.
    * Click "Create" under the "Clusters" tab, and choose the "Standard" option
    * Name your cluster in the "Name" field.
    * Select a zone from the drop-down. **The prefix should match the region you specified in your Dockerfile.**
    * On the sidebar on the left side, navigate to **Nodes Pools > default-pool > Security** and click the "Allow full access to all Cloud APIs" option. This is so that your cluster can read what IP addresses are available to it and then create new Kubernetes resources as needed.
    * Finish by clicking "Create" at the bottom of the page.

4. Kubernetes - Deploying your Cardinal image(s)

    Once the cluster is created, you will need to give it the right permissions and then deploy Cardinal onto it.
    * Go back to the shell and make sure you are still in the `cardinal` directory.
    * Run `gcloud container clusters get-credentials {NAME} --zone {ZONE}` where `ZONE` is the zone you specified when you made the cluster. This will allow you to run `kubectl` commands on this cluster in the shell.
    * Run `kubectl apply -f role_def.yaml` and `kubectl apply -f role_binding_def.yaml` to give the cluster full Kubernetes API permissions.
    * Return to the Google Kubernetes Engine console and go to the "Workloads" tab on the left side.
        * Click "Deploy" either in the top menu or in the center of the page.
        * In the "Container" section, select "Existing container image".
        * In the "Image path" field, click "Select".
        * In the "Select container image" pane, select the `cardinal` image you pushed to Container Registry and click "Select".
        * In the "Container" section, click "Done", then click "Continue".
        * In the "Configuration" section, under "Labels", enter "app" for "Key" and your deployment name for "Value" (these should auto-fill anyway).
        * Under "Configuration YAML", click "View YAML". This opens a YAML configuration file representing the two Kubernetes API resources about to be deployed into your cluster: one Deployment, and one HorizontalPodAutoscaler for that Deployment.
        * Click "Close", then click "Deploy".
        * When the Deployment Pods are ready, the Deployment details page opens.
   * Click "Expose" from the Deployment details page. (If there is not already an info box present with this button, it will be under the "Actions" menu)
        * Set the "Target port" to 5000. If you changed the `PORT` environment variable in your Dockerfile, then set the "Target port" to that value.
        * From the "Service type" drop-down list, select "Load balancer".
        * Click "Expose" to create the Kubernetes Service.
        * When the Load Balancer is ready, the Service details page opens.
        * You can find the external IP address near the bottom of this page. Test that the deployment worked by going to this IP address - you should just see the word "homepage" when you do so.

5. IP Addresses

    The last thing that your cluster(s) needs in order to run workflows is a set of allocated external IP addresses.
    * Navigate to the "VPC Network" tab in the main project sidebar on the left.
    * For each cluster you have, allocate the following IP addresses:
        * A number of IP addresses whose description says "congregation". Each cluster will need a "congregation" IP address for each workflow, but for a toy example, one "congregation" IP address per cluster is enough.
        * A number of IP addresses whose description says "jiff_server". Only one IP per workflow is required, so for a toy example, just one "jiff_server" IP address is required.

You are now set up to run workflows using Cardinal! You can follow the instructions at [[Workflows]] to begin.
