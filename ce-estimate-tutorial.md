---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-15"

keywords: cost estimator, new experience, estimate costs, workload, canvas, bill of materials, best practices, limitations, disclaimer

subcollection: account

content-type: how-to

---

{{site.data.keyword.attribute-definition-list}}

# Estimating workload costs with Cost Estimator (new experience)
{: #cost-estimator}

Size, model, and estimate costs for running workloads on {{site.data.keyword.cloud_notm}} with the {{site.data.keyword.cloud_notm}} Cost Estimator new experience.
{: shortdesc}

This topic describes how to create an estimate on the Cost Estimator canvas, add and configure services, review the calculated costs, and export a bill of materials.

## About Cost Estimator
{: #ce-about}

The {{site.data.keyword.cloud_notm}} Cost Estimator is a self-service web tool that sizes, models, and estimates costs for running workloads on {{site.data.keyword.cloud_notm}}. By replacing spreadsheets with an interactive canvas, the tool delivers transparent and accurate cost forecasting.

With Cost Estimator (new experience), you can:

* **Configure multi-service estimates**: Build estimates across services by using interactive sliders, controls, and checklists.
* **Validate sizing and pricing**: Verify configuration options against {{site.data.keyword.cloud_notm}} sizing rules to display supported configurations and pricing details.
* **Size migration workloads**: Upload virtual machine inventory files (such as RVTools reports) to map workloads to matching {{site.data.keyword.cloud_notm}} configurations.

### Original experience and new experience
{: #ce-about-experiences}

Cost Estimator is available in two experiences. When you go to the [Cost Estimator](/estimator) page, the original experience is displayed first. To use the new experience, click **Try new experience**. To go back to the original experience, click **Return**.

| | Original experience | New experience |
|---|---|---|
| How you build an estimate | Add products and plans from the catalog to a saved estimate. | Add and configure services on an interactive canvas. |
| Other capabilities | Share an estimate by link, create quotes for classic infrastructure services, and view supported billing currencies. | Upload RVTools reports, apply solution templates, group services, and export a bill of materials. |
| Documentation | [Estimating costs with Cost Estimator (original experience)](/docs/account?topic=account-estimate-cost) | This topic and the related topics. |
{: caption="Cost Estimator experiences" caption-side="top"}

## Before you begin
{: #ce-prereqs}

You can create a single estimate without logging in. To save and manage estimates, make sure that you have access to an [{{site.data.keyword.cloud_notm}} account](https://cloud.ibm.com/registration/){: external}.

Cost Estimator supports the following access levels:

* **Unauthenticated users**: Create a single workload estimate on the canvas without logging in.
* **Client (Authenticated)**: Create and manage multiple estimates, build and save solution templates, and export Bills of Materials (BOM).
* **Seller (Authenticated)**: Perform all client actions and apply seller discounts to estimates.

## Step 1: Open the new experience
{: #ce-open-new-experience}

Go to the Cost Estimator new experience:

1. Go to the [Cost Estimator](/estimator) page.
1. Click **Try new experience**. The Cost Estimator new experience opens. You can also go directly to [`https://cloud.ibm.com/estimator/pricing`](/estimator/pricing).

To go back to the original experience at any time, click **Return**.
{: tip}

## Step 2: Name your estimate
{: #ce-name-estimate}

Organize and track your drafts by assigning a descriptive project name:

1. Click **Start a new estimate** on your dashboard to open a workspace canvas.
1. Click the title in the page header (default is `Untitled Estimate`).
1. Enter a descriptive name for your estimate (such as `Core Migration - Phase 1`).

## Step 3: Choose a starting option
{: #ce-start-new-estimate}

If you are starting fresh, choose one of the three starting options:

* **Add cloud services**: Add and configure services manually on the canvas (covered in the following steps).
* **Upload and convert RVTools reports**: Upload virtual machine inventory reports (such as RVTools in Excel format) to convert on-premises infrastructure stats into {{site.data.keyword.cloud_notm}} configurations. For more information, see [Uploading and converting RVTools reports](/docs/account?topic=account-ce-import-inventory).
* **Browse solution templates**: Select from a catalog of preconfigured solution templates. For more information, see [Estimating costs with solution templates](/docs/account?topic=account-ce-estimate-templates).

Next, complete the following steps to build and export your estimate.

## Step 4: Add services to your canvas
{: #ce-add-services-canvas}

Add the required cloud infrastructure and platform services to your workspace:

1. Click **Add a service** to open the service catalog.
1. Search for services, browse categories (such as Compute, Storage, and Databases), or filter by cloud deployment region (such as US South or EU Frankfurt).
1. Select offerings (such as VPC Virtual Servers or Power Virtual Server) to place them onto your workspace canvas.

## Step 5: Populate input parameters and calculate costs
{: #ce-populate-parameters-calculate}

Configure resource specifications for each service on your canvas:

1. Select a service tile on the canvas to open its configuration form.
1. Specify resource parameters (such as virtual CPUs, RAM, and storage disks) by using sliders and selection controls.
1. Review the updated estimate in the sidebar summary. The tool validates resource rules and recalculates list and net prices in real time as you adjust values.

## Step 6: [Optional] Organize services into groups
{: #ce-group-services-step}

Group related services together to organize complex configurations (such as separating Production, Primary site, Secondary site, and DR site environments):

1. Select the check boxes on the service tiles you want to group.
1. Click **Create a group**.
1. Groups display as collapsible containers that show total service counts and combined monthly sub-totals.

For more information, see [Organizing services into groups](/docs/account?topic=account-ce-group-services).

## Step 7: [Optional] Save and version your estimate
{: #ce-save-version-estimate}

Save your progress and manage alternative design versions:

1. Click **Save** to commit your changes. The status indicator displays `Draft saved` or `Unsaved changes`.
1. To create design variations or version forks, click **Save As** to store an exact clone of your current canvas under a new name.

For more information about finding and reopening saved estimates, see [Managing your estimates](/docs/account?topic=account-ce-manage-estimates).

## Step 8: Download spreadsheets (Bill of Materials)
{: #ce-download-spreadsheets}

Export your complete bill of materials for review and reporting:

1. Click **Export spreadsheet** in the summary sidebar to open the Bill of Materials modal.
1. Review the pricing quote summary, monthly costs, term savings, and combined discounts.
1. Click **Download spreadsheet** to generate and download an Excel (`.xlsx`) report containing the structured bill of materials, pricing terms, and purchasing guidelines.

## Next steps
{: #ce-tutorial-next-steps}

To explore alternative ways to model your workloads, see:

* [Uploading and converting RVTools reports](/docs/account?topic=account-ce-import-inventory)
* [Estimating costs with solution templates](/docs/account?topic=account-ce-estimate-templates)

If you have questions or run into problems, see the [FAQ for Cost Estimator](/docs/account?topic=account-ce-faq) and [Troubleshooting Cost Estimator](/docs/account?topic=account-ts-ce-not-loading).

## Best practices for creating estimates
{: #ce-best-practices}

Follow these best practices to create accurate and useful estimates in {{site.data.keyword.cloud_notm}} Cost Estimator.

### Recommended practices when creating an estimate
{: #ce-best-practices-estimate}

* Estimate by using realistic usage assumptions.
* Review region-specific pricing.
* Include all dependent services.
* Create separate estimates for alternative architectures.
* Revisit estimates before deployment to validate pricing.

### Reviewing saved estimates
{: #ce-best-practices-review}

Review and refresh your estimates before you make deployment decisions, especially if pricing or service configurations might have changed since you created the estimate.

## Known limitations
{: #ce-limitations-known}

Contract pricing, promotional discounts, tax calculations, and certain advanced service configurations might not be represented in the estimate.

## Disclaimer
{: #ce-limitations-disclaimer}

Cost estimates are provided for planning purposes only and do not constitute a billing commitment. Actual charges might vary based on service usage, pricing changes, applicable discounts, taxes, and other factors. Always review the latest {{site.data.keyword.cloud_notm}} pricing information before you make purchasing decisions.
