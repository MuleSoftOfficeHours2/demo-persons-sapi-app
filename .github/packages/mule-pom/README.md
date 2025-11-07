# mule-pom

**Purpose:**  
Extract service metadata (name, version, groupId, artifactId) from the Maven `pom.xml` and GitHub context, exporting them as environment variables.

**How It Works:**

- Uses `xmlstarlet` to parse Maven `pom.xml` for service information.
- Detects build or deployment context using GitHub event context.
- Exports extracted data as environment variables for later steps.

**Inputs:**  

- `pom.xml` must be present in the repository.

**Outputs:**  

- Exports variables:
  - `service_name`
  - `service_version`
  - `service_group`
  - `service_artifact`
  - And others as needed.

**Typical Usage:**

```yaml
- name: Extract service name and version from pom.xml
  uses: ./.github/packages/mule-pom
```