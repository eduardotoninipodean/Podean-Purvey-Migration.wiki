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
| marketplace_id | RETAIL_MASTER.MARKETPLACE | | |
| report_time | | What is it? | |
| ad_group_id | Dont Have | Do we really need it? | |
| ad_group_name | Dont Have | Do we really need it? | |
| campaign_id | AD_CAMPAIGN_DATA.CAMPAIGNID | | |
| campaign_name | AD_CAMPAIGN_DATA.CAMPAIGNNAME | | |
| report_type | AD_CAMPAIGN_DATA.CAMPAIGNTYPE | Need translate to sp,sb or sd | |
| profile_id | AD_CAMPAIGN_DATA.PROFILE_ID | | |
| cost | AD_SP_A_ASIN.COST | | |
| clicks | AD_SP_A_ASIN.CLICKS | | |
| currency | dont have | ex: USD, BRL -- Maybe we can get the coin as the conutry?? | |
| asin | AD_SP_A_ASIN.ADVERTISEDASIN | Not sure | |
| sku | AD_SP_A_ASIN.ADVERTISEDSKU | Not sure | |
| report_date | | What does this date represent? Is it the report creation date or the data date? | |
| attributedsales14d | AD_SP_A_ASIN.SALES14D | | |
| attributedsales7d | AD_SP_A_ASIN.SALES7D | | |
| attributedsales1d | AD_SP_A_ASIN.SALES1D | | |
| attributedsales30d | AD_SP_A_ASIN.SALES30D | | |
| attributedconversions14d | AD_SP_A_ASIN.PURCHASES14D | not sure | |
| attributedconversions7d | AD_SP_A_ASIN.PURCHASES7D | | |
| attributedconversions1d | AD_SP_A_ASIN.PURCHASES1D | | |
| attributedconversions30d | AD_SP_A_ASIN.PURCHASES30D | | |
| ads_date | | What does this date represent? | |
| impressions | AD_SP_A_ASIN.IMPRESSIONS | | |
| connection_id | | dont know waht it is, is something relatedt to purvey i think | |
| ad_id | dont have | | |
| attributedconversions1dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU1D | | |
| attributedconversions7dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU7D | | |
| attributedconversions14dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU14D | | |
| attributedconversions30dsamesku | AD_SP_A_ASIN.PURCHASESSAMESKU30D | | |
| attributed_kindle_edition_normalized_pages_read_14d | dont have | | |
| attributed_kindle_edition_normalized_pages_royalties_14d | dont have | | |
| attributedsales1dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU1D | | |
| attributedsales7dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU7D | | |
| attributedsales14dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU14D | | |
| attributedsales30dsamesku | AD_SP_A_ASIN.ATTRIBUTEDSALESSAMESKU30D | | |
| attributed_units_ordered_1d | dont know | | |
| attributed_units_ordered_1d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU1D | | |
| attributed_units_ordered_7d | dont know | | |
| attributed_units_ordered_7d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU7D | | |
| attributed_units_ordered_14d | dont know | | |
| attributed_units_ordered_14d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU14D | | |
| attributed_units_ordered_30d | dont know | | |
| attributed_units_ordered_30d_same_sku | AD_SP_A_ASIN.UNITSSOLDSAMESKU30D | | |
| campaign_budget | AD_CAMPAIGN_DATA.CAMPAIGNBUDGET | | |
| campaign_budget_type | AD_CAMPAIGN_DATA.BUDGETTYPE | need translate to their way, ex: DAILY -> DAILY_BUDGET | |
| campaign_status | AD_CAMPAIGN_DATA.CAMPAIGNSTATUS | | |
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
| dpv14d | ATTRIBUTED_DETAIL_PAGE_VIEW_14D | not sure | |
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