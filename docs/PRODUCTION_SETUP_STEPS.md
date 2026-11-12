# Production setup steps (you do these; Claude prepares the files)

Names below are used by the files in `force-app/qb-env/production`. If you pick different names, tell Claude before phase 2.

| Thing | Name to use |
|---|---|
| Intuit app | ScaleMatters Salesforce Sync (production keys) |
| External Auth Identity Provider | QuickBooks_OAuth_Production |
| External Credential | QuickBooks_Online_Production |
| Principal | QuickBooks_Production_Principal |
| Named Credential | QuickBooks_API_Production |
| Named Credential URL | https://quickbooks.api.intuit.com |
| Scope | com.intuit.quickbooks.accounting |

## A. Intuit: production keys
1. Sign in at developer.intuit.com with the account that owns the sandbox app. Open the app (Dashboard).
2. Complete and submit the App assessment questionnaire (App settings). Intuit estimates 30-40 minutes. Production keys stay blocked until it is submitted and Intuit is satisfied. Check Intuit's current requirements for privacy policy / EULA URLs.
3. When approved, open the app's Production keys page. Copy the production Client ID and Client Secret (different from the development keys the sandbox uses).
4. In Production settings, add the redirect URI shown by Salesforce in step B1 (production redirect URIs must be https).

## B. Salesforce production: connection
1. Setup > Auth. Providers/External Auth Identity Providers: create `QuickBooks_OAuth_Production` (same type and settings as the sandbox one `QuickBooks_OAuth_Sandbox`, with the production Client ID/Secret). Copy its Callback URL into Intuit (A4).
2. Setup > Named Credentials > External Credentials: create `QuickBooks_Online_Production`, Authentication Protocol OAuth 2.0, identity provider = the one from B1, scope `com.intuit.quickbooks.accounting`. Add Principal `QuickBooks_Production_Principal` (Named Principal).
3. Add Named Credential `QuickBooks_API_Production`: URL `https://quickbooks.api.intuit.com`, external credential = B2, generate authorization header on.
4. On the External Credential principal, click Authenticate and sign in to the REAL QuickBooks company as an admin.
5. Grant the principal to your permission set: add `QuickBooks_Online_Production - QuickBooks_Production_Principal` to `QuickBooks_Integration_Admin` (External Credential Principal Access). The Default Workflow User has that set.
6. Find the real company ID (realm ID) and give it to Claude (it is in the QuickBooks account settings; check Intuit's help if unsure).

## C. Then Claude prepares phase 2 (flows, inactive) for another dry run.
