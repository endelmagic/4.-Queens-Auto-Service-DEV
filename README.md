# Queen's Auto Service — Isolated Customer Booking Integration (DEV1)

This is a separate development copy. It does not overwrite the live ERP project or its production database.

## Included
- ERP front-end snapshot based on the available Queen's Auto Service Stage 12 source (`index.html`).
- Customer app Stage 3 (`customer-app/index.html`).
- Existing test customer-app schema SQL copied unchanged to `supabase/migrations/001_customer_app_test_schema.sql`.
- Owner-controlled feature flag for the Reception navigation item `طلبات تطبيق العملاء`.
- A guarded placeholder screen for the future server-verified booking bridge.

## Current implementation status
The new Reception item and owner on/off setting are implemented in this isolated copy. The screen intentionally does not fetch customer records yet. The current ERP login is an internal staff/password system, not a Supabase Auth identity. Direct browser access to the customer project's tables would bypass the intended staff verification and must not be enabled.

## Required next integration step
Deploy a server-side Supabase Edge Function in the customer TEST project. It must validate the existing ERP staff username/password against the ERP TEST database on the server, enforce `active` and `screens/actions` permissions, then perform only the permitted customer-booking operations using server-side secrets. Never put an ERP service-role key or customer-project service-role key in browser code. The ERP TEST Supabase URL and the Edge Function deployment target must be confirmed before enabling live reads/writes.

## Safe test procedure
1. Create a NEW GitHub repository for this folder; do not push to the live repository.
2. Deploy the customer app only against the customer TEST Supabase project.
3. Configure Edge Function secrets inside Supabase Dashboard (never in this repository or browser JS).
4. Test with a reception employee and the owner. Verify a non-reception user is denied server-side.
5. Only after the security and workflow tests pass should the feature be considered ready for production.

No production credentials are included in this bundle.
