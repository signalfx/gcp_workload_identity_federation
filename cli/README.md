# Workload Identity Federation Setup Script

This Python script configures **Google Cloud Workload Identity Federation** for a Splunk Observability Cloud GCP integration using `gcloud`.

- It creates a workload identity pool and an AWS or OpenID Connect (OIDC) provider, depending on the Splunk realm.
- It adds IAM policy bindings that grant the selected roles to the federated principal or principal set on the primary project and any specified additional projects or folders.

The script writes the credential configuration to a file for use when setting up the Splunk Observability Cloud GCP integration.

## Features
- Supports setting up on GCP or AWS Splunk realms
- Allows switching between two modes:
    1. **Automatic mode**: Runs all steps without interruption.
    2. **Interactive mode**: Asks for confirmation when a resource already exists.
- **Fetches GCP project number** automatically if not provided.
- Generates **credentials configuration file** for the identity federation.

## Prerequisites

Before running the script, ensure that the following are installed and configured:

1. **Google Cloud SDK (`gcloud`)**:
    - Install [Google Cloud CLI (gcloud)](https://cloud.google.com/sdk/docs/install) if you haven't already.
    - Authenticate with your account using the sign-in flow for the target universe. For the standard universe, run:
      ```bash
      gcloud auth login
      ```
      For a non-standard universe, use its supported sign-in flow and login configuration, for example:
      ```bash
      gcloud auth login --login-config=PATH_TO_LOGIN_CONFIG
      ```
    - When targeting a non-standard universe, set gcloud's API universe domain:
      ```bash
      gcloud config set core/universe_domain API_UNIVERSE_DOMAIN
      ```
    - Set the active project:
      ```bash
      gcloud config set project YOUR_PROJECT_ID
      ```

2. **Python 3.x**:
    - Make sure you have Python 3 installed.
    - You can check your Python version using:
      ```bash
      python --version
      ```


## Running the Script
```text
python setup_wif.py PROJECT_ID REALM_NAME [OPTIONS]
```

Required arguments:

- `PROJECT_ID`: GCP project ID where the workload identity pool and provider will be created. IAM roles are also granted on this project.
- `REALM_NAME`: Splunk Observability realm to configure. Find it under **My Profile > Organizations**.

Optional arguments:

- `--project_number PROJECT_NUMBER`: Numeric project number for `PROJECT_ID`. If omitted, the script retrieves it with `gcloud`.
- `--output_file OUTPUT_FILE`: Path for the generated credential configuration file (default: `gcp_wif_config.json`).
- `--additional_project_id PROJECT_ID`: Additional GCP project where the selected IAM roles will be granted. Repeat the option to add multiple projects.
- `--folder_id FOLDER_ID`: Numeric GCP folder ID where the selected IAM roles will be granted. Repeat the option to add multiple folders.
- `--gcp_role ROLE`: IAM role to grant on each configured project and folder. Repeat to grant multiple roles. Defaults to `roles/reader`. When supplied, this takes precedence over `--include_multiproject_roles`.
- `--include_multiproject_roles`: Add `roles/browser` and `roles/serviceusage.serviceUsageConsumer` to the default `roles/reader` set for every configured project and folder. Has no effect when `--gcp_role` is supplied.
- `--pool_name NAME`: Workload identity pool name (default: `splunk-identity-pool`).
- `--provider_name NAME`: Workload identity provider name (default: `splunk-provider`).
- `--ignore_existing`: Continue without prompting when the workload identity pool or provider already exists. The initial setup confirmation can still be shown.
- `--no_interactive`: Skip confirmation prompts, including prompts to continue when a resource already exists.
- `--dry_run`: Print the setup commands without executing them or writing a credential file. If `--project_number` is omitted, the script still uses `gcloud` to look up the project number.

Example:

```bash
python setup_wif.py enigma-123 us1 \
  --additional_project_id project-two \
  --additional_project_id project-three \
  --ignore_existing
```

## Modifying config to API request

When you are planning to set up an integration using API, then config needs to be encoded into string. It can be achieved via the following command:

```bash
jq -c '.' <<config_path>> | jq tostring
```
