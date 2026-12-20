---
title: 创建和访问您的Commerce帐户
description: 了解如何创建[!DNL Commerce]帐户、使用Adobe ID登录、链接您的图像ID、重置密码以及与受信任的用户共享帐户访问权限。
badgePaas: label="仅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# 创建并访问您的[!DNL Commerce]帐户

对于部署在云基础架构或内部部署的Adobe Commerce项目，[!DNL Commerce]帐户是您管理Adobe Commerce服务的中心访问点。 从帐户仪表板中，您可以查看订阅、管理[!DNL Commerce]服务API密钥、查看历史帐单信息并与组织中的其他用户协作。

访问[!DNL Commerce]帐户时涉及两个标识符：

- Adobe ID：用于登录到[!DNL Commerce]帐户的登录名。
- 图像ID： [!DNL Commerce]帐户及其权利的标识符。 它在创建帐户并关联到您的Adobe ID时生成。

本主题可帮助您：

- 创建[!DNL Commerce]帐户、登录并重置密码。
- 了解常见情况下[Adobe ID和图像ID方案](#adobe-id-and-mage-id-scenarios)。
- 了解[帐户所有权和许可证](#account-ownership-and-licenses)如何影响您的访问和支持权利，包括如何查找您的[!DNL Commerce]组织。
- 共享对您帐户的访问权限。

要[提交您的第一个支持案例](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)或在特定店面之外管理您的Adobe Commerce关系，请从创建或访问您的[!DNL Commerce]帐户开始。

在[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login)上访问您的[!DNL Commerce]帐户。 您可用的信息和服务取决于帐户所有权、权限和贵组织的权利。

例如，只有[许可证所有者](#account-ownership-and-licenses)才能生成将[!DNL Commerce]服务连接到SaaS数据空间所需的[!DNL Commerce]服务API密钥。 默认情况下，每个项目包含一个生产环境和两个测试数据空间。 共享用户无法代表许可证所有者生成密钥。 许可证所有者可以根据需要与开发团队共享密钥。

以下屏幕截图显示了帐户仪表板。

![您的[!DNL Commerce]帐户](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>[!DNL Commerce]帐户不再提供对当前记帐记录的访问权限。 [!UICONTROL Billing History]部分仅显示在Adobe将帐单移至单独系统之前创建的旧发票。 对于2024年12月之后开具的发票，请联系您的客户成功经理(CSM)。 这些发票不可从[!DNL Commerce]帐户页面获得。

您的[!DNL Commerce]帐户登录名不同于商店管理员登录名。 您通常对每个系统使用不同的凭据，对每个系统的访问是独立管理的。 若要使用Adobe ID登录应用商店管理员，请参阅&#x200B;[!DNL Commerce]*的* IMS集成指南中的[配置 [!DNL Commerce] 与Adobe ID的管理员集成](/help/getting-started/adobe-ims-config.md)。

## 创建[!DNL Commerce]帐户 {#create-a-commerce-account}

任何人都可以创建免费的[!DNL Commerce]帐户。 您使用的电子邮件地址只能与一个[!DNL Commerce]帐户关联。

>[!NOTE]
>
>使用Adobe ID创建和访问[!DNL Commerce]帐户。
>
>如果您是新的许可证所有者或2022年8月以来未登录的现有帐户所有者，则必须使用Adobe ID创建或登录，所用电子邮件地址必须与您的MAGE ID相同。 在授予[共享访问权限](#providing-shared-access-to-your-commerce-account)或生成[!DNL Commerce]服务API密钥之前，必须将Adobe ID链接到图像ID。 查看[登录到您的 [!DNL Commerce] 帐户](#sign-in-to-your-commerce-account)。

1. 转到[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login/)。

1. 单击&#x200B;**[!UICONTROL Sign in with Adobe ID]**。

1. 如果您没有Adobe ID，请单击&#x200B;**[!UICONTROL Create an account]**。 否则，请跳至最后一步。

   ![创建帐户链接](./assets/account-create-link.png){width="700"}

1. 完成注册表单。

   ![帐户信息](./assets/account-create.png){width="700"}

1. 单击&#x200B;**[!UICONTROL Create account]**。

1. 输入发送到您电子邮件地址的验证码。

   ![输入验证码](./assets/verification-code.png){width="700"}

1. 创建并验证Adobe ID后，返回[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login)。

   将生成图像ID并自动关联到您的Adobe ID。

>[!NOTE]
>
>创建帐户后，Adobe建议您为Adobe ID[&#128279;](https://helpx.adobe.com/cn/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html)设置两步验证。

## 登录到您的[!DNL Commerce]帐户 {#sign-in-to-your-commerce-account}

需要Adobe ID才能访问您的[!DNL Commerce]帐户。 如果您属于以下任一组，则必须使用与MAGEID相同的电子邮件地址来链接Adobe ID：
- **新许可证所有者**：您的Commerce许可证最近配置了MAGEID，并且您尚未将其链接到Adobe ID。
- **旧版帐户持有人**：您拥有旧版MAGEID帐户，并且自2022年8月以来未登录。

1. 转到[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login/)。

1. 单击&#x200B;**[!UICONTROL Sign in with Adobe ID]**。

   ![使用Adobe登录屏幕登录](./assets/sign-in-with-adobe.png){width="700"}

1. 输入您的电子邮件地址并单击&#x200B;**[!UICONTROL Continue]**。

1. 要完成登录，请按照提示操作。

   您的[!DNL Commerce]帐户信息板将打开。

## 重置密码

重置Adobe ID的密码。

1. 转到[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login/)。

1. 单击&#x200B;**[!UICONTROL Sign in with Adobe ID]**。

1. 单击&#x200B;**[!UICONTROL Get help signing in]**。

   ![获取登录帮助](./assets/sign-in-get-help.png){width="700"}

1. 单击&#x200B;**[!UICONTROL Reset your password]**。

   ![更改密码](./assets/change-password.png){width="700"}

1. 输入您的电子邮件地址。

1. 单击&#x200B;**[!UICONTROL Continue]**。

   要完成重置，请按照提示操作。

## Adobe ID和图像ID方案 {#adobe-id-and-mage-id-scenarios}

经典[!DNL Commerce]帐户（也称为Magento帐户）是包含您的图像ID及其授权的帐户。 您可以从[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login)管理该页面，并使用链接到该图像ID的Adobe ID登录。 它独立于您的云项目访问。

下表显示在每种情况下对您的Adobe ID ID和MAGE ID执行的操作，以及之后的预期。

| 方案 | 发生了什么 | 用Adobe ID做什么 | 如何处理MAGE ID / [!DNL Commerce]帐户 | 结果 |
| --- | --- | --- | --- | --- |
| 初次使用Adobe和[!DNL Commerce] | 无Adobe ID，无图像ID | 在登录到[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login)期间出现提示时，创建Adobe ID。 | 创建Adobe ID后，再次登录。 | 创建[!DNL Commerce]帐户，生成图像ID并将其链接到Adobe ID |
| 具有Adobe ID，但尚未提供图像ID | 仅使用其他Adobe产品，或者从未从[!DNL Commerce]帐户登录页面登录。 | 使用Adobe ID登录到[Adobe Commerce帐户](https://account.magento.com/customer/account/login)。 | 首次成功登录将创建[!DNL Commerce]帐户和图像ID | 会自动创建和链接图像ID |
| 旧映像ID为旧[!DNL Commerce]客户 | 具有历史图像ID，但不具有Adobe ID | 在<https://account.adobe.com>处使用与现有图像ID相同的电子邮件创建一个Adobe ID | 使用&#x200B;**[!UICONTROL Sign in with Adobe ID]**&#x200B;登录[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login) | 现有图像ID已链接到新的Adobe ID |
| 将帐户转移给新所有者或电子邮件地址 | 正确的路径取决于当前所有者和新所有者是否已具有Adobe ID和图像ID | 在[转移Adobe Commerce帐户](commerce-account-transfer.md)中标识您的转移类型。 某些传输路径使用临时电子邮件地址。 | 完成Adobe ID电子邮件更改后，新所有者会提交支持请求，以便支持团队可以更新帐户记录。 | 新所有者具有[!DNL Commerce]帐户。 云项目所有权不会更改。 |
| 仅使用云项目登录(accounts.magento.cloud) | 可以访问云项目，但无法访问经典[!DNL Commerce]帐户。 | 继续将Adobe ID用于云项目 | 如果需要商城/许可证，请使用同一Adobe ID登录[[!DNL Commerce] 帐户登录页面](https://account.magento.com/customer/account/login)。 | 已创建经典[!DNL Commerce]帐户和图像ID并将其链接到Adobe ID。 云项目访问权限保持独立。 要连接您的accounts.magento.cloud和Magento.com登录，请参阅[链接Magento.com和accounts.magento.cloud帐户登录](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins)。 |
| 具有新配置的MAGEID的新许可证所有者 | 已为您的电子邮件地址创建新的[!DNL Commerce]许可证和MAGEID，但您尚未登录或链接Adobe ID。 | 使用&#x200B;**[!UICONTROL Sign in with Adobe ID]**&#x200B;登录[Commerce帐户登录页面](https://account.magento.com)。 | 输入与许可证上的电子邮件地址相匹配的电子邮件地址，或在account.adobe.com上使用相同的电子邮件地址创建新的Adobe ID。 | 您的Adobe ID已链接到新配置的MAGEID，从而解锁您的[!DNL Commerce]帐户权利并允许您授予共享访问权限。 |

如果您需要[!DNL Commerce]权限，但未看到图像ID，请使用使用与这些权限关联的电子邮件地址的Adobe ID登录到[[!DNL Commerce] 帐户](https://account.magento.com/customer/account/login)。 如果仍不显示图像ID或授权，请联系支持或帐户所有者。

## 帐户所有权和许可证 {#account-ownership-and-licenses}

帐户所有权和您的[!DNL Commerce]许可证决定了您可以对帐户执行的操作以及支持权利是否可用。

帐户所有者（也称为许可证所有者）可管理经典Commerce帐户以及与许可证相关的业务责任。 帐户所有者可以授予共享访问权限。

[!DNL Commerce]组织是Adobe Experience League支持团队中与您的[!DNL Commerce]帐户和支持权利关联的实体。 在提交或管理[!DNL Commerce]支持案例时Select组织。

- 如果您不是帐户所有者，请[先创建您的 [!DNL Commerce] 帐户](#create-a-commerce-account)，然后要求帐户所有者授予您[共享访问权限](#providing-shared-access-to-your-commerce-account)，这将为您授予对该帐户的有限访问权限。
- 如果帐户所有者自2022年8月起未登录，则必须使用与其MAGE ID相同的电子邮件地址创建一个Adobe ID。 在授予共享访问权限之前，他们必须将Adobe ID关联到图像ID。 查看[登录到您的 [!DNL Commerce] 帐户](#sign-in-to-your-commerce-account)。
- 如果帐户所有者已离开公司，不再具有对该帐户的访问权限，或者您需要将该帐户转移到其他电子邮件地址，请使用[帐户转移流程](commerce-account-transfer.md)将所有权转移到新联系人或电子邮件地址。
- 如果在提交[支持案例](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)时找不到您的[!DNL Commerce]组织，请检查以下各项：
  - 确认您选择了正确的组织。
  - 确认您的帐户具有所需的支持权利。
  - 如果两者都正确，请联系支持或帐户所有者以调查您的帐户与组织之间的关联。
- 如果许可证已过期，则在续订许可证之前，支持权利不可用。
- 如果许可证是根据新合同重新预订的，或转让给其他组织，则新许可证所有者必须将其Adobe ID链接到与新许可证关联的MAGE ID，并再次授予共享访问权限。 来自上一图像ID的共享访问不会自动延续。

  如果重新预订还创建了一个新的[!DNL Commerce]组织，则用户必须在新组织下提交支持案例，因为之前的组织不再接受新案例。

## 共享你的[!DNL Commerce]帐户的访问权限 {#providing-shared-access-to-your-commerce-account}

帐户所有者可以将共享访问权限授予受信任的员工和服务提供商，以处理与支持和帐户相关的功能，包括打开和跟踪支持案例。 共享访问提供对您的[!DNL Commerce]帐户的有限访问。 它不会转移所有权或授予Cloud Console项目访问权限。

- 如果您不是帐户所有者，请在请求帐户所有者授予共享访问权限之前[创建您的 [!DNL Commerce] 帐户](#create-a-commerce-account)。

- 如果帐户所有者已离开公司或不再具有对该帐户的访问权限，请使用[帐户转移流程](commerce-account-transfer.md)将所有权移至新联系人。 帐户所有者配置共享访问。 支持人员不对其进行配置。

>[!NOTE]
>
>共享用户不能向其他用户授予或转移共享访问权限。

有关详细步骤，请参阅[共享 [!DNL Commerce] 帐户](/help/getting-started/commerce-account-share.md)。

>[!MORELIKETHIS]
>
>- [共享 [!DNL Commerce] 帐户](commerce-account-share.md) — 向受信任的用户授予有限访问权限
>- [转移Adobe Commerce帐户](commerce-account-transfer.md) — 将所有权转移到新联系人或电子邮件地址
>- [保护您的 [!DNL Commerce] 帐户](commerce-account-secure.md) — 启用双重身份验证
>- 适用于Adobe Commerce的[Experience League支持用户指南](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) — 提交和管理支持案例
