# mule-codecoverage

**Purpose:**  
Publish and summarize MUnit code coverage results as workflow artifacts and step summaries in GitHub Actions.

**How It Works:**  

- Uploads the MUnit coverage report as an artifact.
- Summarizes HTML coverage reports and adds them to the workflow summary (`$GITHUB_STEP_SUMMARY`).
- Zips coverage report files for download and archiving.

**Inputs:**  

- Expects MUnit coverage files in `${{ env.munit_coverage_directory }}`.

**Outputs:**  

- Publishes a `munit-coverage-report` artifact.
- Outputs `CODE_COVERAGE_EXECUTION` boolean to indicate if code coverage was generated.

**Typical Usage:**
```yaml
- name: Code coverage summary
  uses: ./.github/packages/mule-codecoverage
```
