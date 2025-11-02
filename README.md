# AKS Cluster Terraform Project

This Terraform project provisions a cost-effective Azure Kubernetes Service (AKS) cluster for deploying your applications.

## Cost-Effective Configuration

This setup uses the following to minimize costs:
- **VM Size**: Standard_B2s (2 vCPUs, 4 GB RAM) - cheapest option
- **Node Count**: 1 node (adjustable via variables)
- **Network**: Kubenet (free, vs Azure CNI which charges per IP)
- **OS Disk**: 30 GB
- **Identity**: System-assigned managed identity (no service principal needed)

## Prerequisites

1. **Azure CLI** - [Install Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
2. **Terraform** - [Install Terraform](https://www.terraform.io/downloads)
3. **kubectl** - [Install kubectl](https://kubernetes.io/docs/tasks/tools/)
4. **Azure Subscription** - Active Azure subscription

## Setup Instructions

### 1. Authenticate with Azure

```bash
az login
az account set --subscription "<your-subscription-id>"
```

### 2. Initialize Terraform

```bash
terraform init
```

### 3. Review the Plan

```bash
terraform plan
```

### 4. Deploy the Infrastructure

```bash
terraform apply
```

Type `yes` when prompted to confirm.

### 5. Get Cluster Credentials

After deployment completes, get the kubeconfig:

```bash
az aks get-credentials --resource-group rg-aks-demo --name aks-demo-cluster
```

Or use the output command:

```bash
terraform output -raw get_credentials_command | bash
```

### 6. Verify Cluster Access

```bash
kubectl get nodes
kubectl cluster-info
```

## Customization

Modify `variables.tf` or create a `terraform.tfvars` file:

```hcl
resource_group_name = "my-rg"
location           = "westus2"
cluster_name       = "my-aks-cluster"
node_count         = 2
vm_size            = "Standard_B2s"
```

## Deploying Your Application

Once the cluster is ready, deploy your application using:

```bash
kubectl apply -f your-deployment.yaml
```

See `example-deployment.yaml` for a reference deployment manifest.

## Cost Estimation

With this configuration (1x Standard_B2s node):
- Estimated cost: ~$30-40/month (varies by region)
- Additional costs: Storage, Load Balancer, egress traffic

To save costs:
- Delete the cluster when not in use: `terraform destroy`
- Use spot instances for non-production workloads
- Scale down or stop nodes during off-hours

## Cleanup

To destroy all resources:

```bash
terraform destroy
```

Type `yes` when prompted to confirm.

## Useful Commands

```bash
# View all outputs
terraform output

# Get kubeconfig (sensitive)
terraform output -raw kube_config > kubeconfig.yaml

# Check cluster status
kubectl get all --all-namespaces

# View cluster info
az aks show --resource-group rg-aks-demo --name aks-demo-cluster
```

## Troubleshooting

### Issue: Terraform authentication failed
```bash
az login
az account set --subscription "<subscription-id>"
```

### Issue: kubectl command not found
Install kubectl: `az aks install-cli`

### Issue: Cannot connect to cluster
```bash
az aks get-credentials --resource-group rg-aks-demo --name aks-demo-cluster --overwrite-existing
```

## Next Steps

1. Deploy your application using kubectl
2. Set up ingress controller for external access
3. Configure monitoring and logging
4. Implement CI/CD pipeline

## Security Notes

- This is a basic setup for development/demo purposes
- For production, consider:
  - Private cluster endpoint
  - Azure CNI with network policies
  - Azure Key Vault integration
  - Azure Policy for Kubernetes
  - Backup and disaster recovery
# cluster_terraform
