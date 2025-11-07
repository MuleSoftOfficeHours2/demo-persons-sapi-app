# demo-persons-sapi-app

![Powered by](https://img.shields.io/badge/Powered%20by-Mulesoft-535597.svg)
![Build](https://github.com/MuleSoftOfficeHours2/demo-persons-sapi-app/actions/workflows/build.yml/badge.svg)
</br>

A demo MuleSoft app following CI/CD best practices. See below for details.

**API specification**: This application does not include an API specification.
**Code repository**: https://git.soma.salesforce.com/mulesoft-ps-pubsec/mulesoft-cicd-templates

## Table of contents

- [demo-persons-sapi-app](#demo-persons-sapi-app)
  - [Table of contents](#table-of-contents)
  - [Description](#description)
  - [Application configuration](#application-configuration)
  - [Connected App Configuration (Anypoint Platform)](#connected-app-configuration-anypoint-platform)
    - [Steps to Create a Connected App](#steps-to-create-a-connected-app)
    - [Reference](#reference)
    - [How It’s Used](#how-its-used)
  - [GitHub secrets](#github-secrets)
  - [GitHub notifications](#github-notifications)

## Description

A demo MuleSoft application that follows CI/CD best practices and exposes a sample API endpoint to return environment information where the application is deployed. Designed as a reference project for MuleSoft deployment automation, testing, and artifact management using GitHub Actions.

This demo application exposes a healthcheck endpoint:
**GET** `http://localhost:8081/healthcheck`

- If the application is configured correctly, the response will be:
  
```json
{
  "env": "local",
  "datasource": "myuser:OT09YoafMzXWMU1;https://myserver:26434"
}
```

- If the datasource property is not provided or is null, the response will be:

```json
{
  "status": 500,
  "message": "The datasource property must be set"
}
```

## Application configuration

The following properties must be provided to run the service:

| Property          | Description               |
| ----------------- | ------------------------- |
| **datasource**    | URL of the datasource used to retrieve person information (fake URL) |
| **env**           | Name of the environment where the application is running |

## Connected App Configuration (Anypoint Platform)

To enable secure and automated deployment to MuleSoft CloudHub, a Connected App must be created in the Anypoint Platform. The Connected App provides the client ID and client secret required for API-based authentication and deployment.

### Steps to Create a Connected App

1. **Sign in to Anypoint Platform**  
   Go to [Anypoint Platform](https://anypoint.mulesoft.com/) and log in with your credentials.

2. **Navigate to Access Management**  
   From the menu, select **Access Management** > **Connected Apps**.

3. **Create a New Connected App**  
   - Click on **Create app**.
   - Enter a **name** for your Connected App (e.g., `ci-cd-connected-app`).
   - (Optional) Add a description.

4. **Set Required Scopes**  
   Under **OAuth 2.0 scopes**, add the following minimum scopes:
   - `View Environment`
   - `View Organization`
   - `Exchange Contributor`
   - `Create Applications`
   - `Delete Applications`
   - `Manage Application Data`
   - `Read Alerts`
   - `Read Applications`
   - `Profile`

5. **Restrict to Correct Business Group and Environment**  
   Ensure your Connected App is restricted to the correct **Business Group** and **environment** (e.g., DEV).

6. **Save and Get Credentials**  
   - Click **Save**.
   - After saving, you will see the **Client ID** and **Client Secret** for your Connected App.  
   - Copy these values; you will need them as GitHub secrets (`CICD_CONNECTEDAPP_CLIENTID` and `CICD_CONNECTEDAPP_SECRET`).

### Reference

For more details, refer to the official MuleSoft documentation:  
[Connected Apps for Developers](https://docs.mulesoft.com/access-management/connected-apps-developers)

### How It’s Used

- The **Client ID** and **Client Secret** are referenced in your GitHub repository as secrets and used by the CI/CD pipeline to authenticate deployment commands.
- See the [GitHub secrets](#github-secrets) section for how to provide these credentials securely.

## GitHub secrets

These secrets are referenced by the pipeline and mapped to variables in app-config.yml. See the test and deployment sections in that file for how DEV_CONFIGURATION and TEST_CONFIGURATION are used.

| Secret                 | Description               |
| ---------------------- | ------------------------- |
| **CICD_CONNECTEDAPP_CLIENTID**  | Client ID for the Anypoint Connected App |
| **CICD_CONNECTEDAPP_SECRET**    | Client Secret for the Anypoint Connected App |
| **MULESOFT_NEXUS_EE_USER**      | Username to authenticate with MuleSoft Enterprise Nexus Server. The credentials are obtained through a support ticket, https://docs.mulesoft.com/mule-runtime/latest/maven-reference#acquire-access-to-enterprise-repositories |
| **MULESOFT_NEXUS_EE_PASSWORD**  | Password for the MuleSoft Nexus user |
| **DEV_CONFIGURATION**   | Parameters for deploying to CloudHub 2 in development env (defined in app-config.yml) |
| **TEST_CONFIGURATION**  | Parameters for running MUnit tests (e.g. datastores) |

Example:

| Secret                 | Description               |
| ---------------------- | ------------------------- |
| **CICD_CONNECTEDAPP_CLIENTID**    | 1230ba7ce5ef41cdaf0151158789123 |
| **CICD_CONNECTEDAPP_SECRET**      | abcd90a218B34A1799cC8798d2E1234 |
| **MULESOFT_NEXUS_EE_USER**        | MyNexusUser |
| **MULESOFT_NEXUS_EE_PASSWORD**    | MyNexusPassword1234#a |
| **DEV_CONFIGURATION**  | --property anypoint.platform.client_id=1234a0841a6a47eba4cb2934ca1babcd </br> --property anypoint.platform.client_secret=1234FEA3a9741A19B2905173F91abcd </br> --property datasource=mongodb+srv://adminuser:adminpassword@some-domain.ndqpo.mongodb.net/mydatabase |
| **TEST_CONFIGURATION** | -Ddatasource=mongodb+srv://adminuser:adminpassword@some-domain.ndqpo.mongodb.net/mydatabase |

> `DEV_CONFIGURATION` and `TEST_CONFIGURATION` are injected into the pipeline at runtime and referenced in `app-config.yml` as environment-specific properties.
> For details, see the `properties` fields under the `deployment:` and `test:` sections in `app-config.yml`.

## GitHub notifications

To receive email notifications when a CI/CD workflow fails, make sure you are “Watching” this repository with “All Activity” enabled, and have email notifications turned on in your GitHub settings. This will help you respond quickly to build or deployment issues.

> Make sure emails from <notifications@github.com> are not being sent to your spam or filtered folder.

---

- [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [Mulesoft Documentation](https://docs.mulesoft.com/general/)