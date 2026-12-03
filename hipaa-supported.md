---

copyright:

  years: 2018, 2026
lastupdated: "2026-12-02"

keywords: HIPAA, PHI, HITECH

subcollection: account

---

{{site.data.keyword.attribute-definition-list}}

# Enabling HIPAA support for your {{site.data.keyword.cloud_notm}} account
{: #enabling-hipaa}

Enable HIPAA support for your {{site.data.keyword.cloud_notm}} account to securely store Protected Health Information and access HIPAA-compliant catalog services.
{: shortdesc}

The US Health Insurance Portability and Accountability Act (HIPAA) and the Health Information Technology for Economic and Clinical Health (HITECH) Act define standards for handling electronic healthcare transactions and information. If you or your company is a covered entity as defined by HIPAA, you must enable the HIPAA Supported setting if you run sensitive workloads that are regulated under HIPAA and the HITECH Act. Learn more about {{site.data.keyword.cloud_notm}} compliance in [Compliance on the {{site.data.keyword.cloud_notm}}](https://www.ibm.com/products/cloud/compliance){: external}.

Enabling this setting has the following effects:

* Enables you to filter on HIPAA Enabled services in the catalog
* Indicates to {{site.data.keyword.IBM_notm}} that your account stores protected health information (PHI)
* Digitally accepts the {{site.data.keyword.IBM_notm}} Business Associate Addendum (BAA) for covered entities

Enable this setting only if you or your company is a covered entity as defined by HIPAA. If you or your company is a business associate of a covered entity, [contact {{site.data.keyword.cloud_notm}} Sales](https://www.ibm.com/forms/mkt-mail-publiccloud){: external} to accept the applicable BAA. For more information about HIPAA definitions of covered entities and business associates, see the [US Department of Health & Human Services](https://www.hhs.gov/hipaa/for-professionals/covered-entities/index.html){: external} website.
{: important}

Accounts that enable the HIPAA Supported setting still have access to the full catalog of services. {{site.data.keyword.cloud_notm}} services typically offer multiple plans. The HIPAA Enabled label on a service can apply to all available plans or be limited to specific plans or configurations. You as the client are solely responsible for limiting PHI to HIPAA Enabled product plans and architecting in accordance with HIPAA and HITECH.

1. In the {{site.data.keyword.cloud_notm}} console, go to **Manage** > **Account**, and select **Account setting**.
1. Scroll to the HIPAA Supported option and toggle **On**.
1. Read the information about enabling this setting.

    You can't disable the setting after you enable it.
    {: important}

1. Select **Accept**, and click **Submit**.

    After you enable the HIPAA Supported setting, you can use the HIPAA Enabled filter to find products that are HIPAA enabled. In the {{site.data.keyword.cloud_notm}} catalog, expand the **Compliance** section and select **HIPAA Enabled**.
