# OCA → 20.0 migration status

Generated 2026-12-18 13:05 UTC · 47 repos · 2166 modules tracked

## Totals

| status | modules |
|---|---:|
| todo | 974 |
| skipped-relevancy | 31 |
| claimed-by-others | 248 |
| blocked-by-deps | 300 |
| pr-to-fork | 44 |
| merged-in-fork | 96 |
| ready-for-upstream-pr | 473 |

## Changes since last run

### blocked-by-deps → claimed-by-others (1)
- partner-contact/partner_data_vies_populator

### blocked-by-deps → todo (7)
- e-commerce/website_sale_product_multiple_qty
- edi/sale_order_import_ubl_requested_delivery
- product-attribute/product_pricelist_direct_print_website_sale
- reporting-engine/sql_export_delta
- reporting-engine/sql_export_excel
- reporting-engine/sql_export_mail
- sale-workflow/sale_stock_product_recommendation

### merged-in-fork → ready-for-upstream-pr (1)
- connector/component_event

### new candidates (10)
- bank-statement-import/account_statement_line_clearing_date
- e-commerce/website_sale_comparison_attribute_display_type
- e-commerce/website_sale_product_pricelist_item_uom
- multi-company/web_switch_company_favorite
- purchase-workflow/purchase_order_approved_mrp
- sale-workflow/sale_order_line_final_price_delivery
- stock-logistics-warehouse/stock_external_inventory_report
- stock-logistics-warehouse/stock_external_inventory_report_queue
- stock-logistics-warehouse/stock_warehouse_quarantine_location_stock_type
- stock-logistics-warehouse/stock_warehouse_stock_type

### removed from report (13)
- account-financial-tools/account_chart_update
- bank-statement-import/account_statement_import_file
- bank-statement-import/account_statement_import_online
- connector/component
- crm/crm_partner_assign
- crm/crm_project_create
- helpdesk/helpdesk_mgmt_project
- knowledge/document_page_product
- partner-contact/partner_firstname
- product-attribute/product_sticker
- server-auth/auth_oauth_multi_token
- server-auth/vault_share
- timesheet/hr_timesheet_time_control

### todo → claimed-by-others (23)
- account-analytic/product_analytic
- account-invoicing/sale_credit_note_reversal
- bank-statement-import/account_statement_import_online_gocardless
- bank-statement-import/account_statement_import_online_ponto
- partner-contact/partner_accreditation
- partner-contact/partner_address_format_domestic
- partner-contact/partner_category_type
- product-attribute/product_pricelist_direct_print_xlsx
- product-attribute/product_pricelist_fixed_currency_rate
- product-attribute/uom_qty_unique
- project/sale_project_reimbursement_cost
- purchase-workflow/purchase_reception_status_line
- reporting-engine/sql_export
- sale-workflow/sale_automatic_workflow_payment_mode
- sale-workflow/sale_order_amount_to_invoice
- sale-workflow/sale_order_line_delivery_state
- sale-workflow/sale_order_line_route_visible
- sale-workflow/sale_order_line_smartbutton
- sale-workflow/sale_packaging_default
- sale-workflow/sale_partner_shipping_default_partner_invoice
- sale-workflow/sale_product_multiple_qty
- server-ux/base_user_locale
- web/web_widget_mpld3_chart

## Per repo

| repo | todo | skipped-relevancy | claimed-by-others | blocked-by-deps | pr-to-fork | merged-in-fork | ready-for-upstream-pr |
|---|---:|---:|---:|---:|---:|---:|---:|
| [account-analytic](account-analytic.csv) | 21 | 0 | 4 | 0 | 1 | 4 | 8 |
| [account-financial-reporting](account-financial-reporting.csv) | 6 | 0 | 0 | 0 | 0 | 2 | 2 |
| [account-financial-tools](account-financial-tools.csv) | 19 | 0 | 4 | 4 | 1 | 2 | 14 |
| [account-invoicing](account-invoicing.csv) | 38 | 2 | 6 | 7 | 2 | 6 | 23 |
| [account-reconcile](account-reconcile.csv) | 14 | 0 | 2 | 1 | 2 | 0 | 0 |
| [bank-payment](bank-payment.csv) | 7 | 0 | 11 | 3 | 0 | 0 | 1 |
| [bank-statement-import](bank-statement-import.csv) | 14 | 0 | 9 | 0 | 0 | 0 | 0 |
| [commission](commission.csv) | 5 | 5 | 1 | 2 | 0 | 2 | 1 |
| [connector](connector.csv) | 3 | 0 | 1 | 0 | 0 | 0 | 1 |
| [connector-telephony](connector-telephony.csv) | 2 | 0 | 1 | 1 | 0 | 0 | 0 |
| [contract](contract.csv) | 16 | 0 | 4 | 12 | 0 | 7 | 2 |
| [crm](crm.csv) | 11 | 0 | 3 | 1 | 0 | 2 | 11 |
| [delivery-carrier](delivery-carrier.csv) | 36 | 1 | 4 | 16 | 0 | 3 | 8 |
| [dms](dms.csv) | 2 | 0 | 0 | 1 | 0 | 0 | 1 |
| [e-commerce](e-commerce.csv) | 14 | 3 | 1 | 13 | 0 | 10 | 31 |
| [edi](edi.csv) | 11 | 1 | 3 | 19 | 1 | 2 | 2 |
| [field-service](field-service.csv) | 16 | 1 | 32 | 4 | 0 | 0 | 1 |
| [geospatial](geospatial.csv) | 3 | 0 | 3 | 6 | 0 | 0 | 1 |
| [helpdesk](helpdesk.csv) | 16 | 0 | 17 | 5 | 0 | 0 | 0 |
| [hr](hr.csv) | 13 | 0 | 6 | 10 | 0 | 1 | 9 |
| [knowledge](knowledge.csv) | 4 | 0 | 5 | 0 | 1 | 0 | 0 |
| [management-system](management-system.csv) | 21 | 0 | 14 | 2 | 0 | 0 | 1 |
| [manufacture](manufacture.csv) | 42 | 0 | 6 | 11 | 1 | 0 | 14 |
| [mis-builder](mis-builder.csv) | 0 | 0 | 0 | 0 | 0 | 2 | 1 |
| [multi-company](multi-company.csv) | 16 | 0 | 6 | 0 | 1 | 0 | 2 |
| [partner-contact](partner-contact.csv) | 40 | 2 | 8 | 2 | 1 | 10 | 43 |
| [payroll](payroll.csv) | 0 | 0 | 1 | 5 | 0 | 0 | 1 |
| [pos](pos.csv) | 42 | 2 | 5 | 11 | 2 | 1 | 2 |
| [product-attribute](product-attribute.csv) | 63 | 1 | 10 | 11 | 2 | 4 | 30 |
| [project](project.csv) | 30 | 1 | 4 | 2 | 1 | 1 | 32 |
| [purchase-workflow](purchase-workflow.csv) | 61 | 2 | 6 | 14 | 0 | 4 | 40 |
| [queue](queue.csv) | 2 | 0 | 4 | 1 | 0 | 0 | 0 |
| [report-print-send](report-print-send.csv) | 3 | 0 | 4 | 2 | 0 | 0 | 0 |
| [reporting-engine](reporting-engine.csv) | 14 | 0 | 3 | 1 | 2 | 0 | 14 |
| [sale-workflow](sale-workflow.csv) | 82 | 2 | 16 | 26 | 3 | 20 | 60 |
| [server-auth](server-auth.csv) | 11 | 0 | 6 | 5 | 0 | 1 | 6 |
| [server-backend](server-backend.csv) | 11 | 0 | 0 | 0 | 0 | 0 | 4 |
| [server-tools](server-tools.csv) | 25 | 0 | 5 | 5 | 2 | 1 | 23 |
| [server-ux](server-ux.csv) | 10 | 0 | 3 | 7 | 1 | 0 | 10 |
| [social](social.csv) | 40 | 1 | 0 | 16 | 12 | 0 | 3 |
| [stock-logistics-barcode](stock-logistics-barcode.csv) | 4 | 0 | 4 | 2 | 0 | 0 | 0 |
| [stock-logistics-warehouse](stock-logistics-warehouse.csv) | 51 | 3 | 4 | 29 | 2 | 2 | 11 |
| [stock-logistics-workflow](stock-logistics-workflow.csv) | 73 | 2 | 6 | 37 | 0 | 7 | 24 |
| [timesheet](timesheet.csv) | 17 | 0 | 3 | 3 | 0 | 1 | 8 |
| [vertical-hotel](vertical-hotel.csv) | 0 | 0 | 5 | 0 | 0 | 0 | 1 |
| [web](web.csv) | 22 | 1 | 6 | 1 | 5 | 1 | 22 |
| [website](website.csv) | 23 | 1 | 2 | 2 | 1 | 0 | 5 |

## Notes from this run

- 2026-12-18: the Friday Actions sync had not run by 07:00, so the scheduled task triggered it (completed, success after ~1 h); scan data is from today.
- Blocked: this run had no GitHub access to the BADEP forks or OCA repos (sessions started by a schedule cannot attach repositories). Nothing was migrated, reviewed, repaired or merged.
- 22 modules still lack a relevancy verdict and 25 are queued for migration across 17 repos; none recorded, because manifests could not be read.
- Needed: attach every repo in repos.csv (BADEP forks, push) to the scheduled task, then recreate it from a claude.ai chat.
