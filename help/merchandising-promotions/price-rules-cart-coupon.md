---
title: 优惠券代码
description: 了解如何将优惠券代码与购物车价格规则结合使用，以在满足一组条件时应用折扣。
exl-id: 4f2e6203-0de2-44eb-a5f7-edd7b5f714d1
feature: Merchandising, Price Rules, Shopping Cart
TQID: 'https://experienceleague.adobe.com/axmELQfcYT3VH7GBKMh-Z3xdN1v6eROpIp9FDYb6zBg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fe1b5eaa3b540d86c6657616eaa7d16accb9116e
workflow-type: tm+mt
source-wordcount: '2736'
ht-degree: 0%
---
# 优惠券代码

优惠券代码与[购物车价格规则](price-rules-cart.md)一起使用，以便在满足一组条件时应用折扣。 例如，可以为特定客户组或购买超过一定金额的客户创建优惠券代码。 若要将优惠券应用于购买，客户可以在购物车中输入优惠券代码，也可以在&#x200B;_实体店_&#x200B;的收银机中输入该优惠券。 以下是一些可在商店中使用优惠券的方法：

- 通过电子邮件向客户发送优惠券
- 生成打印的优惠券
- 为移动用户创建店内优惠券

优惠券代码可以通过电子邮件发送，或包含在新闻稿、目录和广告中。 优惠券代码的列表可以导出并发送到商业打印机。 你还可以使用快速响应代码创建店内优惠券，购物者可以用智能手机扫描这些优惠券。 二维码可链接到您网站上的一个页面，其中包含有关促销活动的更多信息。

从Commerce 2.4.7开始，购物者可以向购物车应用多个优惠券。 商家还可以使用购物辅助申请多张优惠券。

>[!NOTE]
>
>具有相同优先级的购物车价格规则不会产生合并折扣。 根据数据库中的购物车价格规则ID，每个规则（优惠券）逐个应用于匹配产品。 为了控制应用折扣的顺序，Adobe建议为每个添加的购物车价格规则设置不同的优先级。

## 配置优惠券代码

>[!BEGINSHADEBOX]

默认情况下，Commerce支持两种创建优惠券代码的方法：

1. 创建单个特定优惠券代码
1. 正在生成多个&#x200B;_随机_&#x200B;优惠券代码

如果您已有要导入并与购物车价格规则关联的优惠券代码列表，则应考虑使用[Commerce Marketplace](https://marketplace.magento.com/)中的扩展。

>[!ENDSHADEBOX]

自动生成的优惠券代码的长度和格式由配置控制。 字符可以设置为所有数字、所有字母或组合。 您可以按设置的间隔插入短划线以方便阅读，还可以添加前缀和后缀以将代码与特定活动或计划关联。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。

1. 在左侧面板中，展开&#x200B;**[!UICONTROL Customers]**&#x200B;并选择&#x200B;**[!UICONTROL Promotions]**。

   ![客户配置 — 自动生成的特定优惠券代码](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. 展开&#x200B;**[!UICONTROL Auto Generated Specific Coupon Codes]**&#x200B;部分。

   ![客户配置 — 自动生成的特定优惠券代码](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. 输入&#x200B;**[!UICONTROL Code Length]**，包括前缀、后缀和分隔符。

1. 将&#x200B;**[!UICONTROL Code Format]**&#x200B;设置为以下项之一：

   - `Alphanumeric`
   - `Alphabetical`
   - `Numeric`

1. 对于&#x200B;**[!UICONTROL Code Prefix]**，输入要出现在所有优惠券代码开头的值。

1. 对于&#x200B;**[!UICONTROL Code Suffix]**，输入要显示在所有优惠券代码末尾的值。

1. 对于&#x200B;**[!UICONTROL Dash Every X Characters]**，输入每个短划线之间的字符数。

   即使数字相同，具有不同短划线图案的优惠券代码也被视为不同的代码。

1. 完成后，单击&#x200B;**[!UICONTROL Save Config]**。

## 创建优惠券

>[!NOTE]
>
>[!BADGE 仅限PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}在创建优惠券之前，请使用`bin/magento cron:run`命令验证cron是否正在运行。 有关详细信息，请参阅&#x200B;_配置指南_&#x200B;中的从命令行[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#run-cron-from-the-command-line)运行cron 。

### 方法1：创建特定优惠券

1. 按照说明创建[购物车价格规则](price-rules-cart.md)。

1. 在&#x200B;**[!UICONTROL Rule Information]**&#x200B;部分中，将&#x200B;**[!UICONTROL Coupon]**&#x200B;设置为`Specific Coupon`。

1. 输入要用于促销的&#x200B;**[!UICONTROL Coupon Code]**。

   代码的格式（数字、字母数字或字母顺序）由[配置](#configure-coupon-codes)决定。

1. 要限制优惠券的使用次数，请执行以下操作：

   - 输入&#x200B;**[!UICONTROL Uses per Coupon]**&#x200B;的数字。
   - 输入&#x200B;**[!UICONTROL Uses per Customer]**&#x200B;的数字。

   对于无限制使用，请将这些字段留空。

   ![购物车价格规则 — 优惠券信息](./assets/coupon-info.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >如果多个客户同时使用同一优惠券，则由于优惠券处理延迟，可能会超出设置的使用量限制。

1. 要使优惠券在某个时间段内有效，请执行以下操作：

   - ![Magento Open Source](../assets/open-source.svg)（仅限Magento Open Source）完成&#x200B;**从**&#x200B;和&#x200B;**到**&#x200B;的日期。 要选择日期，请单击每个字段旁边的&#x200B;**日历** （![日历图标](../assets/icon-calendar.png)）图标。 如果将日期范围留空，则该规则不会过期。

   - ![Adobe Commerce](../assets/adobe-logo.svg)（仅限Adobe Commerce）执行以下操作之一：

     **选项1：**&#x200B;计划新的更新

     - 单击页面右上角的&#x200B;**[!UICONTROL Schedule New Update]**。

       ![计划更新](./assets/coupon-schedule-new-update.png){width="600" zoomable="yes"}

     - 输入&#x200B;**[!UICONTROL Update Name]**&#x200B;和&#x200B;**[!UICONTROL Description]**。

     - 从日历（ ![日历图标](../assets/icon-calendar.png) ）中选择&#x200B;**开始日期**&#x200B;和&#x200B;**[!UICONTROL End Date]**。 如果将日期范围留空，则该规则不会过期。

     - 完成后，单击&#x200B;**[!UICONTROL Save]**。

       ![购物车价格规则 — 计划的更改](./assets/coupon-scheduled-change.png){width="600" zoomable="yes"}

     **选项2：**&#x200B;分配给现有更新：

     - Select **[!UICONTROL Assign to Another Update]**。

     - 在列表中查找更新，然后单击&#x200B;**[!UICONTROL Select]**。

1. 根据需要完成[购物车价格规则](price-rules-cart.md)。

### 方法2：生成优惠券批次

生成折扣券是一个异步操作，它将在后台执行，这样您就可以继续在Admin中工作而不需要等待操作完成。 任务完成后，系统将显示一条消息。

1. 按照说明创建[购物车价格规则](price-rules-cart.md)。

1. 在&#x200B;**[!UICONTROL Coupon Code]**&#x200B;下，选中&#x200B;**[!UICONTROL Use Auto Generation]**&#x200B;复选框。

1. 要限制每位客户可使用优惠券的次数，请输入&#x200B;**[!UICONTROL Uses per Customer]**&#x200B;的数量。

   ![购物车价格规则 — 生成自动编号的优惠券](./assets/coupon-auto.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >如果多个客户同时使用同一优惠券，则由于优惠券处理延迟，可能会超出设置的使用量限制。

1. 向下滚动并展开![扩展选择器](../assets/icon-display-expand.png) **[!UICONTROL Manage Coupon Codes]**&#x200B;部分，然后执行以下操作：

   ![购物车价格规则 — 管理优惠券代码](./assets/manage-coupon-codes.png){width="600" zoomable="yes"}

   - 对于&#x200B;**[!UICONTROL Coupons Qty]**，请输入要生成的优惠券数量。

   - 输入&#x200B;**[!UICONTROL Code Length]**，不包括前缀、后缀或分隔符。

   - 将&#x200B;**[!UICONTROL Code Format]**&#x200B;设置为以下项之一：

     - `Alphanumeric`
     - `Alphabetical`
     - `Numeric`

   - （可选）输入要添加到代码开头的&#x200B;**[!UICONTROL Code Prefix]**。

   - （可选）输入要添加到代码结尾的&#x200B;**[!UICONTROL Code Suffix]**。

   - （可选）对于&#x200B;**[!UICONTROL Dash Every X Characters]**，输入每个短划线之间的字符数。 例如，如果代码长度为12个字符，并且每四个字符有一个短划线，则它看起来像`xxxx-xxxx-xxxx`。 短划线使代码更易于阅读和输入。

1. 完成后，单击&#x200B;**[!UICONTROL Generate]**。

   系统显示`Message is added to queue, wait to get your coupons soon`。

   cron作业完成后，将显示生成的代码列表。

   | 字段 | 描述 |
   |-------------|-------------|
   | [!UICONTROL Coupon Code] | 已创建且可用于接收特殊条件的唯一优惠券代码。 |
   | [!UICONTROL Created] | 创建优惠券代码的日期。 |
   | [!UICONTROL Used] | 指示是否使用了优惠券。 |
   | [!UICONTROL Times Used] | 指示使用优惠券代码的次数。 |

   {style="table-layout:auto"}

通过选择文件格式并单击&#x200B;**[!UICONTROL Export]**，可以将优惠券代码导出为CSV或Excel XML文件。

要删除优惠券代码，请从列表中选择一个或多个代码。 从&#x200B;**[!UICONTROL Actions]**&#x200B;选择器中Select `Delete`，然后单击&#x200B;**[!UICONTROL Submit]**。

### 方法3：自定义优惠券代码

仅[!BADGE SaaS]{type=Positive url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer项目（Adobe管理的SaaS基础架构）。"}

创建[购物车价格规则](price-rules-cart.md)后，您可以手动将自定义优惠券代码添加到该规则中。

1. 在&#x200B;_管理员_&#x200B;侧边栏中，转到&#x200B;**[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**，然后选择要将自定义优惠券代码添加到的规则。

1. 展开&#x200B;**[!UICONTROL Manage Coupon Codes]**&#x200B;部分，然后单击&#x200B;**[!UICONTROL Add Custom Coupon]**。

   网格包含一列&#x200B;**[!UICONTROL Expiration]**，该列以存储的时区显示每个优惠券的过期日期。 您可以按此列筛选和排序网格。

   ![自定义优惠券代码](./assets/custom-coupon-codes.png){width="600" zoomable="yes"}

1. 在&#x200B;**[!UICONTROL Add Custom Coupon]**&#x200B;对话框中，输入要用于购物车价格规则的优惠券代码。

1. （可选）如果为规则启用了&#x200B;**[!UICONTROL Use individual coupon expiration dates]**，请使用&#x200B;_日历_ （![日历图标](../assets/icon-calendar.png)）为优惠券选择&#x200B;**[!UICONTROL Expiration Date]**。 日期和时间以商店所在时区为准。 对于没有自身到期日期的优惠券，将该字段留空。

1. 单击&#x200B;**[!UICONTROL Save]**。

   ![添加优惠券代码](./assets/add-custom-coupon.png){width="600" zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL Save]**&#x200B;以更新购物车价格规则。

要删除自定义优惠券代码，请在网格中选择要删除的代码，然后从&#x200B;**[!UICONTROL Actions]**&#x200B;选择器中选择&#x200B;**[!UICONTROL Delete]**。

要编辑自定义优惠券代码、更改其过期日期或查看使用情况详细信息，请单击&#x200B;**[!UICONTROL Actions]**&#x200B;列中的&#x200B;**[!UICONTROL Edit]**。

<InlineAlert variant="info" slots="text"/>

无法编辑或删除属于购物车价格规则的主优惠券代码。

![编辑优惠券代码](./assets/edit-coupon-code.png){width="600" zoomable="yes"}

当您导出优惠券代码时，该文件包含一个`Expiration (UTC)`列，其中每个优惠券的过期日期均为UTC时区。

#### 优惠券到期日期

默认情况下，购物车价格规则的所有优惠券代码将在规则的&#x200B;**[!UICONTROL To]**&#x200B;日期过期。 要在不同时间结束单个自定义优惠券代码（例如，在社交媒体代码之前结束的电子邮件促销活动代码），请在[规则设置](price-rules-cart-create.md#step-1-add-a-rule)中打开&#x200B;**[!UICONTROL Use individual coupon expiration dates]**。 此选项适用于将&#x200B;**[!UICONTROL Coupon]**&#x200B;设置为`Specific Coupon`且已关闭&#x200B;**[!UICONTROL Use Auto Generation]**&#x200B;的规则。

![使用单个优惠券过期日期](./assets/price-rule-cart-coupon-settings-ee.png){width="600" zoomable="yes"}

打开该选项时：

- 每个自定义优惠券代码都会在其自身的到期日期或规则的&#x200B;**[!UICONTROL To]**&#x200B;日期（以先到者为准）停止工作。 晚于规则的&#x200B;**[!UICONTROL To]**&#x200B;日期的到期日期不起作用。
- 没有过期日期的优惠券代码遵循规则的&#x200B;**[!UICONTROL From]**&#x200B;和&#x200B;**[!UICONTROL To]**&#x200B;日期。
- 无法保存过去的过期日期。
- 规则的主优惠券代码没有自己的到期日期。

禁用该选项后，将会存储但不会强制实施优惠券过期日期，并且所有优惠券代码都将遵循该规则的日期。

#### 批量导入自定义优惠券代码

如果您有预定义优惠券代码的列表，则可以从CSV文件将它们附加到购物车价格规则，而不是单独添加每个代码。 CSV文件可以由一列带优惠券代码的内容组成，也可以包含每个代码的可选到期日期。

1. 在&#x200B;_管理员_&#x200B;侧边栏中，转到&#x200B;**[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**，然后选择要将自定义优惠券代码导入到的规则。

1. 展开&#x200B;**[!UICONTROL Manage Coupon Codes]**&#x200B;部分，然后单击&#x200B;**[!UICONTROL Import]**。

   >[!NOTE]
   >
   >**[!UICONTROL Import]**&#x200B;按钮在已保存的购物车价格规则上可用，其中&#x200B;**[!UICONTROL Coupon]**&#x200B;设置为`Specific Coupon`且&#x200B;**[!UICONTROL Use Auto Generation]**&#x200B;已关闭。

1. 在&#x200B;**[!UICONTROL Import Coupons]**&#x200B;对话框中，单击&#x200B;**[!UICONTROL Choose File]**&#x200B;并选择包含要导入的优惠券代码的CSV文件。

   CSV文件必须满足以下要求：

   | 要求 | 值 |
   |-------------|-------|
   | 每个文件的最大代码数 | 1,000 |
   | 最大文件大小 | 512 KB |
   | 最大代码长度 | 每个代码255个字符 |
   | 重复代码 | 不允许在同一文件内 |

   {style="table-layout:auto"}

   要设置过期日期，请添加包含`code`列和`expiration_date`列的标题行。 多列文件必须包含标题行。 忽略其他列。

   | 列 | 描述 |
   |--------|-------------|
   | `code` | 必需。 优惠券代码。 |
   | `expiration_date` | 可选。 过期日期(UTC)，采用`YYYY-MM-DD`或`YYYY-MM-DD HH:MM:SS`格式。 没有时间的日期将在当天(`23:59:59` UTC)结束时过期。 对于没有自身到期日期的优惠券，将值保留为空。 |

   {style="table-layout:auto"}

   示例：

   ```csv
   code,expiration_date
   NEWSLETTER10,2027-04-15
   INFLUENCER10,2027-04-30 18:00:00
   VIP10,
   ```

   >[!NOTE]
   >
   >仅当为规则启用了&#x200B;**[!UICONTROL Use individual coupon expiration dates]**&#x200B;时才强制实施过期日期。 禁用该选项后，将导入日期但不强制执行，并且导入结果将显示一条通知。
   >
   >日期在过去的行不会被导入，并报告为无效。 日期格式无效的行也不会导入。 已存在的代码将被跳过，并且不会更新其到期日期。

   选择文件后，对话框显示一个&#x200B;**[!UICONTROL Preview]**，其中显示了准备导入的代码数以及来自文件的第一个代码的示例。

   ![导入优惠券对话框](./assets/import-custom-coupons.png){width="600" zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL Import]**。 该对话框显示一个摘要，其中包含已排队等候导入的代码数以及已跳过的现有代码列表。

   ![导入优惠券结果](./assets/import-coupons-result.png){width="600" zoomable="yes"}

要监视导入的进度和详细结果，请单击&#x200B;**[!UICONTROL View progress in Bulk Actions Log]**，或转到&#x200B;**[!UICONTROL System]** > _[!UICONTROL Action Log]_>**[!UICONTROL Bulk Actions]**。 每个导入都在&#x200B;**[!UICONTROL Bulk Actions]**&#x200B;中显示为一个条目，并选择一个条目。

## 优惠券报告

_优惠券_&#x200B;报告汇总了特定日期范围内使用的每个优惠券的数据。 由于优惠券是从购物车中应用的，因此报告包含来自所有兑换的优惠券的数据，而不考虑[订单状态](../stores-purchase/order-status.md)。 因此，报告可能包括预计总数和实际总数。 可以针对特定的商店视图、时段、订单状态和购物车价格规则对报表进行过滤。

在以下示例中，两个客户使用了优惠券代码“H20”。 其中一个订单已开票，但另一个订单仍为&#x200B;_挂起_。 “预计销售小计”、“销售折扣”和“销售合计”列显示两个订单的合计金额，但“小计”、“折扣”和“合计”列中只显示实际开票订单。 报表中的每一行表示一个优惠券促销活动。

![优惠券报告](./assets/reports-coupons.png){width="600" zoomable="yes"}

### 运行报告

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Reports]** > _[!UICONTROL Sales]_>**[!UICONTROL Coupons]**。

1. 如果您有多个存储视图，请在左上角设置&#x200B;**[!DNL Store View]**&#x200B;以建立报告的范围。

1. 要刷新当天的销售数据[统计信息](../getting-started/sales-reports.md#refresh-statistics)，请单击工作区顶部的&#x200B;_上次更新时间_&#x200B;消息。

   接下来，单击选中&#x200B;**[!UICONTROL Coupons]**&#x200B;复选框，然后单击&#x200B;**[!UICONTROL Refresh]**。

   ![优惠券报告 — 刷新统计数据](./assets/reports-coupons-refresh-statistics.png){width="600" zoomable="yes"}

1. 要筛选数据，请执行以下操作：

   ![优惠券报告 — 筛选器](./assets/reports-coupons-filters.png){width="600" zoomable="yes"}

   - 将&#x200B;**[!UICONTROL Date Used]**&#x200B;设置为以下项之一：

     - `Order Created`
     - `Order Updated`

     _已更新订单_&#x200B;报告是实时创建的，不需要刷新。

   - 要定义报告涵盖的时间段，请将&#x200B;**[!UICONTROL Period]**&#x200B;设置为以下项之一：

     - `Day`
     - `Month`
     - `Year`

   - 要定义报告的日期范围，请以M/D/YY格式输入&#x200B;**自**&#x200B;至&#x200B;**至**&#x200B;日期。

   - 要打印特定[订单状态](../stores-purchase/order-status.md)的报告，请将&#x200B;**[!UICONTROL Order Status]**&#x200B;设置为`Specified`并从列表中选择订单状态。

   - 若要忽略报表中无数据的行，请将&#x200B;**[!UICONTROL Empty Rows]**&#x200B;设置为`No`。

   - 要定义报表中包含的优惠券活动，请执行下列操作之一：

     - 要包含所有价格规则中的所有优惠券活动，请将&#x200B;**[!UICONTROL Cart Price Rule]**&#x200B;设置为`Any`。
     - 要仅包括与特定价格规则相关的活动，请将&#x200B;**[!UICONTROL Cart Price Rule]**&#x200B;设置为`Specified`并在列表中选择购物车价格规则。

1. 准备运行报告时，单击&#x200B;**[!UICONTROL Show Report]**。

   报告将显示在页面底部。

### 筛选器选项

| 字段 | 描述 |
|--- |--- |
| [!UICONTROL Date Used] | 标识用作报表基础的日期字段。 选项：<br/>**[!UICONTROL Order Created]**：根据客户下达订单的日期生成报表。 要确保包含最新数据，请单击消息中的链接以刷新统计信息。<br/>**[!UICONTROL Order Updated]**：根据上次更新订单的日期生成报告。 此报表使用实时数据，不需要刷新统计数据。 |
| [!UICONTROL Period] | 确定用于报表的日期范围类型。 选项： `Day` / `Month` / `Year` |
| [!UICONTROL From] | 指示报表中包含的订单数据范围内的第一个日期。 |
| [!UICONTROL To] | 指示报表中包含的订单数据范围中的最后日期。 |
| [!UICONTROL Order Status] | 按订单状态筛选报表。 可以为所有订单生成报表，也可以将报表限制为特定订单状态。 选项： <br/>**[!UICONTROL Any]**：包含所有订单，不考虑状态。<br/>**[!UICONTROL Specified]**：仅包含具有指定状态的订单。 报表中不包括已取消的订单。 |
| [!UICONTROL Empty Rows] | 确定报表是否包含可能检索到的任何空数据行。 选项： `Yes` / `No` |
| [!UICONTROL Cart Price Rules] | 确定报表中包含哪些优惠券促销活动。 选项： <br/>**[!UICONTROL Any]**：包含在指定日期范围内使用的任何优惠券促销的订单信息。<br/>**[!UICONTROL Specified]**：仅包含在指定日期范围内选定优惠券促销的订单信息。 |

{style="table-layout:auto"}

### 报表列

| 列 | 描述 |
|--- |--- |
| [!UICONTROL Interval] | 指示要包含在报表中的优惠券使用日期范围。 间隔可以是特定的日、月、年或日期范围。 间隔日期的格式与以下示例中的格式相同，取决于&#x200B;**[!UICONTROL Period]**&#x200B;设置中设置的值： <br/>`Day`： 6/21/19<br/>`Month`： 6/2019<br/>`Year`： 2019 |
| [!UICONTROL Coupon Code] | 客户在购物车中输入的折扣代码以获取折扣。 |
| [!UICONTROL Price Rule] | 与优惠券关联的价格规则的名称。 |
| [!UICONTROL Uses] | 在为报表指定的日期范围内使用优惠券的次数。 |
| [!UICONTROL Sales Subtotal] | 与优惠券一起下达的所有订单中的预计小计。 <br/>销售小计表示所有合格订单的汇总小计，并包括`Pending`尚未开票的销售订单。 |
| [!UICONTROL Sales Discount] | 与优惠券一起下达的所有订单的预计折扣金额。 <br/>折扣表示所有合格订单的合计折扣金额，包括`Pending`个尚未开票的销售订单。 |
| [!UICONTROL Sales Total] | 与优惠券一起下达的所有订单的预计总计。 销售总额包括任何运费和手续费，减去折扣金额。 <br/>销售总额表示所有合格订单的总金额，包括`Pending`个尚未开票的销售订单。 该值包括“小计”加运费和包装费，减去“折扣”加税。<br/> 计算者：`((Subtotal + Shipping & Handling) - Discount) + Tax` |
| [!UICONTROL Subtotal] | 所有使用优惠券的已开票订单的汇总小计。 |
| [!UICONTROL Discount] | 所有使用优惠券的已开票订单的总折扣。 |
| [!UICONTROL Total] | 使用优惠券的所有已开票订单的汇总订单合计。 |

{style="table-layout:auto"}
