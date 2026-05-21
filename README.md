# AAP Configuration Export/Import

This repository provides Ansible playbooks to export and import configuration between Ansible Automation Platform (AAP) instances (2.4 and 2.6).

## Overview

The migration process consists of two main steps:

1. **Export**: Extract controller configuration from AAP (2.4 or 2.6) to YAML files
2. **Import**: Apply the configuration to AAP 2.6

The exported configuration includes organizations, projects, inventories, job templates, workflows, and other controller objects.

This repository includes playbooks for:
- Exporting from AAP 2.4
- Exporting from AAP 2.6
- Importing to AAP 2.6

## Prerequisites

- Ansible 2.15 or higher
- Python 3.9 or higher
- Network access to both AAP 2.4 (source) and AAP 2.6 (target) instances
- Admin credentials for both AAP instances

## Installation

1. Clone this repository:

```bash
cd ~/Repositories
git clone <repository-url> aap-export-import
cd aap-export-import
```

2. Install collections for export (AAP 2.4):

```bash
ansible-galaxy collection install -r requirements-2.4.yml
```

3. Create and configure your vault file:

```bash
cp vault-example.yml vault.yml
# Edit vault.yml with your AAP instance details
ansible-vault encrypt vault.yml
```

The Automation Controller hostname and a superuser API token are required for AAP 2.4, and the Platform Gateway hostname and 
a superuser API token are required for AAP 2.6. The `filetree_create` role, which is used to export AAP configuration into 
YAML files, does not support basic authentication.

## Configuration

Edit `vault.yml` before encrypting it with the following information:

### AAP 2.4 Source (Export)

- `controller_hostname`: Hostname of your AAP 2.4 instance (e.g., "aap24.example.com")
- `controller_username`: Admin username (recommended: "admin")
- `controller_password`: Admin password
- `controller_validate_certs`: Set to `false` for self-signed certificates

### AAP 2.6 Target (Import)

- `aap_hostname`: Hostname of your AAP 2.6 instance (e.g., "aap26.example.com")
- `aap_username`: Admin username (recommended: "admin")
- `aap_password`: Admin password
- `aap_validate_certs`: Set to `false` for self-signed certificates

## Usage

### Step 1: Export Configuration

#### Option A: Export from AAP 2.4

Export all organizations:

```bash
ansible-playbook playbooks/export-aap-2.4.yml --ask-vault-pass
```

Export a specific organization:

```bash
ansible-playbook playbooks/export-aap-2.4.yml --ask-vault-pass -e "organization_filter=network"
```

#### Option B: Export from AAP 2.6

Export all organizations:

```bash
ansible-playbook playbooks/export-aap-2.6.yml --ask-vault-pass
```

Export a specific organization:

```bash
ansible-playbook playbooks/export-aap-2.6.yml --ask-vault-pass -e "organization_filter=network"
```

The configuration will be exported to `./exported_config/` directory.

### Step 2: Prepare for Import

Before importing, install the AAP 2.6 collections:

```bash
ansible-galaxy collection install -r requirements-2.6.yml
```

**Important**: This will upgrade the `ansible.controller` collection from 4.5.x to 4.7.x, which is required for AAP 2.6.

### Step 3: Import to AAP 2.6

Import the exported configuration:

```bash
ansible-playbook playbooks/import-aap-2.6.yml --ask-vault-pass
```

The import playbook will automatically discover and import all configuration files from the `exported_config/` directory.

## Variables Reference

### Export Variables (playbooks/export-aap-2.4.yml)

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `controller_hostname` | AAP 2.4 hostname | - | Yes (vault) |
| `controller_username` | Admin username | - | Yes (vault) |
| `controller_password` | Admin password | - | Yes (vault) |
| `controller_validate_certs` | Validate SSL certificates | false | Yes (vault) |
| `organization_filter` | Organization name to export | all | No (extra var) |
| `output_path` | Export directory | ./exported_config | No |

### Export Variables (playbooks/export-aap-2.6.yml)

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `aap_hostname` | AAP 2.6 hostname | - | Yes (vault) |
| `aap_username` | Admin username | - | Yes (vault) |
| `aap_password` | Admin password | - | Yes (vault) |
| `aap_oauthtoken` | OAuth token (alternative to username/password) | - | No (vault) |
| `aap_validate_certs` | Validate SSL certificates | false | Yes (vault) |
| `organization_filter` | Organization name to export | all | No (extra var) |
| `output_path` | Export directory | ./exported_config | No |

### Import Variables (playbooks/import-aap-2.6.yml)

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `aap_hostname` | AAP 2.6 hostname | - | Yes (vault) |
| `aap_username` | Admin username | - | Yes (vault) |
| `aap_password` | Admin password | - | Yes (vault) |
| `aap_validate_certs` | Validate SSL certificates | false | Yes (vault) |

## Directory Structure

```
aap-export-import/
├── README.md                    # This file
├── .gitignore                   # Git ignore rules
├── ansible.cfg                  # Ansible configuration
├── requirements-2.4.yml         # Collections for AAP 2.4 export
├── requirements-2.6.yml         # Collections for AAP 2.6 export/import
├── inventory.yml                # Localhost inventory
├── vault-example.yml            # Vault template
├── vault.yml                    # Your encrypted credentials (git-ignored)
├── playbooks/                   # Playbooks directory
│   ├── export-aap-2.4.yml       # Export from AAP 2.4
│   ├── export-aap-2.6.yml       # Export from AAP 2.6
│   └── import-aap-2.6.yml       # Import to AAP 2.6
└── exported_config/             # Exported configuration (git-ignored)
```

## Troubleshooting

### Authentication Issues

If you encounter authentication errors, verify:

1. Credentials in `vault.yml` are correct
2. You're using username/password (not API tokens)
3. The admin user has sufficient permissions
4. Network connectivity to the AAP instance

### Collection Version Conflicts

If you see collection version errors:

1. Uninstall conflicting collections:
   ```bash
   ansible-galaxy collection uninstall ansible.controller
   ```

2. Reinstall the correct version:
   ```bash
   ansible-galaxy collection install -r requirements-2.4.yml --force
   ```

### SSL Certificate Errors

For self-signed certificates, ensure `controller_validate_certs: false` (AAP 2.4) or `aap_validate_certs: false` (AAP 2.6) is set in your vault file.

### Export/Import Failures

1. Check the Ansible output for specific errors
2. Verify the organization name if using `organization_filter`
3. Ensure the admin user has access to all resources
4. Review AAP logs for additional details

## Important Notes

- **Authentication**: Use admin username/password instead of API tokens to avoid potential issues with `ansible.platform` modules
- **Collection Versions**: The `ansible.controller` collection version must match the AAP version (4.5.x for AAP 2.4, 4.7.x for AAP 2.6)
- **Backup**: Always backup your AAP instances before performing imports
- **Testing**: Test the import process in a non-production environment first
- **Organization Filter**: When exporting a specific organization, only resources belonging to that organization will be exported

## References

- [infra.aap_configuration Collection](https://github.com/redhat-cop/infra.aap_configuration)
- [infra.controller_configuration Collection](https://github.com/redhat-cop/infra.controller_configuration)
- [Ansible Controller Collection](https://github.com/ansible/awx/tree/devel/awx_collection)
