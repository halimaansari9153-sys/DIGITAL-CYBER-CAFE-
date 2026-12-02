SAIF ONLINE CAFE – SERVICE PORTAL (FRONT-END DEMO)

FILES
- index.html: page structure
- style.css: responsive design
- app.js: demo interactions

HOW TO TEST
1. Extract this ZIP.
2. Open index.html in a browser.
3. Admin demo login:
   Email: admin@saif.local
   Password: Saif@123
4. Retailer demo login:
   Mobile: 9999999999
   Password: Retail@123

IMPORTANT SECURITY LIMITATIONS
This is a front-end demonstration only. It stores demo data in browser localStorage.
Do NOT use it to hold real money, real customer documents, passwords, or production accounts.
A user can inspect/change browser JavaScript and localStorage. GitHub Pages is static hosting and cannot securely:
- authenticate users or enforce admin/retailer roles;
- store authoritative wallet/coin balances;
- verify the ₹10 registration payment;
- securely reset passwords or protect customer uploads;
- process service requests privately.

PRODUCTION ARCHITECTURE
- Host this frontend on GitHub Pages.
- Use Firebase Authentication or Supabase Auth for login and password reset.
- Use Firestore/Supabase database with server-side security rules / row-level security.
- Perform wallet debit/credit and coin changes only in trusted server functions / database transactions.
- Verify UPI payments using a payment gateway webhook on a trusted backend. Never activate a retailer merely because the browser says payment succeeded.
- Store uploaded identity documents in private storage with strict access rules and retention controls.
- Never store plaintext passwords or let admins view them. Admin should trigger a reset flow.

SERVICE REQUESTS
The listed service names are request categories only. The portal does not connect to Bihar government systems, PAN, DL, ration-card or Ayushman databases and does not download official PDFs automatically. Add only authorized API integrations or approved manual processing workflows.

GITHUB PAGES
1. Create a GitHub repository.
2. Upload index.html, style.css and app.js to the repository root.
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select main branch and /(root), then Save.
6. Wait for the published Pages URL.

For production, connect the frontend to a properly secured backend before accepting customers or payments.
