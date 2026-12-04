# OCA → 20.0 migration status

Generated 2026-12-04 12:47 UTC · 47 repos · 2182 modules tracked

## Totals

| status | modules |
|---|---:|
| todo | 1008 |
| skipped-relevancy | 31 |
| claimed-by-others | 213 |
| blocked-by-deps | 317 |
| pr-to-fork | 24 |
| merged-in-fork | 100 |
| ready-for-upstream-pr | 489 |

## Changes since last run

### blocked-by-deps → claimed-by-others (1)
- edi/account_invoice_import

### blocked-by-deps → todo (7)
- account-financial-reporting/account_purchase_stock_report_non_billed
- bank-statement-import/account_statement_import_online_wise
- bank-statement-import/account_statement_import_paypal
- edi/account_invoice_download
- edi/account_invoice_import_simple_pdf
- product-attribute/product_supplierinfo_incoterm
- purchase-workflow/purchase_advance_payment_line

### merged-in-fork → ready-for-upstream-pr (6)
- crm/crm_project_create
- reporting-engine/kpi
- sale-workflow/sales_team_security_sale
- server-backend/base_user_role_company
- server-backend/base_user_role_history
- server-tools/tracking_manager_domain

### new candidates (13)
- account-analytic/hr_expense_sheet_analytic_tag
- account-invoicing/account_invoice_line_mass_edit
- dms/dms_action
- manufacture/mrp_finished_backorder_product
- manufacture/mrp_production_consumption_warning
- manufacture/mrp_production_inherit_lot
- multi-company/account_reconcile_model_multicompany_propagate
- pos/pos_order_mark_paid
- product-attribute/product_attribute_variant_rules
- product-attribute/product_supplierinfo_group
- product-attribute/product_uom_reference
- social/mail_composer_template_search
- social/mail_message_import

### removed from report (35)
- account-financial-tools/account_check_deposit
- account-financial-tools/account_journal_restrict_mode
- account-financial-tools/account_lock_date_update
- account-financial-tools/account_move_post_date_user
- account-invoicing/account_invoice_crm_tag
- account-invoicing/account_invoice_subscription_per_contact
- account-invoicing/account_move_auto_post_ref
- account-reconcile/account_statement_base
- crm/crm_stage_mail
- dms/dms_user_role
- knowledge/document_page_access_group
- knowledge/document_url
- manufacture/mrp_multi_level_estimate
- manufacture/mrp_workorder_sequence
- multi-company/account_invoice_inter_company
- multi-company/crm_lost_reason_multi_company
- partner-contact/partner_capital
- partner-contact/partner_contact_gender
- product-attribute/product_code_unique
- product-attribute/uom_alias
- project/project_task_description_template
- purchase-workflow/product_supplierinfo_purchase_contact
- report-print-send/base_report_to_printer
- sale-workflow/sale_invoice_frequency
- sale-workflow/sales_team_security
- server-auth/impersonate_login
- server-backend/base_external_dbsource
- server-backend/base_external_dbsource_mysql
- server-backend/base_user_role
- server-tools/tracking_manager
- server-ux/mail_message_destiny_link_template
- stock-logistics-workflow/sale_stock_picking_invoice_link
- stock-logistics-workflow/stock_production_lot_active
- timesheet/hr_timesheet_portal
- web/web_chatter_position

### todo → blocked-by-deps (1)
- stock-logistics-workflow/stock_picking_batch_invoice_frequency

### todo → claimed-by-others (22)
- account-reconcile/account_move_line_reconcile_manual
- bank-payment/account_banking_sepa_credit_transfer
- connector-telephony/voip_oca
- crm/crm_salesperson_planner
- edi/base_import_pdf_by_template_account
- knowledge/document_page_access_group_user_role
- manufacture/mrp_bom_hierarchy
- manufacture/mrp_progress_button
- manufacture/mrp_subcontracting_skip_no_negative
- multi-company/mail_multicompany
- pos/pos_full_refund
- product-attribute/product_sticker
- purchase-workflow/purchase_open_qty
- queue/base_import_async
- report-print-send/base_report_to_printer_websocket
- sale-workflow/sale_multi_template_application
- server-backend/base_external_dbsource_mssql
- server-ux/document_quick_access
- stock-logistics-warehouse/account_move_line_product
- stock-logistics-workflow/purchase_stock_picking_invoice_link
- stock-logistics-workflow/stock_readonly
- timesheet/crm_timesheet

## Per repo

| repo | todo | skipped-relevancy | claimed-by-others | blocked-by-deps | pr-to-fork | merged-in-fork | ready-for-upstream-pr |
|---|---:|---:|---:|---:|---:|---:|---:|
| [account-analytic](account-analytic.csv) | 21 | 0 | 3 | 1 | 2 | 4 | 8 |
| [account-financial-reporting](account-financial-reporting.csv) | 6 | 0 | 0 | 0 | 0 | 2 | 2 |
| [account-financial-tools](account-financial-tools.csv) | 19 | 0 | 4 | 4 | 1 | 2 | 15 |
| [account-invoicing](account-invoicing.csv) | 42 | 2 | 3 | 7 | 1 | 7 | 24 |
| [account-reconcile](account-reconcile.csv) | 14 | 0 | 2 | 1 | 2 | 0 | 0 |
| [bank-payment](bank-payment.csv) | 7 | 0 | 10 | 4 | 0 | 0 | 1 |
| [bank-statement-import](bank-statement-import.csv) | 15 | 0 | 9 | 1 | 0 | 0 | 0 |
| [commission](commission.csv) | 5 | 5 | 1 | 2 | 0 | 2 | 1 |
| [connector](connector.csv) | 3 | 0 | 1 | 0 | 0 | 1 | 1 |
| [connector-telephony](connector-telephony.csv) | 2 | 0 | 1 | 1 | 0 | 0 | 0 |
| [contract](contract.csv) | 17 | 0 | 3 | 12 | 0 | 7 | 2 |
| [crm](crm.csv) | 12 | 0 | 2 | 1 | 0 | 3 | 13 |
| [delivery-carrier](delivery-carrier.csv) | 36 | 1 | 3 | 16 | 0 | 3 | 9 |
| [dms](dms.csv) | 3 | 0 | 0 | 1 | 0 | 0 | 0 |
| [e-commerce](e-commerce.csv) | 11 | 3 | 1 | 12 | 0 | 10 | 31 |
| [edi](edi.csv) | 10 | 1 | 3 | 20 | 1 | 2 | 2 |
| [field-service](field-service.csv) | 15 | 1 | 32 | 5 | 0 | 0 | 1 |
| [geospatial](geospatial.csv) | 3 | 0 | 3 | 6 | 0 | 0 | 1 |
| [helpdesk](helpdesk.csv) | 24 | 0 | 7 | 9 | 0 | 0 | 0 |
| [hr](hr.csv) | 13 | 0 | 6 | 10 | 0 | 1 | 9 |
| [knowledge](knowledge.csv) | 5 | 0 | 5 | 0 | 1 | 0 | 0 |
| [management-system](management-system.csv) | 21 | 0 | 15 | 2 | 0 | 0 | 1 |
| [manufacture](manufacture.csv) | 42 | 0 | 6 | 12 | 0 | 0 | 14 |
| [mis-builder](mis-builder.csv) | 0 | 0 | 0 | 0 | 0 | 2 | 1 |
| [multi-company](multi-company.csv) | 16 | 0 | 8 | 0 | 0 | 0 | 2 |
| [partner-contact](partner-contact.csv) | 42 | 2 | 4 | 4 | 1 | 10 | 46 |
| [payroll](payroll.csv) | 1 | 0 | 1 | 5 | 0 | 0 | 0 |
| [pos](pos.csv) | 43 | 2 | 5 | 11 | 1 | 1 | 2 |
| [product-attribute](product-attribute.csv) | 67 | 1 | 7 | 13 | 0 | 4 | 31 |
| [project](project.csv) | 31 | 1 | 2 | 2 | 1 | 1 | 32 |
| [purchase-workflow](purchase-workflow.csv) | 60 | 2 | 7 | 14 | 0 | 4 | 40 |
| [queue](queue.csv) | 3 | 0 | 4 | 0 | 0 | 0 | 1 |
| [report-print-send](report-print-send.csv) | 4 | 0 | 3 | 2 | 0 | 0 | 0 |
| [reporting-engine](reporting-engine.csv) | 13 | 0 | 2 | 4 | 1 | 1 | 14 |
| [sale-workflow](sale-workflow.csv) | 87 | 2 | 9 | 27 | 1 | 20 | 62 |
| [server-auth](server-auth.csv) | 11 | 0 | 7 | 6 | 0 | 1 | 7 |
| [server-backend](server-backend.csv) | 11 | 0 | 1 | 0 | 0 | 0 | 4 |
| [server-tools](server-tools.csv) | 26 | 0 | 5 | 6 | 0 | 1 | 23 |
| [server-ux](server-ux.csv) | 12 | 0 | 2 | 6 | 0 | 0 | 12 |
| [social](social.csv) | 44 | 1 | 0 | 17 | 6 | 0 | 3 |
| [stock-logistics-barcode](stock-logistics-barcode.csv) | 4 | 0 | 3 | 3 | 0 | 0 | 0 |
| [stock-logistics-warehouse](stock-logistics-warehouse.csv) | 50 | 3 | 4 | 26 | 1 | 2 | 12 |
| [stock-logistics-workflow](stock-logistics-workflow.csv) | 72 | 2 | 5 | 37 | 0 | 7 | 25 |
| [timesheet](timesheet.csv) | 17 | 0 | 3 | 3 | 0 | 1 | 9 |
| [vertical-hotel](vertical-hotel.csv) | 1 | 0 | 5 | 0 | 0 | 0 | 0 |
| [web](web.csv) | 24 | 1 | 4 | 2 | 3 | 1 | 23 |
| [website](website.csv) | 23 | 1 | 2 | 2 | 1 | 0 | 5 |

## Notes from this run

