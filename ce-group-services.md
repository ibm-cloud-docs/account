---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-15"

keywords: cost estimator, new experience, groups, group services, production, disaster recovery, DR site, primary site, secondary site, sub-totals

subcollection: account

content-type: how-to

---

{{site.data.keyword.attribute-definition-list}}

# Organizing services into groups
{: #ce-group-services}

Group the services in your Cost Estimator estimate by environment or site, such as Production, Primary site, Secondary site, and DR site, so that you can see the cost of each one at a glance.
{: shortdesc}

As an estimate grows, the canvas can fill up with many service tiles. Groups collect related tiles into collapsible containers. Each group shows its service count and a combined monthly sub-total, so you can compare environments without scanning every tile. The sidebar summary continues to show the total for the whole estimate.

## Before you begin
{: #ce-group-services-prereqs}

Add the services for your solution to the canvas. You can add services manually, upload and convert an RVTools report, or apply a solution template. For more information, see [Estimating workload costs with Cost Estimator (new experience)](/docs/account?topic=account-cost-estimator).

## Understanding the use case
{: #ce-group-services-use-case}

A typical workload is deployed across more than one environment or location. Grouping by environment or site lets you see the cost of each one separately.

| Group | What it contains |
|-------|------------------|
| Production | The services that run your live workload. |
| Primary site | The services that are deployed in your main location. |
| Secondary site | The services that are deployed in a second location. |
| DR site | The services that are kept ready to recover the workload after a failure. |
{: caption="Example groups for environments and sites"}

Each service tile belongs to one group at a time.

## Creating a group
{: #ce-create-group}

To create a group for each environment or site:

1. On the canvas, select the check boxes on the service tiles that belong to the same environment or site.
1. Click **Create a group**.
1. Repeat these steps for each environment or site.

## Reviewing costs by environment
{: #ce-review-group-costs}

Groups display as collapsible containers that show the number of services and the combined monthly sub-total. Collapse the groups to compare the cost of each environment at a glance. Expand a group to adjust the services inside it.

## Next steps
{: #ce-group-services-next-steps}

* [Estimating costs with solution templates](/docs/account?topic=account-ce-estimate-templates)
* [Uploading and converting RVTools reports](/docs/account?topic=account-ce-import-inventory)
