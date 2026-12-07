# OCA → 20.0 migration status

Generated 2026-12-07 00:16 UTC · 47 repos · 2277 modules tracked

## Totals

| status | modules |
|---|---:|
| todo | 987 |
| skipped-relevancy | 31 |
| claimed-by-others | 212 |
| blocked-by-deps | 314 |
| pr-to-fork | 45 |
| merged-in-fork | 100 |
| ready-for-upstream-pr | 490 |
| merged-upstream | 98 |

## Changes since last run

### CI failing on our fork PR (23)
- account-invoicing/account_invoice_check_total https://github.com/BADEP/account-invoicing/pull/37
- manufacture/mrp_lot_number_propagation https://github.com/BADEP/manufacture/pull/16
- multi-company/mail_template_multi_company https://github.com/BADEP/multi-company/pull/3
- pos/pos_sale_order_print https://github.com/BADEP/pos/pull/5
- product-attribute/product_packaging_level https://github.com/BADEP/product-attribute/pull/45
- product-attribute/product_simple_seasonality https://github.com/BADEP/product-attribute/pull/44
- project/project_timesheet_time_control https://github.com/BADEP/project/pull/43
- reporting-engine/report_footer_html https://github.com/BADEP/reporting-engine/pull/21
- sale-workflow/sale_discount_display_amount https://github.com/BADEP/sale-workflow/pull/93
- sale-workflow/sale_order_lot_selection https://github.com/BADEP/sale-workflow/pull/92
- server-tools/excel_import_export https://github.com/BADEP/server-tools/pull/30
- server-tools/odoo_test_xmlrunner https://github.com/BADEP/server-tools/pull/31
- server-ux/multi_step_wizard https://github.com/BADEP/server-ux/pull/18
- social/mail_activity_reminder https://github.com/BADEP/social/pull/15
- social/mail_composer_cc_bcc https://github.com/BADEP/social/pull/11
- social/mail_layout_force https://github.com/BADEP/social/pull/13
- social/mail_optional_follower_notification https://github.com/BADEP/social/pull/12
- social/mail_restrict_follower_selection https://github.com/BADEP/social/pull/14
- social/mail_tracking_mass_mailing https://github.com/BADEP/social/pull/10
- stock-logistics-warehouse/account_move_line_stock_info https://github.com/BADEP/stock-logistics-warehouse/pull/17
- stock-logistics-warehouse/stock_quant_manual_assign https://github.com/BADEP/stock-logistics-warehouse/pull/18
- web/web_copy_confirm https://github.com/BADEP/web/pull/42
- web/web_systray_button_init_action https://github.com/BADEP/web/pull/43

### blocked-by-deps → todo (3)
- server-tools/base_fontawesome_web_editor
- social/res_partner_mastodon_link
- web/web_responsive_company_color

### new candidates (97)
- account-analytic/analytic_amount_security
- account-financial-reporting/account_tax_balance
- account-financial-tools/account_check_deposit
- account-financial-tools/account_journal_restrict_mode
- account-financial-tools/account_lock_date_update
- account-financial-tools/account_move_line_tax_editable
- account-financial-tools/account_move_post_date_user
- account-financial-tools/account_usability
- account-invoicing/account_invoice_crm_tag
- account-invoicing/account_invoice_refund_link
- account-invoicing/account_invoice_triple_discount
- account-invoicing/portal_account_personal_data_only
- account-reconcile/account_statement_base
- crm/crm_project_task
- crm/crm_stage_probability
- delivery-carrier/delivery_package_number
- dms/dms
- e-commerce/website_sale_require_legal
- knowledge/document_knowledge
- manufacture/mrp_subcontracting_purchase_link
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
- reporting-engine/report_qweb_element_page_visibility
- reporting-engine/report_qweb_parameter
- reporting-engine/report_xlsx
- reporting-engine/report_xlsx_helper
- sale-workflow/portal_sale_personal_data_only
- sale-workflow/sale_commercial_partner
- sale-workflow/sale_invoice_frequency
- sale-workflow/sale_order_archive
- sale-workflow/sale_order_line_menu
- sale-workflow/sale_order_split_strategy
- sale-workflow/sale_order_type
- sale-workflow/sale_partner_delay
- sale-workflow/sales_team_security
- server-auth/impersonate_login
- server-backend/base_external_dbsource
- server-backend/base_user_role
- server-tools/base_cron_exclusion
- server-tools/base_view_inheritance_extension
- server-tools/scheduler_error_mailer
- server-tools/tracking_manager
- server-tools/upgrade_analysis
- server-ux/date_range
- server-ux/developer_menu
- server-ux/filter_multi_user
- server-ux/mail_message_destiny_link_template
- server-ux/server_action_mass_edit
- stock-logistics-warehouse/stock_demand_estimate
- stock-logistics-warehouse/stock_warehouse_calendar
- stock-logistics-workflow/stock_account_product_run_fifo_hook
- stock-logistics-workflow/stock_picking_invoice_link
- stock-logistics-workflow/stock_picking_sale_order_link
- stock-logistics-workflow/stock_production_lot_active
- stock-logistics-workflow/stock_restrict_lot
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

### ready-for-upstream-pr → merged-upstream (1)
- account-invoicing/account_invoice_tree_currency

### removed from report (1)
- purchase-workflow/purchase_manual_delivery

### todo → claimed-by-others (1)
- web/web_widget_popover

### todo → pr-to-fork (21)
- account-invoicing/account_invoice_check_total
- manufacture/mrp_lot_number_propagation
- multi-company/mail_template_multi_company
- pos/pos_sale_order_print
- product-attribute/product_packaging_level
- product-attribute/product_simple_seasonality
- reporting-engine/report_footer_html
- sale-workflow/sale_discount_display_amount
- sale-workflow/sale_order_lot_selection
- server-tools/excel_import_export
- server-tools/odoo_test_xmlrunner
- server-ux/multi_step_wizard
- social/mail_activity_reminder
- social/mail_composer_cc_bcc
- social/mail_layout_force
- social/mail_optional_follower_notification
- social/mail_restrict_follower_selection
- social/mail_tracking_mass_mailing
- stock-logistics-warehouse/stock_quant_manual_assign
- web/web_copy_confirm
- web/web_systray_button_init_action

### todo → ready-for-upstream-pr (3)
- dms/dms_attachment_link
- payroll/payroll
- vertical-hotel/hotel

## Per repo

| repo | todo | skipped-relevancy | claimed-by-others | blocked-by-deps | pr-to-fork | merged-in-fork | ready-for-upstream-pr | merged-upstream |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [account-analytic](account-analytic.csv) | 21 | 0 | 3 | 1 | 2 | 4 | 8 | 1 |
| [account-financial-reporting](account-financial-reporting.csv) | 6 | 0 | 0 | 0 | 0 | 2 | 2 | 1 |
| [account-financial-tools](account-financial-tools.csv) | 19 | 0 | 4 | 4 | 1 | 2 | 15 | 6 |
| [account-invoicing](account-invoicing.csv) | 41 | 2 | 3 | 7 | 2 | 7 | 23 | 5 |
| [account-reconcile](account-reconcile.csv) | 14 | 0 | 2 | 1 | 2 | 0 | 0 | 1 |
| [bank-payment](bank-payment.csv) | 7 | 0 | 10 | 4 | 0 | 0 | 1 | 0 |
| [bank-statement-import](bank-statement-import.csv) | 15 | 0 | 9 | 1 | 0 | 0 | 0 | 0 |
| [commission](commission.csv) | 5 | 5 | 1 | 2 | 0 | 2 | 1 | 0 |
| [connector](connector.csv) | 3 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |
| [connector-telephony](connector-telephony.csv) | 2 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| [contract](contract.csv) | 17 | 0 | 3 | 12 | 0 | 7 | 2 | 0 |
| [crm](crm.csv) | 12 | 0 | 2 | 1 | 0 | 3 | 13 | 2 |
| [delivery-carrier](delivery-carrier.csv) | 36 | 1 | 3 | 16 | 0 | 3 | 9 | 1 |
| [dms](dms.csv) | 2 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |
| [e-commerce](e-commerce.csv) | 11 | 3 | 1 | 12 | 0 | 10 | 31 | 1 |
| [edi](edi.csv) | 10 | 1 | 3 | 20 | 1 | 2 | 2 | 0 |
| [field-service](field-service.csv) | 15 | 1 | 32 | 5 | 0 | 0 | 1 | 0 |
| [geospatial](geospatial.csv) | 3 | 0 | 3 | 6 | 0 | 0 | 1 | 0 |
| [helpdesk](helpdesk.csv) | 24 | 0 | 7 | 9 | 0 | 0 | 0 | 0 |
| [hr](hr.csv) | 13 | 0 | 6 | 10 | 0 | 1 | 9 | 0 |
| [knowledge](knowledge.csv) | 5 | 0 | 5 | 0 | 1 | 0 | 0 | 1 |
| [management-system](management-system.csv) | 21 | 0 | 15 | 2 | 0 | 0 | 1 | 0 |
| [manufacture](manufacture.csv) | 41 | 0 | 6 | 12 | 1 | 0 | 14 | 1 |
| [mis-builder](mis-builder.csv) | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 0 |
| [multi-company](multi-company.csv) | 15 | 0 | 8 | 0 | 1 | 0 | 2 | 0 |
| [partner-contact](partner-contact.csv) | 42 | 2 | 4 | 4 | 1 | 10 | 46 | 6 |
| [payroll](payroll.csv) | 0 | 0 | 1 | 5 | 0 | 0 | 1 | 0 |
| [pos](pos.csv) | 42 | 2 | 5 | 11 | 2 | 1 | 2 | 0 |
| [product-attribute](product-attribute.csv) | 65 | 1 | 7 | 13 | 2 | 4 | 31 | 8 |
| [project](project.csv) | 31 | 1 | 2 | 2 | 1 | 1 | 32 | 9 |
| [purchase-workflow](purchase-workflow.csv) | 61 | 2 | 5 | 14 | 0 | 4 | 40 | 3 |
| [queue](queue.csv) | 3 | 0 | 4 | 0 | 0 | 0 | 1 | 1 |
| [report-print-send](report-print-send.csv) | 4 | 0 | 3 | 2 | 0 | 0 | 0 | 0 |
| [reporting-engine](reporting-engine.csv) | 12 | 0 | 2 | 4 | 2 | 1 | 14 | 4 |
| [sale-workflow](sale-workflow.csv) | 85 | 2 | 9 | 27 | 3 | 20 | 61 | 9 |
| [server-auth](server-auth.csv) | 11 | 0 | 7 | 6 | 0 | 1 | 7 | 1 |
| [server-backend](server-backend.csv) | 11 | 0 | 1 | 0 | 0 | 0 | 4 | 2 |
| [server-tools](server-tools.csv) | 25 | 0 | 5 | 5 | 2 | 1 | 23 | 5 |
| [server-ux](server-ux.csv) | 11 | 0 | 2 | 6 | 1 | 0 | 12 | 5 |
| [social](social.csv) | 39 | 1 | 0 | 16 | 12 | 0 | 3 | 0 |
| [stock-logistics-barcode](stock-logistics-barcode.csv) | 4 | 0 | 3 | 3 | 0 | 0 | 0 | 0 |
| [stock-logistics-warehouse](stock-logistics-warehouse.csv) | 49 | 3 | 4 | 26 | 2 | 2 | 12 | 2 |
| [stock-logistics-workflow](stock-logistics-workflow.csv) | 72 | 2 | 5 | 37 | 0 | 7 | 25 | 5 |
| [timesheet](timesheet.csv) | 17 | 0 | 3 | 3 | 0 | 1 | 9 | 4 |
| [vertical-hotel](vertical-hotel.csv) | 0 | 0 | 5 | 0 | 0 | 0 | 1 | 0 |
| [web](web.csv) | 22 | 1 | 5 | 1 | 5 | 1 | 23 | 13 |
| [website](website.csv) | 23 | 1 | 2 | 2 | 1 | 0 | 5 | 0 |

## Notes from this run

- 2026-12-06 batch (47 existing forks): 25 candidates; 24 migrated with fork PRs, 1 port conflict (hr/hr_employee_calendar_planning: git am conflict in README.rst, needs a manual port).
- First CI pass 24/24 red, mostly from the forks' own 20.0 baseline (modules merged earlier fail pre-commit/tests; fork-only deps such as partner_contact_birthdate are not on PyPI so the install step fails). Repairs only touched `<module>/` files, so they cannot fix the baseline.
- One repair round on 18 modules. Now green and merged into the fork's 20.0: payroll, hotel, dms_attachment_link. The other 21 are still red, mostly from the baseline.
- Needs a human: core 20.0 now ships mail_tracking* (name clash with OCA social), native CC (mail_composer_cc_bcc), no product.packaging (product_packaging_level, product_simple_seasonality), pos_sale order list removed (pos_sale_order_print), and mrp_lot_number_propagation has a serials-design choice.
- Tooling: 20.0 replaced ir.model.access/ir.rule with ir.access and migrate_module.sh does not convert it. diff_stats.py also subtracts historical "pre-commit auto fixes" commits from the ported history, so its buckets are wrong; corrected figures were recorded by hand.
