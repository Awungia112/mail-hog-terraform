# GitOps MailHog Terraform

A GitOps-based infrastructure project that deploys MailHog (a mail testing tool) to Kubernetes using Terraform and ArgoCD.

## Overview

This project demonstrates a GitOps workflow for deploying MailHog, a popular email testing tool that provides a fake SMTP server and web interface for testing email functionality in development environments.

## Project Structure

```
.
├── terraform/           # Terraform configuration for infrastructure
│   ├── main.tf         # Main Terraform configuration
│   ├── outputs.tf      # Terraform outputs
│   ├── providers.tf    # Provider configuration
│   └── variables.tf    # Variable definitions
├── argocd-apps/        # ArgoCD application definitions
│   └── mailhog-app.yaml
├── manifests/          # Kubernetes manifests
│   ├── base/          # Base Kustomize configuration
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   └── overlays/      # Environment-specific overlays
│       ├── dev/       # Development environment
│       └── prod/      # Production environment
└── README.md
```

## Components

### MailHog
- **Purpose**: Email testing tool that captures emails for testing
- **Features**:
  - SMTP server on port 1025
  - Web interface on port 8025
  - Captures and displays emails without sending them
  - Perfect for development and testing environments

### Terraform
- Manages Kubernetes infrastructure
- Creates necessary namespaces and resources
- Provides infrastructure as code approach

### ArgoCD
- GitOps continuous deployment tool
- Automatically syncs changes from Git repository
- Manages application lifecycle and health

## Prerequisites

- Kubernetes cluster
- ArgoCD installed and configured
- Terraform (version >= 1.0)
- kubectl configured to access your cluster

## Quick Start

### 1. Initialize Terraform

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

### 2. Deploy ArgoCD Application

```bash
kubectl apply -f argocd-apps/mailhog-app.yaml
```

### 3. Access MailHog

Once deployed, you can access MailHog through:

- **Web Interface**: `http://your-cluster-ip:nodeport`
- **SMTP Server**: `your-cluster-ip:1025`

## Configuration

### Environment Overlays

The project supports multiple environments through Kustomize overlays:

- **Development** (`manifests/overlays/dev/`): Basic configuration for development
- **Production** (`manifests/overlays/prod/`): Production-ready configuration with additional resources

### Customization

1. **Update ArgoCD Application**: Modify `argocd-apps/mailhog-app.yaml` to point to your Git repository
2. **Environment Configuration**: Customize manifests in the appropriate overlay directory
3. **Terraform Variables**: Update `terraform/variables.tf` for your specific requirements

## Usage

### Sending Test Emails

You can send test emails to MailHog using any SMTP client:

```bash
# Using curl to send a test email
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "from": "test@example.com",
    "to": ["recipient@example.com"],
    "subject": "Test Email",
    "body": "This is a test email"
  }' \
  http://your-cluster-ip:8025/api/v1/messages
```

### Web Interface

Access the MailHog web interface to:
- View captured emails
- Test email functionality
- Configure email settings

## GitOps Workflow

1. **Development**: Make changes to manifests in the appropriate overlay
2. **Commit**: Push changes to the Git repository
3. **Automation**: ArgoCD detects changes and automatically deploys updates
4. **Verification**: Check the ArgoCD dashboard for deployment status

## Troubleshooting

### Common Issues

1. **ArgoCD Sync Issues**:
   - Check ArgoCD application status: `kubectl get applications -n argocd`
   - Verify repository access and permissions

2. **MailHog Not Accessible**:
   - Check service and pod status: `kubectl get pods,svc -n mailhog`
   - Verify NodePort configuration

3. **Terraform Errors**:
   - Ensure kubectl context is correct
   - Check Kubernetes permissions

### Useful Commands

```bash
# Check ArgoCD application status
kubectl get applications -n argocd

# View MailHog logs
kubectl logs -n mailhog deployment/mailhog

# Port forward to access MailHog locally
kubectl port-forward -n mailhog svc/mailhog 8025:8025

# Check Terraform state
cd terraform && terraform show
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues and questions:
- Create an issue in the repository
- Check the troubleshooting section above
- Review ArgoCD and MailHog documentation
