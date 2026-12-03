---

copyright:

  years: 2024, 2026
lastupdated: "2026-12-02"

keywords: resources, resource quota, quota, service limit

subcollection: account

---

{{site.data.keyword.attribute-definition-list}}

# Viewing {{site.data.keyword.cloud_notm}} resource quotas and service limits
{: #view-resource-quota}

{{site.data.keyword.cloud_notm}} resource quotas let you view and manage limits for infrastructure services, account management, and IAM to prevent overconsumption.
{: shortdesc}

Quotas are the maximum limit for resources in your account. You can view and manage them on the [Resource quotas and service limits](/account/resource-quotas){: external} page. If the default limit of resources is not suitable for your business needs, you can request the increase of your resource quota values.

## Viewing your resource quotas
{: #view-quota-resource}

Check the resource quotas in your account to make sure that you optimize your resource usage and maintain resource performance. To view your resource quotas, complete the following steps:

1. In the {{site.data.keyword.cloud_notm}} console, click **Manage > Account > Account resources > Resource quotas**.
1. In the **Resource quotas and service limits** page, select the category that your resource is associated with. You can filter the resources by regions, and by whether the resource quotas are adjustable.
1. Click the **Actions** icon ![Actions icon](../icons/action-menu-icon.svg "Actions") of a specific resource and select **View quota details**. You can find more details on the **Resource quota details** side panel, including the default quota metric, quota type, default quota limit, current quota limit, current utilization, and whether the resource quota is adjustable.

If your resource associated with the infrastructure service is at capacity and you reached the default quota limit, you can create a support case in the [Support Center](/unifiedsupport/cases/add){: external} to adjust the quota limit. For more information, see [Increasing account limits](/docs/iam?topic=iam-account-limits).

You can't adjust the quota limit for resources that are associated with IAM. For more information on the maximum limits for IAM resources, see [{{site.data.keyword.cloud_notm}} IAM limits](/docs/account?topic=account-known-issues#access-tag-limits).
{: note}
