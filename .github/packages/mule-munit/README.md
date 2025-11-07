# mule-munit

**Purpose:**  
Publish MUnit test results as workflow artifacts and add test summaries to the GitHub Actions workflow summary for improved test visibility.

**How It Works:**

- Uploads MUnit test result files as workflow artifacts.
- Publishes test results using [EnricoMi/publish-unit-test-result-action](https://github.com/EnricoMi/publish-unit-test-result-action).
- Zips test report files for download and archiving.

**Inputs:**

- Expects MUnit XML reports in `${{ env.munit_report_directory }}`.

**Outputs:**

- Publishes a `munit-test-report` artifact.

**Typical Usage:**

```yaml
- name: Test summary
  uses: ./.github/packages/mule-munit
```
