---
title: Configure Snowflake access governance (Preview) - Microsoft Entra ID Governance | Microsoft Learn
description: Govern Snowflake roles with Microsoft Entra entitlement management. Configure access packages, manage access centrally, and troubleshoot access delivery.
canonicalUrl: https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-snowflake-configure
platformId: 9d0fbc74-cdc8-4717-5520-e6779a8e233b
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: ArvindHarinder1
ms.author: arvinh
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
ms.service: entra-id-governance
manager: alfilipi
ms.subservice: entitlement-management
ms.topic: how-to
ms.date: 2026-12-08T00:00:00Z
ms.custom: msecd-doc-authoring-1032
ai-usage: ai-generated
document_id: 3f217dc4-7045-bb37-aca9-041639e1363e
document_version_independent_id: 3f217dc4-7045-bb37-aca9-041639e1363e
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/id-governance/entitlement-management-snowflake-configure.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: id-governance/entitlement-management-snowflake-configure
moniker_range_name: ''
source_path: docs/id-governance/entitlement-management-snowflake-configure.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/id-governance/entitlement-management-snowflake-configure.md
---

# Configure Snowflake access governance (Preview) - Microsoft Entra ID Governance

Microsoft Entra entitlement management helps you govern fine-grained access in Snowflake with centralized access requests, approvals, and assignment lifecycle policies. Through access packages, you can govern assignments to Snowflake account, database, and application roles.

This guide shows you how to connect Snowflake to Microsoft Entra ID Governance, enable users to request access, and verify that access is granted and removed as expected.

**Capabilities**

- Discover existing Snowflake roles for centralized access governance in Microsoft Entra ID Governance.
- Govern access to Snowflake account, database, and application roles through access packages.
- [Automate user provisioning and deprovisioning in Snowflake](../identity/saas-apps/snowflake-provisioning-tutorial).

Important

Using Microsoft Entra entitlement management to grant membership in Microsoft Entra groups through access packages is generally available, as is provisioning users and groups to Snowflake.

Importing and direct governance of Snowflake account, database, and application roles through entitlement management are in preview. For preview terms, see [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Prerequisites

- This feature requires [Microsoft Entra ID Governance licenses](licensing-fundamentals).
- A Snowflake account. Microsoft recommends piloting with a non-production Snowflake account during preview.
- Access to a Snowflake user with the `ACCOUNTADMIN` role.
- The Microsoft Entra administrative roles required for your tasks.
- Open the Microsoft Entra admin center through https://aka.ms/SnowflakeGovernance when configuring catalogs and access packages. This link adds the required preview feature flag to the URL.

## Prepare Snowflake for discovery

Prepare the discovery credentials before configuring the connection in Microsoft Entra ID Governance.

Note

Microsoft recommends previewing this capability with a non-production or test Snowflake account. The preview script grants the dedicated service user the `ACCOUNTADMIN` role. Microsoft is partnering with Snowflake to unify advanced identity governance connectivity and the System for Cross-domain Identity Management (SCIM) connection between Snowflake and Microsoft Entra. A future update will move both connections to a single, least-privilege, workload identity-based authentication approach.

The current preview configuration below allows connections from any IPv4 address (`0.0.0.0/0`) and requires programmatic access token (PAT) authentication.

Warning

This configuration gives the connectivity service user account-administrator privileges without restricting the source IPv4 address. A compromised token could be used to perform privileged operations from any IPv4 address. Use an isolated non-production account without sensitive data, and review this preview configuration with your security team before enabling it.

1. Sign in to your Snowflake account as a user with the `ACCOUNTADMIN` role.
2. Find the name of the warehouse you'll use for discovery.

    Note

    The warehouse provides compute for connectivity. Discovery and remediation capabilities aren't limited to the selected warehouse. Query costs charged to the warehouse can vary based on the size of your Snowflake account.
3. Open a SQL worksheet in your Snowflake workspace and paste the following script into it. Before running it, replace `REPLACE_WITH_YOUR_WAREHOUSE` in the `SET warehouse_name` statement with the warehouse name. The warehouse name is case sensitive. The script uses this variable to set the service user's default warehouse. It creates a dedicated service user, assigns the `ACCOUNTADMIN` role, configures a network policy, and generates a PAT:

    ```sql
    USE ROLE ACCOUNTADMIN;
    
    -- This warehouse provides compute for recurring discovery queries.
    SET warehouse_name = 'REPLACE_WITH_YOUR_WAREHOUSE';
    
    CREATE USER IF NOT EXISTS ENTRA_ID_GOV_CONNECTIVITY_USER
      TYPE = SERVICE
      DEFAULT_ROLE = ACCOUNTADMIN
      DEFAULT_WAREHOUSE = $warehouse_name
      COMMENT = 'Snowflake connectivity service user for advanced Microsoft Entra ID Governance scenarios';
    GRANT ROLE ACCOUNTADMIN TO USER ENTRA_ID_GOV_CONNECTIVITY_USER;
    
    -- Snowflake's default PAT policy requires a network policy for service users to generate or use a PAT.
    CREATE NETWORK POLICY IF NOT EXISTS ENTRA_ID_GOV_CONNECTIVITY_NETWORK_POLICY
      ALLOWED_IP_LIST = ('0.0.0.0/0');
    ALTER USER ENTRA_ID_GOV_CONNECTIVITY_USER SET NETWORK_POLICY = ENTRA_ID_GOV_CONNECTIVITY_NETWORK_POLICY;
    
    ALTER USER ENTRA_ID_GOV_CONNECTIVITY_USER
      ADD PROGRAMMATIC ACCESS TOKEN snowflake_connector_token
      ROLE_RESTRICTION = 'ACCOUNTADMIN'
      DAYS_TO_EXPIRY   = 60
      COMMENT          = 'Snowflake connectivity PAT for advanced Microsoft Entra ID Governance scenarios';
    ```
4. Run the full script in the same worksheet so that the warehouse variable is available to the statements that use it.
5. Store the generated access token in your organization's approved secret store. You'll need it when configuring discovery and identity governance connectivity in Microsoft Entra.

The token expires after 60 days. Generate a replacement before it expires, update the **API token** on the application's **Connectivity** page, and revoke the old token after verifying the connection. Revoke the token immediately if you suspect exposure, and revoke any remaining tokens when the pilot ends.

### Create a test role (optional)

For a simple assignment test, create an account role in a non-production Snowflake account before running discovery. Use a new role name that isn't already in use:

```sql
USE ROLE USERADMIN;
CREATE ROLE ENTRA_GOV_TEST_ROLE;
```

Don't grant data privileges to this role or assign it directly to the test user. You'll include this role in a test access package after you complete setup and discover the Snowflake roles. This example tests account-role assignment and removal, not access to data or other role types. For required permissions, see [CREATE ROLE](https://docs.snowflake.com/en/sql-reference/sql/create-role).

## Configure the Snowflake application and discover identities

Configure provisioning and run discovery on the selected Snowflake enterprise application.

### Add or reuse a Snowflake gallery application

Use the Snowflake enterprise application from the Microsoft Entra application gallery.

If you already have a Snowflake gallery application for the account you're governing, reuse it, including any existing single sign-on (SSO) and user provisioning configuration. Make sure you're an [owner of that enterprise application](../identity/enterprise-apps/assign-app-owners).

If you don't have an application for that Snowflake account, add one:

1. Sign in to the Microsoft Entra admin center as at least a [Cloud Application Administrator](../identity/role-based-access-control/permissions-reference#cloud-application-administrator).
2. Open **Entra ID** &gt; **Enterprise apps** &gt; **New application**.
3. In **Add from the gallery**, search for **Snowflake**.
4. Select **Snowflake** and add the application to your tenant.
5. Make sure the administrator who will configure governance connectivity is an [owner of the application](../identity/enterprise-apps/assign-app-owners).

For more information, see [Add Snowflake from the gallery](../identity/saas-apps/snowflake-tutorial#add-snowflake-from-the-gallery). Use the same enterprise application throughout the remaining steps.

### Configure and start discovery

These credentials let Microsoft Entra ID Governance retrieve Snowflake users, roles, and entitlements and grant access. They are separate from the credentials used for System for Cross-domain Identity Management (SCIM) provisioning to manage identity lifecycles in Snowflake.

1. Open the selected Snowflake enterprise application, select **Provisioning**, and open the **Connectivity** page in the provisioning configuration.
2. Configure discovery and identity governance connectivity with the following information:

    - **Tenant URL**: The Snowflake account URL, in the format `https://<organization-name>-<account-name>.snowflakecomputing.com`.
    - **API token**: The token generated when you prepared Snowflake for discovery.
    - **Warehouse**: The warehouse specified in the preparation script. The warehouse name is case-sensitive.

    [![Screenshot of Snowflake discovery and identity governance connectivity settings with Tenant URL, API token, and Warehouse fields.](media/tutorial-dynamic-permissions-prevent-excessive-permissions/configure-snowflake-discovery-connection.png)](media/tutorial-dynamic-permissions-prevent-excessive-permissions/configure-snowflake-discovery-connection.png#lightbox)
3. Select **Save**.
4. In the selected Snowflake enterprise application, open **Provisioning** &gt; **Discover identities**.
5. On the discovery page, select **Discover identities** to start the process. Discovery can take several hours to complete. For the initial run, allow discovery to run overnight. To view the discovery report, complete Configure and start provisioning to create the provisioning job and ensure attribute mappings are present. The discovery report requires attribute mappings to display.

    [![Screenshot of the Snowflake enterprise application with Discover identities highlighted in the left navigation and toolbar.](media/tutorial-dynamic-permissions-prevent-excessive-permissions/discover-snowflake-identities.png)](media/tutorial-dynamic-permissions-prevent-excessive-permissions/discover-snowflake-identities.png#lightbox)

### Configure and start provisioning

Configure provisioning on the selected Snowflake enterprise application. If provisioning is already configured, review its settings and test the connection instead of creating another configuration.

1. Follow [Configure Snowflake for automatic user provisioning with Microsoft Entra ID](../identity/saas-apps/snowflake-provisioning-tutorial) to prepare Snowflake and configure provisioning on that enterprise application.
2. In the provisioning configuration, test the connection and review the attribute mappings and provisioning scope.
3. After configuring provisioning, check the **Job ID** on the provisioning **Overview** page. Confirm that it begins with `snowFlake` rather than `scim` to verify you're using the Snowflake gallery application.
4. On the provisioning **Overview** page, confirm that the provisioning job has been started. If it hasn't, select **Start provisioning**.

## Enable dynamic permissions remediation for a catalog

Enable permission remediation on the catalog where you'll add Snowflake resources. You can use an existing catalog or create one as part of the following steps.

This setting applies to every supported resource in the catalog that has connectivity configured. Snowflake is currently the only supported application.

1. As at least an Identity Governance Administrator, open the Microsoft Entra admin center through https://aka.ms/SnowflakeGovernance and sign in. Use this link to include the required preview feature flag in the URL.
2. If you don't have a catalog for Snowflake, [create a catalog](entitlement-management-catalog-create#create-a-catalog).
3. Open **ID Governance** &gt; **Dynamic permissions (preview)**.
4. On **Resources**, choose **Enable dynamic permissions**.

    [![Screenshot of the Dynamic permissions Resources page with the Enable dynamic permissions button highlighted.](media/dynamic-permissions-manage-catalog-settings/enable-dynamic-permissions.png)](media/dynamic-permissions-manage-catalog-settings/enable-dynamic-permissions.png#lightbox)
5. Choose the catalog where you want permission remediation enabled.
6. Review the information and change **Permission remediation** to **Enabled**.
7. Confirm by selecting **Enable dynamic permissions**.

## Add Snowflake resources to your catalog

Add the enterprise application and individual Snowflake resources to your catalog.

For all Snowflake resources, select **Applications** on the **Add resources to catalog** page, then select your Snowflake enterprise application. The following table describes the options in the **Resource Type** dropdown in the **Select applications** pane.

| Resource Type dropdown option | Select | Roles available in access packages |
| --- | --- | --- |
| **Application** | The Snowflake enterprise application | Snowflake account roles and the Microsoft Entra **User** app role |
| **App-local database (Preview)** | A specific Snowflake database | Roles from that database |
| **App-local application (Preview)** | A specific Snowflake application | Roles from that application |

The Snowflake administrator needs catalog administration rights and the required enterprise application authorization. To add the resources:

1. Open the Microsoft Entra admin center through https://aka.ms/SnowflakeGovernance and sign in with permission to manage the catalog and add Snowflake resources. Use this link to include the required preview feature flag in the URL.
2. Browse to **ID Governance** &gt; **Catalogs** and open the catalog.
3. Select **Resources** &gt; **Add resources** &gt; **Applications**.
4. In **Application**, select the enterprise application representing the Snowflake account.
5. In **Resource Type**, select **Application**. Select the enterprise application in the results, then select **Select**.
6. Select **Add** to add the selected resource to the catalog.
7. Repeat the procedure using the same enterprise application. In **Resource Type**, select **App-local database (Preview)**, select the database you want to govern, and select **Select**, then **Add**.

    If the **Resource Type** dropdown doesn't appear, see Resource Type doesn't appear in the Select applications pane.

    [![Screenshot of the Select applications pane showing App-local database (Preview) and discovered Snowflake databases.](media/entitlement-management-snowflake-configure/select-snowflake-database.png)](media/entitlement-management-snowflake-configure/select-snowflake-database.png#lightbox)
8. To add a Snowflake application, repeat these steps using the same enterprise application. In **Resource Type**, select **App-local application (Preview)**, select the Snowflake application you want to govern, and select **Select**, then **Add**.

Discovery must be working and the required preview feature flag must be present in the URL for **Resource Type** to appear.

You'll select roles from these resources when you create an access package. Include the enterprise application's **User** app role for identity provisioning and the required Snowflake database roles for access in the same package.

## Create a Snowflake access package

Create one access package containing both the enterprise application's **User** app role and the required Snowflake database roles. Both resources must be in the same catalog.

When a user receives the access package, the **User** app role creates an assignment to the Snowflake enterprise application in Microsoft Entra ID. The provisioning service uses that application assignment to provision the user into Snowflake. The database roles grant access within Snowflake.

[![Diagram of one access package containing the User app role for identity provisioning and selected Snowflake roles for access.](media/entitlement-management-snowflake-configure/snowflake-identity-and-role-access.png)](media/entitlement-management-snowflake-configure/snowflake-identity-and-role-access.png#lightbox)

For group-managed account roles, see Choose one assignment path for each account role.

1. Open the Microsoft Entra admin center through https://aka.ms/SnowflakeGovernance to include the required preview feature flag in the URL. Follow [Create an access package](entitlement-management-access-package-create) to start the creation process in that session.
2. On **Basics**, enter the package name and description, and select the catalog.
3. Select **Next: Resource roles**.
4. Select **Applications** to open the **Select applications** pane.
5. In **Application**, select the Snowflake enterprise application.
6. In **Resource Type**, select **Application**. Select the enterprise application in the results, then select **Select**.
7. In the added resource row, select **User** from the **Role** dropdown.

    The same **Role** dropdown also lists Snowflake account roles, labeled **App-local role**. For example, `ACCOUNT_ANALYST (App-local role)` identifies a Snowflake account role rather than the **User** app role. Include the required account roles alongside **User** in the same package.
8. **Optional:** If you created the test role, use the same **Role** dropdown to add `ENTRA_GOV_TEST_ROLE` to the package. Keep the **User** app role in the package as well.
9. Select **Applications** again to add the database to the same package.
10. In **Application**, select the same Snowflake enterprise application. In **Resource Type**, select **App-local database (Preview)**.
11. Select the database in the results, then select **Select**.

    [![Screenshot of the Select applications pane with a Snowflake database selected for an access package.](media/entitlement-management-snowflake-configure/add-snowflake-database-to-package.png)](media/entitlement-management-snowflake-configure/add-snowflake-database-to-package.png#lightbox)
12. In the database resource row, choose the Snowflake role from the **Role** dropdown. Repeat the resource-selection steps for any additional resources and roles required in the same package.

    Snowflake database and application roles are labeled **App-local role**. To include a Snowflake application role, add the application resource to the catalog and then to this package, and choose its role from the resource row's **Role** dropdown. Keep the enterprise application's **User** app role in the same package.

    [![Screenshot of a Snowflake database resource row with an App-local role available in the Role dropdown.](media/entitlement-management-snowflake-configure/select-snowflake-database-role.png)](media/entitlement-management-snowflake-configure/select-snowflake-database-role.png#lightbox)
13. Confirm that **Resource roles** includes both the enterprise application's **User** app role and the selected Snowflake roles, including the optional test role if you're using it.
14. Continue to **Requests** and configure who can receive the package and any required approvals. To have a Snowflake resource owner approve requests, designate that person as an approver in the policy; a catalog role isn't required for approval.
15. Configure the assignment lifecycle and finish creating the package. To test user requests, use a policy that lets the test user request access. To test administrator assignments, use a policy that permits direct assignments.

For an existing package, use [Add or remove resource roles](entitlement-management-access-package-resources).

## Test Snowflake access and removal

Before broader deployment, use a dedicated Microsoft Entra test user to test the package containing both the **User** app role and the selected Snowflake roles. Record the user's existing access so you can distinguish it from access delivered by the test package.

### Assign the access package to a test user

Choose one assignment path:

- **My Access:** Have an eligible test user [request the access package](entitlement-management-request-access). Complete any required approvals and check **Request history** for status.
- **Administrator assignment:**[Add an assignment](entitlement-management-access-package-assignments) using a policy that permits direct assignment and for which the test user is eligible.

### Verify access in Snowflake

An approved request alone doesn't confirm access in Snowflake.

1. Confirm that the access package assignment completed without resource delivery errors.
2. Open the Snowflake enterprise application and select **Users and groups**. Verify that the test user is assigned either directly or through membership in a group assigned to the enterprise application.
3. View the [provisioning logs](../identity/monitoring-health/concept-provisioning-logs) filtered for the test user. Logs might take a few minutes to appear. Have a Snowflake administrator confirm that the corresponding user exists in Snowflake.
4. Have a Snowflake administrator verify the user's role access on the selected resource. For the optional test role, run:

    ```sql
    SHOW GRANTS OF ROLE ENTRA_GOV_TEST_ROLE;
    ```

    Confirm that the results include a grant to the corresponding Snowflake test user. See [SHOW GRANTS](https://docs.snowflake.com/en/sql-reference/sql/show-grants).
5. If you're testing a role with data privileges rather than the empty test role, have the test user confirm they can perform the intended operation.

### Verify access removal

Remove the test assignment and check the resulting access in Snowflake.

1. Remove the test assignment by using [Remove an assignment](entitlement-management-access-package-assignments#remove-an-assignment).
2. Verify that package-delivered access was removed. For the optional test role, run `SHOW GRANTS OF ROLE ENTRA_GOV_TEST_ROLE;` again and confirm that the grant to the test user is absent. Account for access that remains through other grants or role inheritance.

For group-provisioned account roles, also check group membership and the selected assignment path.

### Clean up the test

After verifying removal, clean up only resources created for this test.

1. [Remove the test role from the access package](entitlement-management-access-package-resources#remove-resource-roles).
2. If you created `ENTRA_GOV_TEST_ROLE`, have its owner delete it:

    ```sql
    DROP ROLE ENTRA_GOV_TEST_ROLE;
    ```

    See [DROP ROLE](https://docs.snowflake.com/en/sql-reference/sql/drop-role).
3. Remove the dedicated test user's remaining test package assignments, if any, and follow your configured [provisioning lifecycle](../identity/saas-apps/snowflake-provisioning-tutorial) for user deprovisioning. Don't delete an existing user or remove assignments needed for other work.

## Plan Snowflake access governance

### Choose resources to add to your catalog

**User provisioning**

The **User** role is the enterprise application's only Microsoft Entra app role. Include it alongside the required Snowflake roles in each access package to provision user accounts in Snowflake.

**Access provisioning**

Include the required Snowflake account, database, or application roles in the same access package as **User** to provide access within Snowflake. Choose the catalog resource that provides those roles:

| To govern | Add this resource to the catalog |
| --- | --- |
| **Account roles** | The enterprise application representing the Snowflake account |
| **Database roles** | The individual Snowflake database |
| **Application roles** | The individual Snowflake application |

You can include the enterprise application and individual Snowflake resources in the same catalog.

Adding a resource to a catalog makes all its supported roles available to access package managers for package configuration. Each access package includes only the roles selected for that package.

Include the enterprise application in the catalog even if you only need database or application roles, so you can add its **User** app role to the same packages.

### Choose one assignment path for each account role

Before creating Snowflake role-access packages, check whether Microsoft Entra group provisioning already manages the account roles. Snowflake represents [provisioned groups as account roles](https://docs.snowflake.com/en/user-guide/scim-intro#use-cases). A discovered Snowflake role might therefore correspond to a group you already govern in Microsoft Entra ID.

For example, if the **Team A reporting** group is provisioned to Snowflake, its members receive access through the corresponding account role. If discovery also lists that role, continue governing access through the group's membership. Don't also assign the same role through a Snowflake role-access package.

1. Identify the account roles you intend to govern and whether each has a source Microsoft Entra group. Review the [group mappings and provisioning scope](../identity/saas-apps/snowflake-provisioning-tutorial#step-5-configure-automatic-user-provisioning-to-snowflake), provisioning logs, and corresponding Snowflake roles. Don't rely on matching display names alone.
2. For roles already managed through Microsoft Entra group provisioning, govern membership in the source group. To use entitlement management, add the group to a catalog and include its **Member** resource role in an access package. Use a group whose membership entitlement management can update; see [Add a group or team resource role](entitlement-management-access-package-resources#add-a-group-or-team-resource-role). Don't also include the corresponding Snowflake account role as another assignment path.
3. For account roles not managed through Microsoft Entra group provisioning, use the Snowflake account role in a role-access package. Coordinate with the application administrator before introducing group provisioning for that same role.
4. Record the selected assignment path and the administrator responsible for it. Before moving an existing role from group-based provisioning to Snowflake role-access packages, validate assignment and removal behavior in a test environment and plan the transition with the application and Snowflake administrators.

This choice concerns Snowflake account-role access. Keep the enterprise application's **User** app role in the access package for identity provisioning.

## Manage Snowflake access centrally

In this model, the Snowflake administrator manages the enterprise application connection, adds Snowflake resources to the catalog, and manages access packages.

Use these roles for the tasks you perform.

| Role | Tasks |
| --- | --- |
| **Application Administrator** | - Add the application from the gallery. |
| **Application owner** | - [Configure user provisioning](../identity/saas-apps/snowflake-provisioning-tutorial#step-5-configure-automatic-user-provisioning-to-snowflake). |
| **Identity Governance Administrator** | - [Create catalogs](entitlement-management-catalog-create#create-a-catalog). |
| **Catalog creator** | - [Create catalogs](entitlement-management-catalog-create#create-a-catalog). |
| **Catalog owner** | - [Add resources to a catalog](entitlement-management-delegate#required-roles-to-add-resources-to-a-catalog), with ownership of the Snowflake enterprise application.<br>- [Configure access packages and policies](entitlement-management-access-package-create).<br>- [Add and remove access package assignments](entitlement-management-access-package-assignments). |
| **Access package manager** | - [Configure access packages and policies](entitlement-management-access-package-create).<br>- [Add and remove access package assignments](entitlement-management-access-package-assignments). |
| **Access package assignment manager** | - [Add and remove access package assignments](entitlement-management-access-package-assignments). |

### Manage access centrally

Use this model when the Snowflake administrator manages the Snowflake access packages in the selected catalog.

| Persona | Microsoft Entra permissions | Responsibility |
| --- | --- | --- |
| **Central IT team** | Identity Governance Administrator for catalog setup; application administration permissions for enterprise application ownership | Provide the enterprise application and catalog, and assign their owners |
| **Snowflake administrator** | Enterprise application owner and Catalog owner | Configure connection credentials, add resources, and create packages for account, database, and Snowflake application roles |
| **Snowflake resource owner** | None | Approve requests when designated in a package policy |
| **Snowflake user** | None | Request packages for which the user is eligible |

1. **Central IT team:** Create a catalog and assign the Snowflake administrator as a [Catalog owner](entitlement-management-catalog-create#add-more-catalog-owners) and an owner of the Snowflake enterprise application.
2. **Snowflake administrator:** Add the enterprise application to the catalog for its **User** app role and any required account roles. Add each database or Snowflake application that provides the required database or application roles.
3. **Snowflake administrator:** Create the access packages in that catalog, including **User** alongside the required Snowflake roles. Configure eligible requestors, approvals, and assignment duration.
4. **Snowflake administrator:** Where resource-owner approval is needed, [designate the Snowflake resource owner as an approver](entitlement-management-access-package-approval-policy) in the corresponding package policy.

## Use access packages alongside dynamic permissions

Access packages and [dynamic permissions](dynamic-permissions-overview) provide complementary governance experiences. Access packages use the catalog resources that provide the required roles.

For dynamic permissions, onboard the enterprise application representing the Snowflake account. You don't need to add individual Snowflake resources separately to a catalog for that model.

## Troubleshoot Snowflake access governance

Select your symptom to find the troubleshooting steps. You might need access to the catalog and requests, an application administrator to inspect provisioning, and a Snowflake administrator.

| Symptom | Troubleshooting steps |
| --- | --- |
| **The discovery report doesn't appear** | Check provisioning configuration and attribute mappings |
| **Resource Type doesn't appear** | Check licensing and feature availability |
| **Snowflake databases or applications aren't listed** | Check resource discovery |
| **A role isn't listed** | Check the resource and role |
| **A user isn't present in Snowflake** | Check user provisioning |
| **A role assignment isn't delivered** | Check role delivery errors |

### The discovery report doesn't appear

The discovery report requires a provisioning job with attribute mappings; the default mappings are sufficient. Starting discovery alone doesn't configure these prerequisites.

1. Complete Configure and start provisioning on the same Snowflake enterprise application to create the provisioning job. If a job already exists, review it instead of creating another.
2. Confirm that attribute mappings are present in the provisioning configuration.
3. Return to **Provisioning** &gt; **Discover identities** to view the report. For the initial discovery run, allow discovery to run overnight. Subsequent discovery runs typically occur daily.

### Resource Type doesn't appear in the Select applications pane

If **Resource Type** is missing, ask the application and licensing administrators to verify:

- **Preview URL:** Open the Microsoft Entra admin center through https://aka.ms/SnowflakeGovernance, then reopen the catalog or access package. The link adds the required preview feature flag to the URL.
- **Dynamic permissions:** Confirm that dynamic permissions is enabled on the selected catalog. See Enable dynamic permissions remediation for a catalog.
- **Discovery:** Review governance connectivity by following Configure and start discovery. In the selected enterprise application, open **Provisioning** &gt; **Discover identities** to check discovery progress. Check discovered resources in the **Select applications** pane and roles in the access package's **Role** dropdown.
- **Licensing:** Check active products and prerequisites against [Microsoft Entra ID Governance licensing fundamentals](licensing-fundamentals).
- **Provisioning job:** Confirm that the Snowflake enterprise application has an active provisioning job and that you've started it.
- **License changes:** If the tenant previously had the required license, include that context when investigating.

### Snowflake databases or applications don't appear in the resource picker

This preview supports Snowflake account, database, and application roles. It doesn't support direct Snowflake privilege assignments, instance roles, or additional resource types such as warehouses, schemas, and tables.

If a database or application is missing from the resource picker, check:

- **Application:** Confirm that the selected enterprise application represents the intended Snowflake account.
- **Discovery:** Have the application administrator review governance connectivity by following Configure and start discovery. In the selected enterprise application, open **Provisioning** &gt; **Discover identities** to check discovery progress.
- **Timing:** Allow **24 hours** for discovery to complete and for resources and roles to appear.
- **Availability:** Confirm the required license and feature availability in the tenant.

### A Snowflake role doesn't appear in the access package's Role dropdown

If a role is missing from the dropdown, confirm that the appropriate resource is in the catalog:

- **Account roles:** The Snowflake enterprise application.
- **Database roles:** The database that contains the role.
- **Application roles:** The Snowflake application that provides the role.

Each database or Snowflake application must be added to the catalog for its roles to be available in access packages.

Check the role in Snowflake and Microsoft Entra entitlement management:

- **Role in Snowflake:** Have the Snowflake administrator list roles in the intended account, database, or application. See [List account roles](https://docs.snowflake.com/en/sql-reference/sql/show-roles), [List database roles](https://docs.snowflake.com/en/sql-reference/sql/show-database-roles), or [List application roles](https://docs.snowflake.com/en/sql-reference/sql/show-application-roles).
- **Discovered role:** After allowing **24 hours** for discovery, check the added resource row's **Role** dropdown in the access package. Discovered Snowflake roles have the **App-local role** label. If the role is still missing, review discovery connectivity and progress.

Use the **User** application role for identity provisioning and a Snowflake role for access provisioning.

### A user isn't present in Snowflake

If the user account is missing from Snowflake, verify provisioning before troubleshooting role delivery:

1. Open the access package containing the enterprise application's **User** app role, select **Assignments**, and select the user's assignment to review its details. Confirm that delivery completed without errors. See [View access package assignments](entitlement-management-access-package-assignments#view-who-has-an-assignment).
2. Have the application administrator check whether the user is [in scope for provisioning](../identity/saas-apps/snowflake-provisioning-tutorial#step-4-define-who-is-in-scope-for-provisioning).
3. Review the user's provisioning results in the [provisioning logs](../identity/monitoring-health/concept-provisioning-logs). Resolve errors by using the [Snowflake provisioning guide](../identity/saas-apps/snowflake-provisioning-tutorial).
4. Confirm that the corresponding user exists in Snowflake before retrying role delivery.

### A role assignment isn't delivered

To view delivery errors for the failed role assignment:

1. Open the access package in the Microsoft Entra admin center.
2. Select **Requests** and open the affected request.
3. If delivery errors are listed, select the error count to view their details.
4. Compare the failed resource with the resource and role configured in the package.

For the complete procedure, see [View a request's delivery errors](entitlement-management-troubleshoot#view-a-requests-delivery-errors).

Check these possible causes and next steps:

- **User and role:** Have the Snowflake administrator verify access in Snowflake for the intended user and resource. That procedure includes an example for the optional test role. Capture the reported delivery error.
- **Shared databases:** Granting access to shared Snowflake databases isn't supported.
- **Retry:** After correcting the cause, follow [Reprocess a request](entitlement-management-troubleshoot#reprocess-a-request) if eligible. Avoid replacement assignments while a request is processing.

### Collect troubleshooting information

If the issue remains unresolved, provide the following through your approved support process:

- **Context:** Operation time and time zone, enterprise application, and access package.
- **Resource and role:** Selected Snowflake resource and role name.
- **Results:** Request error details, provisioning results, and observed Snowflake access.