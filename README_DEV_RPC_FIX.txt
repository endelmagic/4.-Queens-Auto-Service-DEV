QUEEN'S AUTO SERVICE — DEV RPC FIX

This is a DEV-only compatibility migration for the test Supabase project:
uzflzteohknpqcvfiyep

1) In Supabase Dashboard, open SQL Editor for the DEV project only.
2) Open supabase/migrations/004_erp_dev_rpc_bootstrap.sql from this package.
3) Copy the ENTIRE SQL file contents into SQL Editor and click Run.
4) Wait for "Success. No rows returned".
5) Push the package contents to the DEV GitHub repository (overwrite the matching files).
6) Open the GitHub Pages DEV URL and hard-refresh with Ctrl+F5.

IMPORTANT TEST LIMITS:
- This migration intentionally opens CRUD access on the DEV ERP tables to anon/authenticated
  so the browser-only test build can be exercised. This is NOT suitable for production.
- Use synthetic test records only. Do not enter real customer, employee, payment, or business data.
- Never run this migration on production project pconikktqddnusixlslf.
- load_since does not report hard-deleted rows because this package has no tombstone table;
  full reload remains the recovery path for deletions.
- inv_ops_ready returns false so inventory uses the existing regular row-save fallback.
- device_ping is a DEV heartbeat stub only; it is not a production device-approval/security system.
