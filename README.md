# Terraform Dev Container Template

A dev container template for Terraform development with Azure CLI, Trivy security scanning, and VS Code integration.

## Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop) or [Rancher Desktop](https://rancherdesktop.io/)
- [VS Code](https://code.visualstudio.com/) with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## Getting Started

### 1. Use this template

Clone or copy this repository into your new Terraform project:

```bash
git clone <this-repo-url> my-terraform-project
cd my-terraform-project
rm -rf .git
git init
```

### 2. Configure environment variables

Copy the sample environment file and fill in your Azure credentials:

```bash
cp .devcontainer/.env-sample .devcontainer/.env
```

Edit `.devcontainer/.env` and set:

```
ARM_TENANT_ID=<your-azure-tenant-id>
ARM_SUBSCRIPTION_ID=<your-azure-subscription-id>
```

### 3. Add SSH key (for private Git modules)

Place your SSH private key at `.devcontainer/id_ed25519`. This key is copied into the container for accessing private Git repositories (e.g., Terraform modules).

> **Note:** Both `.devcontainer/.env` and `.devcontainer/id_ed25519` are listed in `.gitignore` and will not be committed.

### 4. Set Terraform version

Specify your desired Terraform version in the `.terraform-version` file at the project root. [tfenv](https://github.com/tfutils/tfenv) is installed in the container and will automatically use this version.

```bash
echo "1.15.5" > .terraform-version
```

### 5. Open in Dev Container

Open the project folder in VS Code, then run the command:

> **Dev Containers: Reopen in Container**

VS Code will build the container image and reopen the workspace inside it.

## What's Included

| Tool | Purpose |
|------|---------|
| [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/) | Authenticate and manage Azure resources |
| [tfenv](https://github.com/tfutils/tfenv) | Manage multiple Terraform versions |
| [Trivy](https://trivy.dev/) | Security scanning (vulnerabilities, misconfigurations, secrets) |
| Python 3 | Scripting and tooling support |

### VS Code Extensions

- **Better Comments** — improved comment highlighting
- **Trivy Vulnerability Scanner** — in-editor security scanning
- **HashiCorp Terraform** — syntax highlighting, validation, and autocompletion

## Security Scanning

Trivy is pre-configured via `trivy.yaml` to scan for vulnerabilities, misconfigurations, secrets, and license issues. Run a scan from the project root:

```bash
trivy fs .
```

## Project Structure

```
.
├── .devcontainer/
│   ├── .env-sample        # Template for Azure credentials
│   ├── .env               # Your credentials (git-ignored)
│   ├── Dockerfile         # Container image definition
│   ├── devcontainer.json  # Dev container configuration
│   └── id_ed25519         # SSH key for private repos (git-ignored)
├── .terraform-version     # Desired Terraform version for tfenv
├── trivy.yaml             # Trivy scanner configuration
└── README.md
```