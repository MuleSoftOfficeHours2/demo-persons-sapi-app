# mule-configuration

**Purpose:**  
Extract and export key deployment, test, and runtime configuration values from `app-config.yml` as environment variables for use in GitHub Actions workflows.

**How It Works:**

- Parses `app-config.yml` (using `yq`) to read values like JDK version, Maven version, test properties, deployment host, etc.
- Exports them as environment variables so they can be used in subsequent workflow steps.
- Outputs debug information for visibility.

**Inputs:**

- Requires `app-config.yml` present in the repository and referenced by the `${{ env.application_config_file }}` environment variable.

**Outputs:**  

- Sets multiple configuration-related environment variables for use in the workflow, such as:
  - `configuration_jdk_version`
  - `configuration_maven_version`
  - `configuration_test_properties`
  - And more.

**Typical Usage:**

```yaml
- name: Extract and validate app configuration
  uses: ./.github/packages/mule-configuration
```
