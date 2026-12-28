# NordPass for Microsoft Sentinel: test build 4.0.0

**Test builds only.** Customers install the solution from Content Hub. These buttons install unpublished versions so
QA can test them. The customer guide for 4.0.0 (installation and "Upgrading from version 3.x") is
[SOLUTION_README in the internal repo](https://codehub.digitalarsenal.net/nord-projects/nordpass/backend/ms-sentinel-activity-integration/-/blob/SYSTEMS-4618-clean-cut-over/SOLUTION_README.md)
and is part of the test.

Requirements: `Owner` on the resource group (the Function App template assigns roles), a Log Analytics workspace with
Microsoft Sentinel enabled (a **new** one per scenario), a NordPass test organization with an Activities API token.

**Form for every button:** resource group = the workspace's resource group, `Workspace` = the workspace **name**. The
workspace region is read from the workspace. The baseline buttons also ask for the API region (`eu` / `us`) and the
token, and build the API URL themselves.

## 1. Install solution 4.0.0

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FNordSecurity%2Fnordpass-azure-sentinel-dev%2Frefs%2Fheads%2Ftest-4.0.0%2FSolutions%2FNordPass%2FTestButtons%2Finstall_4.0.0.json)

Same as installing or updating from Content Hub: the *NordPass (Serverless)* and *[Deprecated] NordPass* connectors
and 9 analytic rule templates (2.0.0). Then open **Data connectors** > **NordPass (Serverless)** > **Open connector
page**, select the region, enter the token and select **Connect**.

## 2. Baseline for the upgrade test: 3.1.0 (API v2)

Solution 3.1.0 (connector page, parser, 9 rule templates) **and** the Azure Function connector 3.1.0, in one
deployment. Use only for the scenario "upgrade from 3.1.0", in a separate workspace.

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FNordSecurity%2Fnordpass-azure-sentinel-dev%2Frefs%2Fheads%2Ftest-4.0.0%2FSolutions%2FNordPass%2FTestButtons%2Finstall_3.1.0.json)

## 3. Baseline for the upgrade test: 3.0.1 (API v1)

Solution 3.0.1 (connector page, 9 rule templates, workbook) **and** the Azure Function connector 3.0.1, in one
deployment. Use only for the scenario "upgrade from 3.0.x", in a separate workspace.

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FNordSecurity%2Fnordpass-azure-sentinel-dev%2Frefs%2Fheads%2Ftest-4.0.0%2FSolutions%2FNordPass%2FTestButtons%2Finstall_3.0.1.json)

**After a baseline button:** create the rules from their templates (**Analytics** > **Rule templates**) and check that
events arrive in `NordPassEventLogs_CL`. Then install 4.0.0 (button 1) into the **same** workspace and follow
"Upgrading from version 3.x" in the customer guide.

Both baselines are pinned to Microsoft's repository (3.1.0: commit `76ab84511d`, 3.0.1: release commit `641414f0f7`; its
Function uses the table and data collection rule templates from `f752f7db51`, because the 3.0.1 ones no longer deploy),
so they install those versions even after 4.0.0 is published. Don't use the *Deploy to Azure* button on the old
connector page: it always installs the latest Function from `master`.

## Notes

- Analytic rules install as **templates**: nothing fires until you create a rule from one.
- Events appear in `NordPassActivityLogs_CL` about 2–3 minutes after they happen.
- No import of events from before **Connect**, and no catch-up of the time while disconnected.
- To change the token: **Disconnect**, then **Connect** with the new token. Two connections at the same time store
  every event twice.
