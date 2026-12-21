---
title: 类别属性
description: 在目录中创建和管理类别属性。
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---

# 类别属性

>[!NOTE]
>
>此功能适用于云端上的&#x200B;**Adobe Commerce或通过[[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/zh-hans/docs/commerce/aco-optimizer-connector/overview)与Adobe Commerce Optimizer集成的内部部署**。

类别属性是用于描述目录中的类别的附加字段。 例如，您可以为类别子标题或摘要添加字段。 存储配置定义在配置类别时可用的属性。

您可以将类别属性定义为以下类型之一：

* `Text Field` — 用于输入文本的单行字段，如字幕。
* `Text Area` — 用于输入较长文本（如摘要）的多行字段。
* `Yes/No` — 具有预定义`Yes`和`No`值的选择
* `Date` — 用于选择或输入日期的字段，指示事件发生时间。

## 管理类别属性

_[!UICONTROL Category Attributes]_&#x200B;页面显示可用于类别的属性。

![类别属性网格](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

网格包含以下信息：

| 列 | 描述 |
|--- |--- |
| [!UICONTROL ID] | 分配给属性的唯一标识符。 |
| [!UICONTROL Attribute Code] | 用于标识属性的内部名称。 |
| [!UICONTROL Default Label] | 标识属性的标签。 |
| [!UICONTROL Data Type] | 属性包含的信息类型。 |

{style="table-layout:auto"}

使用[筛选器控件](../getting-started/admin-grid-controls.md)在网格中查找类别属性。 使用&#x200B;_[!UICONTROL Action]_&#x200B;列中的&#x200B;**[!UICONTROL Select]**&#x200B;菜单管理属性。

## 创建类别属性

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**。

1. 单击右上角的&#x200B;**[!UICONTROL Add New Attribute]**。

   ![类别属性属性](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. 对于&#x200B;**[!UICONTROL Default Label]**，请输入标识该属性的标签。

1. 输入唯一的&#x200B;**[!UICONTROL Attribute Code]**。

   属性代码必须使用小写字母和数字，并允许使用下划线。 代码必须以字母开头，并且不能包含空格。

1. 将&#x200B;**[!UICONTROL Data Type]**&#x200B;设置为属性包含的信息类型。

   | 数据类型 | 描述 |
   |--- |--- |
   | [!UICONTROL Text Field] | 用于输入文本的单行字段。 |
   | [!UICONTROL Text Area] | 用于输入较长文本的多行字段。 |
   | [!UICONTROL Yes/No] | 具有预定义`Yes`和`No`值的选择。 |
   | [!UICONTROL Date] | 用于选择或输入日期的字段。 |

   {style="table-layout:auto"}

1. 单击&#x200B;**[!UICONTROL Save]**。
