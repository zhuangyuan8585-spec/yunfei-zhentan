# 运费侦探 · Offline shipping invoice checker

同一票运费扣了两次，第二笔后来退了吗？按运单号合并多期物流账单，核对重复扣费、跨月补扣和退款差额。**可用自己的 Excel 免费核对和查看全部结果，账单留在本机。**

[打开免费工具](https://yunfei-zhentan.huedbrine10.chatgpt.site/?via=github) · [下载免费离线 ZIP](https://yunfei-zhentan.huedbrine10.chatgpt.site/yunfei-free.zip) · [下载 Excel 样表](https://yunfei-zhentan.huedbrine10.chatgpt.site/templates?via=github) · [English guide](#english-guide)

## 用一票账单试一遍

[直接查看两扣一退的示例](https://yunfei-zhentan.huedbrine10.chatgpt.site/?via=github&show=sample&case=10286)。10 月扣了两笔 86 元，11 月退了 86 元，合并后净扣仍是 86 元。再看另外三种情况。

| 虚构运单 | 账单明细 | 值得核实的事 |
| --- | --- | --- |
| YT-10283 | 两期各扣 86 元 | 核查流水号、导出区间及后续冲销 |
| YT-10284 | 扣 80 元，应退 30 元，已退 10 元 | 剩余 20 元是否分批到账 |
| YT-10285 | 首扣 72.50 元，补扣 16.80 元 | [用示例价卡复算体积重与补扣](https://yunfei-zhentan.huedbrine10.chatgpt.site/weight?via=github) |

## 在电脑上离线使用

1. 下载上面的离线 ZIP 并完整解压，用近期的 Chrome、Edge 或 Safari 打开其中的 HTML 文件。无需安装或注册。
2. 点击 **用示例体验**。应看到 13 组、9 组待核实、4 组跨月。点击 **查看** 追溯对应的账单行。
3. 在 **订单表** 放入每票一行的预估运费、币种和可选的应退金额。在 **物流账单** 放入同一物流商的一份或多份账单，保留每一笔扣款和退款。
4. 点 **核对列名** 检查币种、扣款方向及表头，长单号请用文本保存。确认后点 **开始对账**。不同币种分别计算，不做换汇。

支持未加密 XLSX、CSV、TSV，单文件不超过 18 MB，合计最多 80,000 行。旧版 XLS、PDF 和图片需先转换。差额仅供复核，请以原始凭证和合同为准。

免费版可查看自有账单结果，内置示例可体验导出。导出自有报告、物流商核对清单及邮件草稿属于完整版功能。可以分享未修改的免费 ZIP。请勿转售或在公开反馈中附上真实账单、单号及个人信息。

[29 秒操作演示](https://yunfei-zhentan.huedbrine10.chatgpt.site/guide?via=github) · [匿名反馈](https://yunfei-zhentan.huedbrine10.chatgpt.site/?via=github&show=survey)

## English guide

Check repeat shipping charges, adjustments and partial refunds across billing periods. Version 1.0.0 has a Chinese interface. The two sample spreadsheets contain fictional shipments.

1. Download the [free offline ZIP](https://yunfei-zhentan.huedbrine10.chatgpt.site/yunfei-free.zip), extract it and open the HTML file in a desktop browser. Choose **用示例体验** to run the example.
2. Under **订单表**, load one row per shipment with a tracking number, expected cost before refunds, currency and optional refund due.
3. Under **物流账单**, load statements from one carrier, one transaction per row. Keep each tracking ID, amount, currency, date, charge type and transaction reference. Charges are positive and credits negative by default. Check the mapping under **核对列名**.
4. Choose **开始对账** and inspect exceptions with **查看**. Currencies stay separate. Verify flagged differences against the original records and agreed rates before contacting a carrier.

The offline app requires no account and processes files locally. Inspecting all results is free. Exporting reports for your own data requires the full edition. Never post real invoices or personal data in an issue.
