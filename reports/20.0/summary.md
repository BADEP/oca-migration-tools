# OCA → 20.0 migration status

Generated 2026-12-25 13:12 UTC · 47 repos · 2153 modules tracked

## Totals

| status | modules |
|---|---:|
| todo | 960 |
| skipped-relevancy | 31 |
| claimed-by-others | 278 |
| blocked-by-deps | 278 |
| pr-to-fork | 44 |
| merged-in-fork | 96 |
| ready-for-upstream-pr | 466 |

## Changes since last run

### blocked-by-deps → claimed-by-others (3)
- e-commerce/website_sale_product_assortment
- e-commerce/website_sale_product_brand
- sale-workflow/sale_partner_primeship

### blocked-by-deps → todo (21)
- contract/contract_sale_mandate
- contract/contract_sale_transmit_method
- contract/product_contract_recurrence_in_price
- contract/product_contract_section
- contract/product_contract_variable_quantity
- delivery-carrier/delivery_purchase_multi_destination
- edi/despatch_advice_import
- edi/purchase_order_import
- edi/purchase_order_ubl
- edi/sale_order_import
- geospatial/web_view_google_map
- manufacture/mrp_workcenter_scrap_reason
- pos/pos_customer_age_warning
- pos/pos_partner_firstname_required
- pos/pos_partner_second_lastname
- product-attribute/product_pricelist_assortment
- product-attribute/product_supplierinfo_import_margin
- sale-workflow/sale_order_product_assortment
- stock-logistics-warehouse/stock_lot_catalog_condition
- stock-logistics-warehouse/stock_picking_product_assortment
- stock-logistics-workflow/stock_move_position

### new candidates (3)
- hr/hr_contract_rate
- project/project_sale_link
- social/mail_message_import_whatsapp

### removed from report (15)
- account-financial-tools/account_move_line_purchase_info
- account-invoicing/sale_credit_note_reversal
- bank-statement-import/account_statement_import_ofx
- bank-statement-import/account_statement_import_online_ponto
- bank-statement-import/account_statement_import_sheet_file
- manufacture/account_move_line_mrp_info
- multi-company/mass_mailing_multi_company
- project/project_task_ancestor
- purchase-workflow/purchase_advance_payment
- purchase-workflow/purchase_line_reassign
- purchase-workflow/purchase_open_qty
- purchase-workflow/purchase_uom_discrete
- sale-workflow/sale_order_line_no_print
- server-tools/sentry
- stock-logistics-warehouse/stock_picking_show_linked

### todo → claimed-by-others (35)
- bank-payment/account_payment_order_return
- contract/contract_mandate
- contract/contract_sale_invoicing
- contract/product_contract
- crm/crm_date_deadline_required
- delivery-carrier/delivery_carrier_option
- delivery-carrier/delivery_multi_destination
- delivery-carrier/delivery_purchase
- geospatial/base_google_map
- management-system/document_page_environment_manual
- management-system/document_page_environmental_aspect
- management-system/mgmtsystem_environment
- manufacture/mrp_finished_backorder_product
- manufacture/mrp_production_push_mto_qty
- multi-company/product_category_company
- multi-company/web_switch_company_favorite
- pos/pos_partner_firstname
- product-attribute/product_assortment
- project/project_stakeholder
- project/project_task_parent_completion_blocking
- purchase-workflow/purchase_order_etd_eta
- purchase-workflow/purchase_order_line_import_sheet_file
- reporting-engine/sql_export_excel
- sale-workflow/sale_order_line_price_lock_by_pricelist
- sale-workflow/sale_quotation_number
- server-tools/base_force_record_noupdate
- server-tools/base_model_restrict_update
- server-ux/base_line_numbering
- server-ux/template_content_swapper
- stock-logistics-warehouse/stock_lot_condition
- stock-logistics-warehouse/stock_quant_reservation_info_mrp
- stock-logistics-warehouse/stock_warehouse_quarantine_location
- stock-logistics-workflow/product_cost_price_avco_sync
- stock-logistics-workflow/stock_picking_split_over_receipt
- timesheet/hr_timesheet_manager_approver

## Per repo

| repo | todo | skipped-relevancy | claimed-by-others | blocked-by-deps | pr-to-fork | merged-in-fork | ready-for-upstream-pr |
|---|---:|---:|---:|---:|---:|---:|---:|
| [account-analytic](account-analytic.csv) | 21 | 0 | 4 | 0 | 1 | 4 | 8 |
| [account-financial-reporting](account-financial-reporting.csv) | 6 | 0 | 0 | 0 | 0 | 2 | 2 |
| [account-financial-tools](account-financial-tools.csv) | 19 | 0 | 3 | 4 | 1 | 2 | 14 |
| [account-invoicing](account-invoicing.csv) | 38 | 2 | 5 | 7 | 2 | 6 | 23 |
| [account-reconcile](account-reconcile.csv) | 14 | 0 | 2 | 1 | 2 | 0 | 0 |
| [bank-payment](bank-payment.csv) | 6 | 0 | 12 | 3 | 0 | 0 | 1 |
| [bank-statement-import](bank-statement-import.csv) | 14 | 0 | 6 | 0 | 0 | 0 | 0 |
| [commission](commission.csv) | 5 | 5 | 1 | 2 | 0 | 2 | 1 |
| [connector](connector.csv) | 3 | 0 | 1 | 0 | 0 | 0 | 1 |
| [connector-telephony](connector-telephony.csv) | 2 | 0 | 1 | 1 | 0 | 0 | 0 |
| [contract](contract.csv) | 18 | 0 | 7 | 7 | 0 | 7 | 2 |
| [crm](crm.csv) | 10 | 0 | 4 | 1 | 0 | 2 | 11 |
| [delivery-carrier](delivery-carrier.csv) | 34 | 1 | 7 | 15 | 0 | 3 | 8 |
| [dms](dms.csv) | 2 | 0 | 0 | 1 | 0 | 0 | 1 |
| [e-commerce](e-commerce.csv) | 14 | 3 | 3 | 11 | 0 | 10 | 31 |
| [edi](edi.csv) | 15 | 1 | 3 | 15 | 1 | 2 | 2 |
| [field-service](field-service.csv) | 16 | 1 | 32 | 4 | 0 | 0 | 1 |
| [geospatial](geospatial.csv) | 3 | 0 | 4 | 5 | 0 | 0 | 1 |
| [helpdesk](helpdesk.csv) | 16 | 0 | 17 | 5 | 0 | 0 | 0 |
| [hr](hr.csv) | 13 | 0 | 6 | 11 | 0 | 1 | 9 |
| [knowledge](knowledge.csv) | 4 | 0 | 5 | 0 | 1 | 0 | 0 |
| [management-system](management-system.csv) | 18 | 0 | 17 | 2 | 0 | 0 | 1 |
| [manufacture](manufacture.csv) | 40 | 0 | 8 | 10 | 1 | 0 | 14 |
| [mis-builder](mis-builder.csv) | 0 | 0 | 0 | 0 | 0 | 2 | 1 |
| [multi-company](multi-company.csv) | 14 | 0 | 7 | 0 | 1 | 0 | 2 |
| [partner-contact](partner-contact.csv) | 40 | 2 | 8 | 2 | 1 | 10 | 43 |
| [payroll](payroll.csv) | 0 | 0 | 1 | 5 | 0 | 0 | 1 |
| [pos](pos.csv) | 44 | 2 | 6 | 8 | 2 | 1 | 2 |
| [product-attribute](product-attribute.csv) | 64 | 1 | 11 | 9 | 2 | 4 | 30 |
| [project](project.csv) | 29 | 1 | 6 | 2 | 1 | 1 | 31 |
| [purchase-workflow](purchase-workflow.csv) | 59 | 2 | 7 | 14 | 0 | 4 | 37 |
| [queue](queue.csv) | 2 | 0 | 4 | 1 | 0 | 0 | 0 |
| [report-print-send](report-print-send.csv) | 3 | 0 | 4 | 2 | 0 | 0 | 0 |
| [reporting-engine](reporting-engine.csv) | 13 | 0 | 4 | 1 | 2 | 0 | 14 |
| [sale-workflow](sale-workflow.csv) | 81 | 2 | 19 | 24 | 3 | 20 | 59 |
| [server-auth](server-auth.csv) | 11 | 0 | 6 | 5 | 0 | 1 | 6 |
| [server-backend](server-backend.csv) | 11 | 0 | 0 | 0 | 0 | 0 | 4 |
| [server-tools](server-tools.csv) | 23 | 0 | 7 | 5 | 2 | 1 | 22 |
| [server-ux](server-ux.csv) | 8 | 0 | 5 | 7 | 1 | 0 | 10 |
| [social](social.csv) | 40 | 1 | 0 | 17 | 12 | 0 | 3 |
| [stock-logistics-barcode](stock-logistics-barcode.csv) | 4 | 0 | 4 | 2 | 0 | 0 | 0 |
| [stock-logistics-warehouse](stock-logistics-warehouse.csv) | 50 | 3 | 7 | 27 | 2 | 2 | 10 |
| [stock-logistics-workflow](stock-logistics-workflow.csv) | 72 | 2 | 8 | 36 | 0 | 7 | 24 |
| [timesheet](timesheet.csv) | 16 | 0 | 4 | 3 | 0 | 1 | 8 |
| [vertical-hotel](vertical-hotel.csv) | 0 | 0 | 5 | 0 | 0 | 0 | 1 |
| [web](web.csv) | 22 | 1 | 5 | 1 | 5 | 1 | 22 |
| [website](website.csv) | 23 | 1 | 2 | 2 | 1 | 0 | 5 |

## Notes from this run

