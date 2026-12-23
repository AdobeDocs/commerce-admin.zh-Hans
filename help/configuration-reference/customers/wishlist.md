---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: 查看Commerce管理员的[!UICONTROL Customers] &gt； [!UICONTROL Wish List]页面上的配置设置。
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '293'
ht-degree: 4%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>愿望清单允许注册客户创建他们将来要购买的产品系列。 可以在客户之间共享愿望清单。

## [!UICONTROL General Options]

![常规选项](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 字段 | [作用域](../../getting-started/websites-stores-views.md#scope-settings) | 描述 |
|--- |--- |--- |
| [!UICONTROL Enabled] | 商店视图 | 为您的商店激活愿望清单模块。 选项： `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | 商店视图 | 在侧栏中指定希望列表的可见性。 <br/>选项： `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | 网站 | ![Adobe Commerce](../../assets/adobe-logo.svg)（仅限Adobe Commerce as a Cloud Service）确定购物者是否可以将缺货产品添加到愿望清单。 此设置仅影响愿望清单行为。 它不会更改目录可见性或产品销售性。 选项： `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | 商店视图 | ![Adobe Commerce](../../assets/adobe-logo.svg)（仅限Adobe Commerce）当设置为`Yes`时，允许客户创建和维护多个愿望清单。 选项： `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | 商店视图 | ![Adobe Commerce](../../assets/adobe-logo.svg)（仅限Adobe Commerce）如果启用了多个愿望清单，将确定客户可以与其帐户关联的最大愿望清单数量。 |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![共享选项](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 字段 | [作用域](../../getting-started/websites-stores-views.md#scope-settings) | 描述 |
|--- |--- |--- |
| [!UICONTROL Email Sender] | 商店视图 | 确定在共享愿望清单时作为所发送邮件的发件人显示的商店联系人。 默认联系人：`General Contact` |
| [!UICONTROL Email Template] | 商店视图 | 确定在共享愿望清单时用于发送消息的电子邮件模板。 默认模板： `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | 商店视图 | 确定一个批次可以发送的最大电子邮件数量。 设置最大限制有助于减轻服务器的负载。 允许的最大数量为10,000。 默认值： `10` |
| [!UICONTROL Email Text Length Limit] | 商店视图 | 确定消息中可包含的最大字符数。 允许的最大数量为10,000。 默认值： `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![我的愿望清单链接](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 字段 | [作用域](../../getting-started/websites-stores-views.md#scope-settings) | 描述 |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | 网站 | 在客户帐户仪表板中配置希望列表摘要的显示。 选项： `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
