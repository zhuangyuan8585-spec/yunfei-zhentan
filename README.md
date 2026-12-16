# 运费侦探 · Yunfei shipping invoice checker

[中文 Excel 公式表](https://yunfei-zhentan.huedbrine10.chatgpt.site/excel?via=github) · [Free Excel workbook](https://yunfei-zhentan.huedbrine10.chatgpt.site/en/excel?via=github) · [版本与定价](https://yunfei-zhentan.huedbrine10.chatgpt.site/pro?via=github#plans) · [Compare reports & pricing](https://yunfei-zhentan.huedbrine10.chatgpt.site/en/pro?via=github#plans)

[中文免费对账](https://yunfei-zhentan.huedbrine10.chatgpt.site/?lang=zh&via=github) · [Try in English](https://yunfei-zhentan.huedbrine10.chatgpt.site/en?via=github) · [离线版 / Free offline ZIP](https://yunfei-zhentan.huedbrine10.chatgpt.site/yunfei-free.zip) · [English guide](#english-guide)

同一票运费扣了两次，第二笔后来退了吗？用运单号合并多期账单，逐笔核实扣款、补扣和退款。**可以免费核对自己的 Excel 并查看全部结果。账单在本机处理，无需注册。**

**1.2.0** 增加按箱规批量算运费，可把估算结果直接用作订单表。支持中文和英文，可直接从 Excel 粘贴带表头的数据。小数点、小数逗号和日期顺序可单独指定。不同币种分开计算，不做换汇。

## 没有预估运费？先按价卡计算

[批量复算，含 4 票示例](https://yunfei-zhentan.huedbrine10.chatgpt.site/?lang=zh&via=github&show=rates) · [单票体积重计算器](https://yunfei-zhentan.huedbrine10.chatgpt.site/weight?via=github) · [GitHub 发行版](https://github.com/zhuangyuan8585-spec/yunfei-zhentan/releases)

每票一件，保留运单号、长宽高和实重。按同一线路、币种和价卡分批，每批最多 20,000 票。支持厘米和公斤、英寸和磅。可下载生成的 Excel 订单表，在本机保存价卡。多件合并、分段变价、最低消费、百分比附加费、折扣和税费请按合同另算。

**一票 4 公斤的包裹为什么补扣 16.80 元？** 外箱 40 × 30 × 20 厘米，示例体积系数 5000，体积重 4.8 公斤。假设首重 0.5 公斤收 13.70 元，每续 0.5 公斤收 8.40 元，进位到 5 公斤后比仅按实重多两档。把体积系数改为 6000，差额就要另找原因。

## 先看一笔跨月退款

[打开两扣一退的虚构样例](https://yunfei-zhentan.huedbrine10.chatgpt.site/?via=github&lang=zh&show=sample&case=10286)。10 月扣了两笔 86 元，11 月退了 86 元，净扣 86 元。核对时，先看同一票的完整流水，再决定是否向物流商询问。

| 虚构运单 | 账单明细 | 下一步 |
| --- | --- | --- |
| YT-10283 | 两期各扣 86 元 | 比较流水号、导出区间和后续冲销 |
| YT-10284 | 扣 80 元，应退 30 元，已退 10 元 | 核实剩余 20 元是否分批到账 |
| YT-10285 | 首扣 72.50 元，补扣 16.80 元 | [按示例价卡复算体积重与补扣](https://yunfei-zhentan.huedbrine10.chatgpt.site/weight?via=github) |

## 如何核对自己的账单

1. 在线打开工具，或下载 ZIP 并完整解压，用近期的 Chrome、Edge 或 Safari 打开其中的 HTML 文件。想先试用可以点 **用示例体验**。
2. **订单表** 每票保留一行，填运单号、退款前的预估运费、币种和可选的应退金额。长单号及前导零请用文本保存。
3. **物流账单** 放入同一物流商的一份或多份账单，每笔扣款、补扣或退款占一行。保留交易日期、费用类型和流水号，避免重复导入重叠区间。
4. 点 **核对列名** 检查表头、金额格式、日期顺序、币种和扣款方向，再点 **开始对账**。差额是待核实线索，实际费用以合同和原始凭证为准。

[下载 Excel 样表](https://yunfei-zhentan.huedbrine10.chatgpt.site/templates?via=github) · [操作演示](https://yunfei-zhentan.huedbrine10.chatgpt.site/guide?via=github) · [匿名反馈](https://yunfei-zhentan.huedbrine10.chatgpt.site/?lang=zh&via=github&show=survey)

## English guide

[Estimate up to 20,000 parcels at a time](https://yunfei-zhentan.huedbrine10.chatgpt.site/en?via=github&show=rates) · [Dimensional weight calculator](https://yunfei-zhentan.huedbrine10.chatgpt.site/en/weight?via=github) · [GitHub releases](https://github.com/zhuangyuan8585-spec/yunfei-zhentan/releases)

**No estimated costs?** In v1.2.0, paste or import parcel dimensions and weights in cm/kg or in/lb. Use one lane, currency and rate card per batch. Choose the divisor, base fee, weight step and rounding rule from your contract. Download the generated orders or use them directly in the invoice checker. Saved JSON rate cards contain your prices and no parcel rows. Keep them private.

Use single-piece shipments with equal increments. Calculate multi-piece rates, minimums, varying tiers, discounts, taxes and percentage charges separately.

**Was the second charge reversed?** Two charges of CNY 86 in October and one credit of CNY 86 in November leave a net charge of CNY 86. Review the transaction history before disputing a charge.

[Open the English app](https://yunfei-zhentan.huedbrine10.chatgpt.site/en?via=github) · [Walkthrough and sample spreadsheets](https://yunfei-zhentan.huedbrine10.chatgpt.site/en/guide?via=github) · [Download the free offline app](https://yunfei-zhentan.huedbrine10.chatgpt.site/yunfei-free.zip)

1. Open the web app or extract the ZIP and open the HTML file in a recent desktop browser. Choose English. No account or installation is needed.
2. Load or paste an order sheet with one row per shipment. Keep tracking IDs as text. Include the expected cost before refunds, the currency and any expected refund.
3. Add one or more statements from the same carrier. Keep every charge, adjustment and credit on a separate row. Include the date, reference and fee type when available.
4. Check column assignments, debit signs, decimal separators and date order. Review each currency separately. No exchange rates are applied. Verify flagged entries against the original statements and your contract.

## 文件与版本 / Files and editions

- 支持未加密的 XLSX、CSV、TSV，每份最多 18 MB，合计最多 80,000 行。旧版 XLS、PDF 和图片需先转换。 / Use unencrypted XLSX, CSV or TSV files up to 18 MB each and 80,000 rows in total.
- 免费版可查看自有账单的结果，内置示例可体验导出。自有数据的报告、物流商核对清单和邮件草稿导出属于完整版功能。 / Review all results for free. Try exports with the built-in sample. Exporting your own reports, carrier checklists and email drafts requires the full edition.
- 可以分享未修改的免费 ZIP，请勿转售。公开反馈请只用虚构数据。 / Share the unmodified free ZIP. No resale. Only use fictional data in public issues. Never include real tracking IDs, invoices or personal information.

Free ZIP v1.2.0 · SHA-256

`36ead1b516ebdd498af0d2bc34cea9aa7f46e5d77ebce996bb784004ba5189b1`
