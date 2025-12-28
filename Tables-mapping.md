## Tables and Descriptions

### `vendor_ads_report`

This table is used for **Vendor** data.  
It contains **campaign metadata** as well as **ASIN-level performance data**.

It should include data from **SB, SP, and SD**.

**Tables that should feed this dataset:**
- `RETAIL_MASTER`
- `AD_CAMPAIGN_DATA`
- `AD_SP_A_ASIN`
- `AD_SP_P_ASIN`
- `AD_SD_A_ASIN` — to be verified
- `AD_SD_P_ASIN` — to be verified
- `AD_SB_A_ASIN` — to be verified
- `AD_SB_P_ASIN` — to be verified

**`Purvey Data` column**: Represents the columns from Purvey’s `vendor_ads_report` table.  
**`Podean Data` column**: Represents the tables and columns where the data can be found, e.g. `<table_name>.<column_name>`.  
**`OBS` column**: Comments, questions, or similar notes.  
**`Validated` column**: Indicates whether the mapping has been validated and confirmed to be correct.


| Purvey Data | Podean Data | Obs | Validated |
|------------|--------------|-----|-----------|
| marketplace_id | RETAIL_MASTER.MARKETPLACE | | Yes |
| report_time | | What is it? | |
| ad_group_id | Dont Have | Do we really need it? | |
| ad_group_name | Dont Have | Do we really need it? | |
| campaign_id | AD_CAMPAIGN_DATA.CAMPAIGNID | | Yes |
| campaign_name | AD_CAMPAIGN_DATA.CAMPAIGNNAME | | Yes |
| report_type | AD_CAMPAIGN_DATA.CAMPAIGNTYPE | Need translate to sp,sb or sd | Yes |
| profile_id | AD_CAMPAIGN_DATA.PROFILE_ID | | Yes |
| cost | AD_SP_A_ASIN.COST | | Yes |
| clicks | AD_SP_A_ASIN.CLICKS | | Yes |
| currency | dont have | ex: USD, BRL -- Maybe we can get the coin as the conutry?? | |
| asin | AD_SP_A_ASIN.ADVERTISEDASIN | Not sure | Yes |
| sku | AD_SP_A_ASIN.ADVERTISEDSKU | Not sure | Yes |
| report_date | | What does this date represent? Is it the report creation date or the data date? | |
| attributedsales14d | AD_SP_A_ASIN.SALES14D | | Yes |
| attributedsales7d | AD_SP_A_ASIN.SALES7D | | Yes |
| attributedsales1d | AD_SP_A_ASIN.SALES1D | | Yes |
| attributedsales30d | AD_SP_A_ASIN.SALES30D | | Yes |
| attributedconversions14d | AD_SP_A_ASIN.PURCHASES14D | | Yes |
| attributedconversions7d | AD_SP_A_ASIN.PURCHASES7D | | Yes |
| attributedconversions1d | AD_SP_A_ASIN.PURCHASES1D | | Yes |
| attributedconversions30d | AD_SP_A_ASIN.PURCHASES30D | | Yes |
| ads_date | | What does this date represent? | |
| impressions | AD_SP_A_ASIN.IMPRESSIONS | | Yes |
| connection_id | | dont know waht it is, is something relatedt to purvey i think | |
| ad_id | dont have | | |
| attributedconversions1dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU1D | | Yes |
| attributedconversions7dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU7D | | Yes |
| attributedconversions14dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU14D | | Yes |
| attributedconversions30dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU30D | | Yes |
| attributed_kindle_edition_normalized_pages_read_14d | dont have | | |
| attributed_kindle_edition_normalized_pages_royalties_14d | dont have | | |
| attributedsales1dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU1D | | Yes |
| attributedsales7dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU7D | | Yes |
| attributedsales14dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU14D | | Yes |
| attributedsales30dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU30D | | Yes |
| attributed_units_ordered_1d | dont know | | |
| attributed_units_ordered_1d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU1D | | Yes |
| attributed_units_ordered_7d | dont know | | |
| attributed_units_ordered_7d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU7D | | Yes |
| attributed_units_ordered_14d | dont know | | |
| attributed_units_ordered_14d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU14D | | Yes |
| attributed_units_ordered_30d | dont know | | |
| attributed_units_ordered_30d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU30D | | Yes |
| campaign_budget | AD_CAMPAIGN_DATA.CAMPAIGNBUDGET | | Yes |
| campaign_budget_type | AD_CAMPAIGN_DATA.BUDGETTYPE | need translate to their way, ex: DAILY -> DAILY_BUDGET | Yes |
| campaign_status | AD_CAMPAIGN_DATA.CAMPAIGNSTATUS | | Yes |
| view_attributed_conversions_14d | dont have | | |
| view_impressions | dont have | | |
| view_attributed_detail_page_view_14d | dont have | | |
| view_attributed_sales_14d | dont have | | |
| view_attributed_units_ordered_14d | dont have | | |
| view_attributed_orders_new_to_brand_14d | dont have | | |
| view_attributed_sales_new_to_brand_14d | dont have | | |
| view_attributed_units_ordered_new_to_brand_14d | dont have | | |
| attributed_branded_searches_14d | dont have | | |
| view_attributed_branded_searches_14d | dont have | | |
| video_complete_views | dont have | | |
| video_first_quartile_views | dont have | | |
| video_midpoint_views | dont have | | |
| video_third_quartile_views | dont have | | |
| video_unmutes | dont have | | |
| vtr | dont have | | |
| vctr | dont have | | |
| attributed_detail_page_view_14d | dont have | | |
| attributed_orders_new_to_brand_14d | dont have | | |
| attributed_sales_new_to_brand_14d | dont have | | |
| attributed_units_ordered_new_to_brand_14d | dont have | | |
| attributed_orders_new_to_brand_percentage_14d | dont have | | |
| attributed_sales_new_to_brand_percentage_14d | dont have | | |
| attributed_units_ordered_new_to_brand_percentage_14d | dont have | | |
| campaign_rule_based_budget | dont have | | |
| dpv14d | dont have | not sure | |
| units_sold_14d | dont have | | |
| applicable_budget_rule_id | dont have | | |
| applicable_budget_rule_name | dont have | | |
| attributed_detail_page_views_clicks_14d | dont have | | |
| attributed_order_rate_new_to_brand_14d | dont have | | |
| video_5_second_view_rate | dont have | | |
| video_5_second_views | dont have | | |
| viewable_impressions | dont have | | |
| purchase_click_rate_1d | dont have | | |
| purchase_click_rate_7d | dont have | | |
| purchase_click_rate_14d | dont have | | |
| purchase_click_rate_30d | dont have | | |
| cost_per_click | dont have | cost ÷ clicks - not sure | |
| acos_7d | dont have | SALES7D / attributedsales7d - not sure | |
| roas_7d | | | |
| click_through_rate | dont have | CLICKS / IMPRESSIONS - not sure | |
| impressions_1y | dont have | | |
| clicks_1y | dont have | | |
| spend_1y | dont have | | |
| cost_per_click_1y | dont have | | |
| attribution_type | dont have | | |
| product_name | dont have | | |
| product_category | dont have | | |
| start_date | dont have | | |
| end_date | dont have | | |
| acos_clicks_7d | dont have | maybe we can calculate? | |
| acos_clicks_14d | dont have | maybe we can calculate? | |
| roas_clicks_7d | dont have | maybe we can calculate? | |
| roas_clicks_14d | dont have | maybe we can calculate? | |
| spend | AD_SP_A_ASIN.SPEND | | |
| sales_other_sku_7d | AD_SP_P_ASIN.SALESOTHERSKU7D | | |
| units_sold_other_sku_7d | AD_SP_P_ASIN.UNITSSOLDOTHERSKU7D | | |
| tactic | dont have | | |




### sum_ads_report
Essa tabela é usada para Seller