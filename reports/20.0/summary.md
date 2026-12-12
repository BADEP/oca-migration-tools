# OCA → 20.0 migration status

Generated 2026-12-12 02:51 UTC · 47 repos · 2169 modules tracked

## Totals

| status | modules |
|---|---:|
| todo | 985 |
| skipped-relevancy | 31 |
| claimed-by-others | 230 |
| blocked-by-deps | 303 |
| pr-to-fork | 44 |
| merged-in-fork | 97 |
| ready-for-upstream-pr | 479 |

## Changes since last run

### blocked-by-deps → claimed-by-others (5)
- bank-payment/account_payment_order_tier_validation
- helpdesk/helpdesk_mgmt_timesheet_sale
- helpdesk/helpdesk_ticket_open_tab
- server-auth/auth_oidc_environment
- stock-logistics-barcode/stock_barcodes

### blocked-by-deps → todo (10)
- account-analytic/account_analytic_distribution_manual_date
- bank-statement-import/account_statement_import_ofx_by_acctid
- field-service/fieldservice_base_location
- helpdesk/helpdesk_mgmt_fieldservice_equipment
- helpdesk/helpdesk_type_sla
- manufacture/mrp_stock_move_line_qty_picked
- partner-contact/base_location_geonames_import
- product-attribute/product_attachment_zipped_download
- sale-workflow/sale_order_product_recommendation_elaboration
- stock-logistics-warehouse/stock_location_fill_state_qty_picked

### merged-in-fork → ready-for-upstream-pr (3)
- account-invoicing/account_move_cancel_confirm
- crm/crm_location
- reporting-engine/bi_sql_editor

### new candidates (14)
- delivery-carrier/delivery_order_switch_carrier
- e-commerce/website_sale_dynamic_review_snippet
- e-commerce/website_sale_product_multiple_qty
- multi-company/mass_mailing_multi_company
- project/project_task_manual_progress
- sale-workflow/pricelist_price_base_custom
- sale-workflow/sale_order_creation_date
- sale-workflow/sale_product_multiple_qty
- server-ux/base_tier_validation_delegation
- social/mail_filter_addressee_by_contact
- stock-logistics-warehouse/stock_warehouse_quarantine_location
- stock-logistics-workflow/stock_picking_split_over_receipt
- stock-logistics-workflow/stock_picking_start
- web/web_select_all_companies

### removed from report (122)
- account-analytic/account_analytic_distribution_manual
- account-analytic/analytic_amount_security
- account-financial-reporting/account_tax_balance
- account-financial-tools/account_check_deposit
- account-financial-tools/account_journal_restrict_mode
- account-financial-tools/account_lock_date_update
- account-financial-tools/account_move_line_tax_editable
- account-financial-tools/account_move_post_date_user
- account-financial-tools/account_usability
- account-invoicing/account_billing
- account-invoicing/account_invoice_crm_tag
- account-invoicing/account_invoice_refund_link
- account-invoicing/account_invoice_tree_currency
- account-invoicing/account_invoice_triple_discount
- account-invoicing/portal_account_personal_data_only
- account-reconcile/account_statement_base
- bank-statement-import/account_statement_import_base
- crm/crm_project_task
- crm/crm_stage_probability
- crm/crm_won_restrict_per_stage
- delivery-carrier/delivery_carrier_account
- delivery-carrier/delivery_package_number
- dms/dms
- e-commerce/website_sale_require_legal
- helpdesk/helpdesk_mgmt
- knowledge/document_knowledge
- management-system/mgmtsystem
- manufacture/mrp_subcontracting_purchase_link
- multi-company/crm_stage_multi_company
- multi-company/mail_multicompany
- multi-company/partner_multi_company
- partner-contact/base_location
- partner-contact/partner_contact_access_link
- partner-contact/partner_contact_department
- partner-contact/partner_contact_gender
- partner-contact/partner_contact_personal_information_page
- partner-contact/partner_employee_quantity
- partner-contact/partner_industry_secondary
- partner-contact/partner_title
- product-attribute/product_attribute_value_avoid_auto_fill
- product-attribute/product_category_active
- product-attribute/product_category_code
- product-attribute/product_code_mandatory
- product-attribute/product_code_unique
- product-attribute/product_cost_security
- product-attribute/product_manufacturer
- product-attribute/product_set
- product-attribute/uom_alias
- project/project_administrator_restricted_visibility
- project/project_department
- project/project_key
- project/project_task_default_stage
- project/project_task_description_template
- project/project_task_product
- project/project_task_pull_request
- project/project_task_pull_request_state
- project/project_task_stage_auto_state
- purchase-workflow/purchase_all_shipments
- purchase-workflow/purchase_order_line_menu
- purchase-workflow/purchase_order_line_price_unit_digits
- queue/queue_job
- queue/test_queue_job
- reporting-engine/report_qweb_element_page_visibility
- reporting-engine/report_qweb_parameter
- reporting-engine/report_xlsx
- reporting-engine/report_xlsx_helper
- reporting-engine/sql_request_abstract
- sale-workflow/portal_sale_personal_data_only
- sale-workflow/sale_commercial_partner
- sale-workflow/sale_invoice_frequency
- sale-workflow/sale_multi_template_application
- sale-workflow/sale_order_archive
- sale-workflow/sale_order_line_menu
- sale-workflow/sale_order_split_strategy
- sale-workflow/sale_order_type
- sale-workflow/sale_partner_delay
- sale-workflow/sale_partner_incoterm
- sale-workflow/sales_team_security
- server-auth/impersonate_login
- server-auth/vault
- server-backend/base_external_dbsource
- server-backend/base_external_dbsource_mssql
- server-backend/base_user_role
- server-tools/base_cron_exclusion
- server-tools/base_view_inheritance_extension
- server-tools/scheduler_error_mailer
- server-tools/tracking_manager
- server-tools/upgrade_analysis
- server-ux/base_cancel_confirm
- server-ux/base_technical_features
- server-ux/date_range
- server-ux/developer_menu
- server-ux/filter_multi_user
- server-ux/mail_message_destiny_link_template
- server-ux/server_action_mass_edit
- stock-logistics-warehouse/stock_demand_estimate
- stock-logistics-warehouse/stock_location_position
- stock-logistics-warehouse/stock_warehouse_calendar
- stock-logistics-workflow/stock_account_product_run_fifo_hook
- stock-logistics-workflow/stock_picking_invoice_link
- stock-logistics-workflow/stock_picking_sale_order_link
- stock-logistics-workflow/stock_production_lot_active
- stock-logistics-workflow/stock_restrict_lot
- stock-logistics-workflow/stock_split_picking
- timesheet/hr_timesheet_autofill_project_off
- timesheet/hr_timesheet_portal
- timesheet/hr_timesheet_task_domain
- timesheet/sale_timesheet_invoice_link
- web/web_chatter_position
- web/web_dark_mode
- web/web_dialog_size
- web/web_ir_actions_act_multi
- web/web_m2x_options
- web/web_quick_start_screen
- web/web_refresher
- web/web_remember_tree_column_width
- web/web_responsive
- web/web_timeline
- web/web_tree_many2one_clickable
- web/web_widget_bokeh_chart
- web/web_widget_numeric_step
- web/web_widget_x2many_2d_matrix

### todo → blocked-by-deps (2)
- queue/test_queue_job_batch
- stock-logistics-warehouse/stock_location_bin_name

### todo → claimed-by-others (21)
- account-invoicing/account_invoice_auto_send_by_email
- account-invoicing/account_invoice_send_template
- bank-statement-import/account_statement_import_ofx
- contract/contract_forecast
- crm/crm_won_reason
- delivery-carrier/delivery_dachser
- helpdesk/helpdesk_mgmt_fieldservice
- helpdesk/helpdesk_mgmt_sale_project
- helpdesk/helpdesk_mgmt_sla
- helpdesk/helpdesk_mgmt_timesheet
- helpdesk/helpdesk_mgmtsystem_nonconformity
- helpdesk/helpdesk_portal_priority
- helpdesk/helpdesk_product
- helpdesk/helpdesk_ticket_close_inactive
- helpdesk/helpdesk_ticket_related
- helpdesk/helpdesk_type
- knowledge/attachment_zipped_download
- product-attribute/product_pricelist_item_uom
- project/project_role
- report-print-send/base_report_to_label_printer
- stock-logistics-workflow/stock_move_line_qty_picked

## Per repo

| repo | todo | skipped-relevancy | claimed-by-others | blocked-by-deps | pr-to-fork | merged-in-fork | ready-for-upstream-pr |
|---|---:|---:|---:|---:|---:|---:|---:|
| [account-analytic](account-analytic.csv) | 22 | 0 | 3 | 0 | 1 | 4 | 8 |
| [account-financial-reporting](account-financial-reporting.csv) | 6 | 0 | 0 | 0 | 0 | 2 | 2 |
| [account-financial-tools](account-financial-tools.csv) | 19 | 0 | 4 | 4 | 1 | 2 | 15 |
| [account-invoicing](account-invoicing.csv) | 39 | 2 | 5 | 7 | 2 | 6 | 23 |
| [account-reconcile](account-reconcile.csv) | 14 | 0 | 2 | 1 | 2 | 0 | 0 |
| [bank-payment](bank-payment.csv) | 7 | 0 | 11 | 3 | 0 | 0 | 1 |
| [bank-statement-import](bank-statement-import.csv) | 15 | 0 | 9 | 0 | 0 | 0 | 0 |
| [commission](commission.csv) | 5 | 5 | 1 | 2 | 0 | 2 | 1 |
| [connector](connector.csv) | 3 | 0 | 1 | 0 | 0 | 1 | 1 |
| [connector-telephony](connector-telephony.csv) | 2 | 0 | 1 | 1 | 0 | 0 | 0 |
| [contract](contract.csv) | 16 | 0 | 4 | 12 | 0 | 7 | 2 |
| [crm](crm.csv) | 11 | 0 | 3 | 1 | 0 | 2 | 13 |
| [delivery-carrier](delivery-carrier.csv) | 36 | 1 | 4 | 16 | 0 | 3 | 8 |
| [dms](dms.csv) | 2 | 0 | 0 | 1 | 0 | 0 | 1 |
| [e-commerce](e-commerce.csv) | 12 | 3 | 1 | 13 | 0 | 10 | 31 |
| [edi](edi.csv) | 10 | 1 | 3 | 20 | 1 | 2 | 2 |
| [field-service](field-service.csv) | 16 | 1 | 32 | 4 | 0 | 0 | 1 |
| [geospatial](geospatial.csv) | 3 | 0 | 3 | 6 | 0 | 0 | 1 |
| [helpdesk](helpdesk.csv) | 16 | 0 | 18 | 5 | 0 | 0 | 0 |
| [hr](hr.csv) | 13 | 0 | 6 | 10 | 0 | 1 | 9 |
| [knowledge](knowledge.csv) | 4 | 0 | 6 | 0 | 1 | 0 | 0 |
| [management-system](management-system.csv) | 21 | 0 | 14 | 2 | 0 | 0 | 1 |
| [manufacture](manufacture.csv) | 42 | 0 | 6 | 11 | 1 | 0 | 14 |
| [mis-builder](mis-builder.csv) | 0 | 0 | 0 | 0 | 0 | 2 | 1 |
| [multi-company](multi-company.csv) | 15 | 0 | 6 | 0 | 1 | 0 | 2 |
| [partner-contact](partner-contact.csv) | 43 | 2 | 4 | 3 | 1 | 10 | 44 |
| [payroll](payroll.csv) | 0 | 0 | 1 | 5 | 0 | 0 | 1 |
| [pos](pos.csv) | 42 | 2 | 5 | 11 | 2 | 1 | 2 |
| [product-attribute](product-attribute.csv) | 65 | 1 | 8 | 12 | 2 | 4 | 30 |
| [project](project.csv) | 31 | 1 | 3 | 2 | 1 | 1 | 32 |
| [purchase-workflow](purchase-workflow.csv) | 61 | 2 | 5 | 14 | 0 | 4 | 40 |
| [queue](queue.csv) | 2 | 0 | 4 | 1 | 0 | 0 | 0 |
| [report-print-send](report-print-send.csv) | 3 | 0 | 4 | 2 | 0 | 0 | 0 |
| [reporting-engine](reporting-engine.csv) | 12 | 0 | 2 | 4 | 2 | 0 | 14 |
| [sale-workflow](sale-workflow.csv) | 89 | 2 | 8 | 26 | 3 | 20 | 60 |
| [server-auth](server-auth.csv) | 11 | 0 | 7 | 5 | 0 | 1 | 7 |
| [server-backend](server-backend.csv) | 11 | 0 | 0 | 0 | 0 | 0 | 4 |
| [server-tools](server-tools.csv) | 25 | 0 | 5 | 5 | 2 | 1 | 23 |
| [server-ux](server-ux.csv) | 11 | 0 | 2 | 7 | 1 | 0 | 10 |
| [social](social.csv) | 40 | 1 | 0 | 16 | 12 | 0 | 3 |
| [stock-logistics-barcode](stock-logistics-barcode.csv) | 4 | 0 | 4 | 2 | 0 | 0 | 0 |
| [stock-logistics-warehouse](stock-logistics-warehouse.csv) | 50 | 3 | 4 | 26 | 2 | 2 | 11 |
| [stock-logistics-workflow](stock-logistics-workflow.csv) | 73 | 2 | 6 | 37 | 0 | 7 | 24 |
| [timesheet](timesheet.csv) | 17 | 0 | 3 | 3 | 0 | 1 | 9 |
| [vertical-hotel](vertical-hotel.csv) | 0 | 0 | 5 | 0 | 0 | 0 | 1 |
| [web](web.csv) | 23 | 1 | 5 | 1 | 5 | 1 | 22 |
| [website](website.csv) | 23 | 1 | 2 | 2 | 1 | 0 | 5 |

## Notes from this run

