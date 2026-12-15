---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-15"

keywords: cost estimator, new experience, migration sizing, rvtools, inventory upload

subcollection: account

content-type: how-to

---

{{site.data.keyword.attribute-definition-list}}

# Uploading and converting RVTools reports
{: #ce-import-inventory}

Upload virtual machine inventory reports (such as RVTools reports in Excel format) to the Cost Estimator new experience to convert on-premises infrastructure data into equivalent {{site.data.keyword.cloud_notm}} server configurations.
{: shortdesc}

## Uploading your inventory report
{: #ce-upload-inventory-report}

To upload an existing inventory report:

1. On the Cost Estimator dashboard or canvas, click **Upload file**.
1. Select and upload your virtual machine inventory report (`.xlsx` format from RVTools).
1. The tool analyzes the file and displays an **Environment Summary** that lists:
   * Total active virtual machines
   * Total CPU cores
   * Total memory (RAM)
   * Total storage capacity

## Converting to {{site.data.keyword.cloud_notm}} configurations
{: #ce-convert-configurations}

To convert your on-premises infrastructure stats:

1. Review the details in the **Environment Summary**.
1. Click **Confirm**. Cost Estimator converts your on-premises statistics into equivalent {{site.data.keyword.cloud_notm}} server configurations and places them directly onto your canvas.
1. Review and adjust individual service parameters on the canvas or open the summary sidebar to export your bill of materials.

## Next steps
{: #ce-import-inventory-next-steps}

* [Estimating workload costs with Cost Estimator (new experience)](/docs/account?topic=account-cost-estimator)
* [Organizing services into groups](/docs/account?topic=account-ce-group-services)
