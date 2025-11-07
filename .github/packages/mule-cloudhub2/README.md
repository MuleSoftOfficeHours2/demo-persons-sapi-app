# mule-cloudhub2

**Purpose:**  
Deploy a MuleSoft application artifact to CloudHub 2 using the Anypoint CLI v4, supporting both new deployments and updates to existing applications.

**How It Works:**

- Installs Node.js and Anypoint CLI in the GitHub Actions runner.
- Uses provided environment variables to authenticate, locate the target environment, and specify deployment parameters.
- Determines if an application already exists; updates or creates it as needed.
- Waits for deployment to reach "APPLIED" status and outputs the result.

**Inputs:**  

- Requires several environment variables (populated by previous actions):
  - `CICD_CONNECTEDAPP_CLIENTID`, `CICD_CONNECTEDAPP_SECRET`
  - `configuration_deployment_application_name`, `configuration_deployment_target_id`
  - `configuration_deployment_runtime_version`, `service_artifact`, etc.

**Outputs:**  

- `outcome`: Deployment result (`success` or `failure`).

**Typical Usage:**

```yaml
- name: Deploy built application to CloudHub 2 (DEV environment)
  uses: ./.github/packages/mule-cloudhub2
```
