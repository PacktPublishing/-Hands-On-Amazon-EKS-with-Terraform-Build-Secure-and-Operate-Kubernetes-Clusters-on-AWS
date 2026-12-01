Hello and welcome to this section! This lecture contains important information on how to navigate this section's code.

## General Information

The standalone lab sections share one repository, `eks-labs`, linked in this lecture (make sure to check the "Resources" button on this lecture's title in the course outline). Each section has its own folder there, and each folder stands on its own: it creates its own cluster, keeps its own Terraform state, and needs nothing from any other folder, so you can start with whichever section you like.

Every folder holds the same four things:

- **`README.md`** lists the labs in order and has the commands that create the cluster.
- **`labs/`** holds one brief per lab, describing what to build.
- **`starter/`** is where you work: a complete Terraform root with its own cluster, plus the Kubernetes manifests the labs hand you.
- **`solution/`** is my finished code, with every lab in the folder done. Compare your files against it, or copy from it to catch up.

Before you create a cluster, set the following:

- **The backend** names no bucket. Pass your own state bucket at init with `-backend-config="bucket=..."`. The state key is already set per folder, so one bucket serves every section.
- **The cluster name**, in `starter/infra/terraform.tfvars`.
- **The region**, from `AWS_REGION` in `.devcontainer/devcontainer.json`.

Each cluster bills for as long as it runs, so run `terraform destroy` from the folder's `starter/infra` whenever you take a longer break. Anything a lab creates with kubectl, helm, or the AWS CLI is not in Terraform state, so after recreating a cluster, run those steps again before continuing.

## Section: AWS Load Balancer Controller

The code for this section is in the repository's `load-balancer-controller/` folder.

- **The starter code contains:** a cluster ready to apply with the EKS Pod Identity Agent installed, plus an `nginx` Deployment with a ClusterIP Service and a LoadBalancer Service, and a second workload named `echo`.
- **The finished code, in `solution/`, contains:** the controller's IAM policy, role, and Pod Identity association, the Ingress that puts nginx behind an Application Load Balancer, the platform team's Gateway, and two HTTPRoutes that send `/` to nginx and `/echo` to `echo`.
- **One thing to watch:** the LoadBalancer Service, the Ingress, and the Gateway each create a load balancer that Terraform does not know about. Delete them before running `terraform destroy`, or they keep billing and stop the VPC from being deleted. The folder's README lists the commands.
- **The slides for this section:** Elastic Load Balancing for Kubernetes Traffic, Services, Ingress, and Their Controllers, and How the Controller Builds Load Balancers.
