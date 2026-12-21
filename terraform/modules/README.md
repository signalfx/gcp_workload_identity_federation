# Workload Identity Federation Terraform Module

This Terraform module configures **Google Cloud Workload Identity Federation** for a Splunk Observability Cloud GCP integration.

- It creates a workload identity pool and an AWS or OpenID Connect (OIDC) provider, depending on the Splunk realm.
- It adds IAM policy bindings that grant the selected roles to the federated principal or principal set on the primary project and any specified additional projects or folders.

The `credentials_config` output contains the credential configuration as a JSON string for use when setting up the Splunk Observability Cloud GCP integration.

## Prerequisites

Before using the module, install and configure the following:

1. **Google Cloud SDK (`gcloud`)**:
    - Install [Google Cloud CLI (gcloud)](https://cloud.google.com/sdk/docs/install) if you haven't already.
    - Authenticate with your account using the sign-in flow for the target universe. For the standard universe, run:
      ```bash
      gcloud auth application-default login
      ```
      For a non-standard universe, use its supported sign-in flow and login configuration, for example:
      ```bash
      gcloud auth application-default login --login-config=PATH_TO_LOGIN_CONFIG
      ```

## Module variables

- `project_id` (string, required): GCP project ID where the workload identity pool and provider will be created. The selected roles are also granted on this project.
- `realm_name` (string, required): Splunk Observability realm to configure. Find it under **My Profile > Organizations**.
- `additional_project_ids` (list(string), optional, default: `[]`): Additional project IDs where the selected roles will be granted. Use this to grant access to specific projects; use `folder_ids` to grant roles on folders.
- `folder_ids` (list(string), optional, default: `[]`): Folder IDs where the selected roles will be granted.
- `roles` (list(string), optional, default: `["roles/reader", "roles/browser", "roles/serviceusage.serviceUsageConsumer"]`): IAM roles granted on `project_id`, each project in `additional_project_ids`, and each folder in `folder_ids`.
- `custom_pool_name` (string, optional, default: `""`): Custom workload identity pool name. If empty, defaults to `splunk-identity-pool-<realm_name>`.
- `custom_provider_name` (string, optional, default: `""`): Custom workload identity provider name. If empty, defaults to `splunk-provider-<realm_name>`.
- `custom_realms_config_path` (string, optional, default: `""`): Path to a custom realms JSON file. If empty, the module uses its bundled `realms.json`.
- `universe_domain` (string, optional, default: `"googleapis.com"`): API universe domain for the target universe. For a non-standard universe, configure the Google provider's `universe_domain` to the same value.

## Outputs

`credentials_config`: Generated Workload Identity Federation credential configuration as a JSON string. Use it to configure the Splunk Observability integration.

## Notes

- When you create IAM binding and Splunk integration in one terraform apply, it may occasionally fail with an error indicating that certain permissions are missing (e.g., monitoring.metricDescriptors.list, compute.instances.list). 
This is likely due to IAM roles taking some time to propagate. In such cases, re-running the terraform apply command usually resolves the issue.
