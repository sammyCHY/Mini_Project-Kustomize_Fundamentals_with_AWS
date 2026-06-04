# Mini_Project-Kustomize-Fundamentals_With_AWS

### Project: Introduction to Configuration Management in Kubernetes with Kustomize on AWS.

This Project is designed to teach new learners about the basics of Kubernetes configuration management using Kustomize, with an emphasis on AWS as the cloud platform.

Lesson 2.1 Kustomize Structure and Concepts.

**Objective:** Understand the directory structure, files and key concepts of Kustomize.

**Task and Detailed Steps:**

1. Understanding Kustomize Structure:

    - Base Directory: Contains the common, default resources for your application.
    - Overlays Directory: Contains environment-specific variations.
    - Kustomization File: `kustomization.yaml`, used to declare the resources,bases, and overlays.

2.  Key Concepts:
    - **Resources:** Kubernetes object manifests (e.g., deployments services).
    - **Bases:** Starting point of a configuration, often the generic version.
    - **Overlays:** Modifications or environment-specific settings applied to the base.

3.   Activity:
    - Create a basic directory structure:

```
Mini_Project-Kustomize-Fundamentals_With_AWS/
├── base/
│   └── deployment.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        └── kustomization.yaml
```

- Populate `deployment.yaml` with a simple deployment manifest.


  ## Lesson 2.2 Creating and Managing Resources

   **Objective:** Learn how to define and manage resources in kustomize.

   ### Tasks and Detailed Steps:
   1. Define a Basic Deployment in Base:
      - In `base/deployment.yaml` define a basic deployment (e.g., a simple NGINX server).
      - Same deployment:
    
   
   ```
   apiVersion: apps/v1    # API version for the deployment object
   kind: Deployment       # Specifies that this is a Deployment
   metadata:
   name: nginx-deployment  # Name of the deployment
   spec:                   # Specification of the deployment
   replicas: 2           # Number of replicas (pods running)
   selector:             # Selector to identify the pods
       matchLabels:
       app: nginx
   template:             # Template for the pod creation
       metadata:
       labels:
           app: nginx     # Label applied to the pod
       spec:
       containers:      
       - name: nginx    # Name of the container
           image: nginx:1.14.2  # Docker image to use for the container
           ports:
           - containerPort: 80  # Port the container will expose
    ```

2. Include the Deployment in Kustomization.yaml:
    - In `base/kustomization.yaml` reference the deployment:


```
    resources:
  - deployment.yaml # List of resource files to include in this configuration
```


3. Managing Kubernetes Objects:
    - Understand how to create and manage other common Kubernetes objects like services and pods using similar steps.


At This point I need to add extra kubernetes objects like services and pods

```
mini_project-kustomize_fundamentals_with_AWS/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        └── kustomization.yaml
```

  ### Lesson 2.3 Basic Customization Techniques

  **Objective** Learn to customize resource configuration using Kustomize.

  **Tasks and Detailed Steps:** 

1. Creating Overlays:
    - Create two overlays: `dev` and `prod` in respective directories.
    - In `overlays/dev/kustomization.yaml`, reference the base and make a simple change like increasing the number of replicas.

2. Customization Example:

    Dev Overlay (`overlays/dev/kustomization.yaml`):


```
    bases:
  - ../../base # Path to the base configuration directory
patchesStrategicMerge:
  - replica_count.yaml # List of patches to apply to the base resources
```

  
- In `overlays/dev/replica_count.yaml`, define the patch:


```
apiVersion: apps/v1 # API version for the deployment object
kind: Deployment # Specifies that this is a Deployment
metadata:
  name: nginx-deployment # Name of the deployment to patch
spec:
  replicas: 3  # Updating the number of replicas for the dev environment
```

3. Using Variables and Placeholders:
    - Discuss how Kustomize allows the use of variables and placeholders for dynamic configuration values (refer to the [kustomize documentation](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/vars/) )



## Leveraging AWS

    Expanding on leveraging AWS, specifically Amazon EKS (Elastic Kubernetes Service), for deploying and testing your kustomize configurations requires a detailed step-by-step approach. This guide is designed for beginners and will walk you through the process from creating on EKS cluster to deploying your configurations.

   ## Leveraging AWS: Using Amazon EKS with Kustomize

  **step 1:** Set Up Your AWS Account and CLI

  1. Create an AWS Account: If you don't already have an AWS account, create one at [AWS Management Console.](https://aws.amazon.com/console/)


  ![The Image shows the AWS management console](image/aws-console.png)

  2. Install AWS CLI:

    - Download and install the AWS CLI from the [official guide](https://aws.amazon.com/cli/)

    ![The Image shows the AWS-CLI](image/aws-version.png)

    - Configure the CLI with your credentials: Run `aws configure` and enter your AWS Access Key ID, Secret Access Key, and default region.

![The Image shows the aws configure](image/aws-configure.png)

Step 2: Install and Configure `eksctl`
`eksctl` is a simple CLI tool for creating clusters on EKS. It's the easiest way to get started with Amazon EKS.

    ![The Image shows CLI installation on my local computer](image/aws-version.png)

   1. Install `eksctl`:
    - Follow the installation instructions on the [`eksctl` GitHub repository](https://github.com/eksctl-io/eksctl)

   2. Configure `eksctl`:

      Below is the Installation of the `eksctl` on my local computer.

      ![The Image shows the installation of `eksctl`](image/choco-install-eksctl.png)


    - No specific configuration is required post-installation. It works with your AWS CLI configuration.

    ### Step 3: Create a EKS Cluster

1. Create a Cluster:

    - Run the following command to create a cluster (this can take several minutes):

    Before the installation of this `eks cluster` make sure the relevant permission policy is attached i.e `AdministratorAccess`

```
eksctl create cluster --name my-kustomize-cluster --version 1.18 --region us-east-1 --nodegroup-name my-nodes --node-type t2.medium --nodes 3
```


```
eksctl create cluster --name my-kustomize-cluster --version 1.35 --region us-east-1 --nodegroup-name my-nodes --node-type t3.small --nodes 1
```

  - This command creates an EKS cluster named `my-kustomize-cluster` with 3 nodes of type `t2.medium`. 


![The Image here shows the creation of "Eks Cluster"](image/eksctl-create-cluster1.png)


![The Image here shows the creation of "Eks Cluster"](image/eksctl-create-cluster2.png)


![The Image shows the EKS cluster created on AWS](image/eks-cluster-created.png)


2. Verify Cluster Creation:

    - Once the creation process is complete, verify your cluster with: `kubectl get svc`.

![The Image shows the Installation of cluster in AWS](image/kubectl-get-svc.png)

### Step 4: Deploying Kustomize Configurations to EKS

1. Prepare Your Kustomize Configuration:

    - Ensure your kustomize configuration is ready in your project directory. For instance, you should have your `base` and `overlays` directories set up as per Previous lessons.

    - The structure below is needed to achieve this task.


```
base/
├── deployment.yaml
├── service.yaml
└── kustomization.yaml

overlays/
├── dev/
│   └── kustomization.yaml
└── prod/
    └── kustomization.yaml
```


Create the structure above from the working directory using the command below:

```
mkdir -p base
mkdir -p overlays
mkdir -p overlays/dev
mkdir -p overlays/prod
```


2. Apply Configuration to EKS:

    - Select the appropriate overlay for your deployment environment. For example, If deploying to a development environment, you might choose the `dev` overlay.

    - Run the following command from the root of your project directory:

```
kubectl apply -k overlays/dev/
```

![The Image shows kubectl apply overlays](image/kubectl-apply-overlays.png)

- This applies the configurations defined in your `dev` overlay to the EKS cluster.


### Step 5: Verify Deployment

   1. Check Deployed Resources:

      - Run `kubectl get all` to see all the resources (like pods, services, deployments) that have been deployed to your cluster.
      - You should see the resources defined in your kubernetes configurations.

![The Image shows all the resources running in the cluster](image/kubectl-get-all.png)
    2. Troubleshoot if Needed:

        - If resources are not appearing as expected, use `kubectl describe` or `kubectl logs` commands to troubleshoot.

### Step 6: Clean Up Resources

1. Delete Deployed Resources:

    - When you're done with testing, clean up your resources to avoid incurring unnecessary costs. 
    - Run `kubectl delete -k overlays/dev/` to remove the resources.

![The Image shows the deletion of the resources created](image/kubectl-delete-overlays.png)

2. Delete the EKS Cluster:

    - Remove your EKS cluster with: `eksctl delete cluster --name my-kustomize-cluster`

![The Image shows how the cluster named my-kustomize cluster created was deleted](image/eksctl-cluster-deleted.png)


![The Image shows how the cluster named my-kustomize cluster created was deleted](image/deletion-in-progress.png)

### Additional Resources and Considerations

   - AWS Costs: Be mindful of AWS costs associated with EKS. Always clean up resources after use.

   - EKS Documentation: Refer to the [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) for more detailed information.

   - Security Practices: Follow best practices for AWS security, like using `IAM` roles and security group effectively.


    ### Conclusion:  

This Project provides a foundational understanding of kustomize, its structure, and basic techniques for customizing kubernetes resources. By implementing these in an AWS environment, learners gain practical skills that are highly relevant in modern cloud-native ecosystems.






