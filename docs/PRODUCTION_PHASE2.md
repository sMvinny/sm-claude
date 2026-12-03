# Production phase 2: connection record + flows (everything inactive)

Prereqs (done): production Named Credential `QuickBooks_API_Production` authenticated, principal added to `QuickBooks_Integration_Admin`.
Company ID is set in `force-app/qb-env/production/customMetadata`. Flows in `force-app/qb-env/production/flows` are Draft, so deploying them creates INACTIVE flows. Nothing runs and no schedule starts until you activate.
Always deploy by path (never all of force-app). Run from `~/scaleMattersProject` as `scaleMattersProdAdmin`.

## 1. External Service + company ID setting
Validate (changes nothing):

    sf project deploy start --dry-run --target-org scaleMattersProdAdmin \
      --source-dir force-app/qb-env/production/externalServiceRegistrations \
      --source-dir force-app/qb-env/production/customMetadata

If it passes, run the same command without `--dry-run`.

## 2. Flows (inactive)
The flows reference the External Service, so step 1 must be deployed for real first.

    sf project deploy start --dry-run --target-org scaleMattersProdAdmin \
      --source-dir force-app/qb-env/production/flows

If it passes, run the same command without `--dry-run`. Paste both outputs.

## 3. Activate, in this order (Setup > Flows, open each, Activate)
1. sMI_QuickBooks_Customer_Sync, sMI_QuickBooks_Invoice_Sync, sMI_QuickBooks_Payment_Sync (autolaunched; activating does not run them)
2. sMI_QuickBooks_Invoice_Link_Account, sMI_QuickBooks_Payment_Link_Account, sMI_QuickBooks_Mapping_Approved_Link, sMI_QuickBooks_Sync_Request_Run
3. First real sync, by hand: create one QuickBooks Sync Request with Sync Type = Customer, check the Sync Log, then Invoice, then Payment.
4. sMI_QuickBooks_Account_Summary
5. Last: sMI_QuickBooks_Nightly_Customer_Sync, Nightly_Invoice_Sync, Nightly_Payment_Sync (these start the schedules; 3:00, 3:20, 3:40 AM ET as the Default Workflow User)

## Notes
- Do not redeploy the permission sets to production from the repo: the repo version lists only the sandbox principal and would drop the production principal access you added by hand.
- Activate in the exact order above; a flow cannot activate before the subflows it calls.
