# NordPass for Microsoft Sentinel: test build 4.0.0

**Test builds only.** Customers install the solution from Content Hub. These buttons install unpublished versions so
QA can test them. The customer guide for 4.0.0 (installation and "Upgrading from version 3.x") is
[SOLUTION_README in the internal repo](https://codehub.digitalarsenal.net/nord-projects/nordpass/backend/ms-sentinel-activity-integration/-/blob/SYSTEMS-4618-clean-cut-over/SOLUTION_README.md)
and is part of the test.

Requirements: `Owner` on the resource group (the Function App template assigns roles), a Log Analytics workspace with
Microsoft Sentinel enabled (a **new** one per scenario), a NordPass test organization with an Activities API token.

## 1. Install solution 4.0.0

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FNordSecurity%2Fnordpass-azure-sentinel-dev%2Frefs%2Fheads%2Ftest-4.0.0%2FSolutions%2FNordPass%2FPackage%2FmainTemplate.json)

**Fill in the form:** resource group = the workspace's resource group, `Workspace` = the workspace **name**,
`Workspace-location` = the workspace region as an Azure name (e.g. `northeurope`, see the workspace's *Overview*;
without it **Connect** fails with `LocationRequired`). Leave the other fields as they are.

Same as installing or updating from Content Hub: the *NordPass (Serverless)* and *[Deprecated] NordPass* connectors
and 9 analytic rule templates (2.0.0). Then open **Data connectors** > **NordPass (Serverless)** > **Open connector
page**, select the region, enter the token and select **Connect**.

## 2. Baseline for the upgrade test: solution 3.1.0

Use only for the scenario "upgrade from 3.1.0", in a separate workspace. Afterwards install 4.0.0 (button 1) into the
**same** workspace and follow "Upgrading from version 3.x" in the customer guide.

**a. Solution 3.1.0** (connector page, parser, 9 rule templates 1.1.0):

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FNordSecurity%2Fnordpass-azure-sentinel-dev%2Frefs%2Fheads%2Fstaging%2FSolutions%2FNordPass%2FPackage%2FmainTemplate.json)

Fill in the form as for button 1.

**b. Azure Function connector 3.1.0**, the same button customers use:

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://aka.ms/sentinel-Nordpass-azuredeploy)

API URL: `https://api-activities.<eu|us>.nordpass.com/v2/activities/query` (full path). Then create the 9 rules from
their templates (**Analytics** > **Rule templates**).

## Notes

- Analytic rules install as **templates**: nothing fires until you create a rule from one.
- Events appear in `NordPassActivityLogs_CL` about 5 minutes after they happen.
- Known in 4.0.0: about 1 in 60 events is stored twice and can cause a duplicate alert. No import of events from before
  **Connect**.
