# 领星亚马逊常用取数口径

接口名称用于实时发现。不同版本和权限可能改变可见入口、参数及返回结构。下表覆盖常见只读来源，使用前按本次连接读取 schema。

| 任务 | MCP 入口或查询关键词 | 回传后核对 |
| --- | --- | --- |
| 店铺与站点 | `customer_review_country_sellers`、`get_my_sids`、`ad_auth_shops` | 店铺 ID、站点 ID、原币和广告 Profile 的对应关系。可见店铺与授权管理是不同入口。 |
| 销量趋势与汇总 | `statistics_sales_analysis_list`、`statistics_sales_analysis_summary`、`statistics_sales_analysis_graph` | ASIN、父 ASIN、MSKU、SKU 或 SPU 粒度。区分销量、订单量及销售额，对照返回统计日期。 |
| 销售与促销订单 | `amazon_sales_order_list`、`amazon_promotion_order_list`、`amazon_multichannel_order_list` | 配送方式、订单状态、站点日期和商品行。促销标记、推广订单专项和 MCF 各有范围。 |
| 商品表现与流量 | `query_product_performance_asin_lists` | 从实际商品明细核对 Sessions、Page Views、销量和订单字段。移动端、B2B 与总流量不要相加；转化率使用同口径分子与分母。 |
| SP/SB/SD 广告 | `ad_campaign_report`、`ad_campaign_group_report`、`ad_campaign_keyword_report`、`ad_campaign_targeting_report`、`ad_campaign_search_term_report`、`ad_campaign_product_report`、`ad_portfolio_report_shop` | 使用真实 Profile 和业务 ID；活动、组、投放、搜索词和广告商品的粒度不同。分别保留花费、广告归因销售、归因窗口和币种。ACOS 分母为零时留空。 |
| 广告位与分时 | 搜索 `get_sp_campaign_placement_report`、`get_sb_campaign_placement_report`、各类型广告活动小时数据、`analytics_trend_hour_info` | 核对广告产品、位置口径、日期和小时粒度。ASIN 360 的 24 个时段可能是整窗按小时聚合，与逐日逐小时不同。 |
| Listing 和监控 | `erp_listing`、`query_erp_follow_sale_monitor`、`query_erp_keyword_ranking_asin`、`sales_aplus_content_list` | 核对 ASIN、MSKU、Listing 状态和快照时间。监控对象存在不能说明发生异常，A+ 记录不能证明已在前台展示。 |
| FBA 库存和补货 | `get_fba_stock_list`、`query_fba_valid_list`、`fba_restock_limit_ipi`、`business_dashboard_stock_age` | FBA 可售、不可售、预留、在途和快照时间分别记录。领星可用库存可能包含多个组成项，不能再与 FBA 可售直接相加。 |
| 物流和仓库专项 | `get_delivery_order_list`、`analytics_report_adjustment_list`、`inventory_detail_list`、AWD 入库与出库列表 | 发货、到货、库存调整不能互作替代。本地仓与采购按 SKU、仓及配货关系关联才可归属到店铺。 |
| 退货与评价 | `amazon_after_sales_order_list`、`analytics_order_analysis_lists`、`customer_review_detail_list` | 退款、实际退货、换货分开；注明退货日还是原订单归属。按退货日统计的数量不直接除以同期销量作为订单批次退货率。历史评价和近期覆盖分别说明。 |
| 利润、费用和结算 | `query_order_profit_list`、`get_profit_report_msku`、`business_dashboard_financial_profit`、`settlement_sc_transaction_list`、`finance_ad_invoice_list`、`analytics_report_reimbursement_list` | 领星订单毛利、预估利润、结算利润、开票期与实际回款分别记录。店铺过滤不可用时，避免把账号汇总当作单店口径。Seller Central 与 Vendor Central 数据独立。 |
| 店铺绩效 | `customer_store_performance_list`、`customer_store_target_detail` | 按店铺核对拉取或更新时间；明确零值与短横/空值。后台实际状态有出入时，以带时间证据的卖家后台复核。 |

## 已验证的排查方法

- 销量分析曾出现 schema 接受任意正数页长、业务端仅接受固定值的情况。分页报错时按返回的合法页长重试，先用 20 条核对。
- 广告活动报表曾需要 `ads_type` 的嵌套结构（例如 `[["sp"]]`）；传入其他报表使用的类型字段可能被忽略。读回明细的产品类型并核对范围。合计行可能混在明细数组里，不能重复加总。
- 整店广告商品或投放明细请求出错时，用活动报表返回的同一 Profile 下的活动 ID 和较短日期查询。选已知有花费或有销量的对象可测试接口是否真的有历史数据。
- FBA 库存第一页可能都是零库存商品。用已知有货的 ASIN 或明确的「隐藏零库存」筛选区分真实缺货和排序偏差，并注意该筛选会排除缺货行，正式巡检不要沿用此筛选来找断货。
- 只在最近查询为空、且长期可用性会改变结论时，回查较早窗口。以近三段约 30 日的窗口或等效的历史覆盖为例，按报表允许的日期与站点时区调整。促销、MCF、赔偿等低频事件没有记录也可能是正常结果。
- 对一个日期和站点进行复核时，如果日期完整但流量、广告因同步延迟明显异常，应记录该日并复查，或使用同口径的完整有效日做比较。
