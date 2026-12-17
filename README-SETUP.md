# K Digital Hub account + admin dashboard upgrade

## What is included
- The original K Digital Hub website is retained, with an Account link added.
- Worldwide country picker and international calling codes (via intl-tel-input).
- Phone/password account creation with SMS OTP verification.
- Email address attached to the same account; Supabase email confirmation may be required.
- Login by email + password or international phone number + password.
- Email password reset page.
- Separate `admin.html` administrator portal.
- Admin-only registered-user list, verification status, registration date, last login, last seen, daily login chart, active-user count (last five minutes), CSV export.
- `account.html` member landing page.

## Important: backend setup is required
The HTML alone cannot send real SMS messages, store secure user accounts, or protect an administrator dashboard. This package uses Supabase Auth + Database. It is a starter integration and is NOT live until the configuration and provider setup below are completed.

### 1. Create a Supabase project
1. Create a project at https://supabase.com/.
2. In Project Settings → API, copy the Project URL and the publishable/anon key.
3. Put them in `js/config.js`. Never use the `service_role` key in browser code.

### 2. Configure phone SMS
1. In Supabase Authentication → Providers, enable Phone.
2. Configure an SMS provider supported by your Supabase plan/project (for example Twilio) and its credentials in the Supabase dashboard.
3. Set appropriate OTP expiry and rate limits.
4. Test delivery to numbers in several countries before launch; SMS delivery and pricing vary by destination and provider.

### 3. Run the database schema
1. Open Supabase SQL Editor.
2. Run `supabase/schema.sql`.
3. Register your own account through the website.
4. In SQL Editor, promote only your own account to administrator by running:
   `update public.kdh_profiles set is_admin=true where email='YOUR-ADMIN-EMAIL';`
   Replace the email with the exact verified administrator email.
5. Do not create any public admin signup or allow users to set `is_admin`.

### 4. Configure authentication settings
- Set your deployed site URL in Supabase Authentication → URL Configuration.
- Add redirect URLs for `/reset-password.html`.
- Configure email SMTP for reliable confirmation and password reset emails.
- Confirm the email confirmation flow in a test account. Phone verification happens first; email confirmation may be required before email-based login works.

### 5. Deploy
Upload the complete folder while preserving its structure:
- `index.html`
- `account.html`
- `admin.html`
- `reset-password.html`
- `js/config.js`
- `js/auth.js`
- `supabase/schema.sql`

Open `/admin.html` after promoting your administrator account.

## Security and privacy notes
- The admin dashboard is protected by Supabase authentication and database-side admin checks; hiding the URL is not the security control.
- Do not share your Supabase service-role key, SMS provider auth token, or email SMTP password.
- The dashboard displays account contact details only to administrators. Restrict administrator accounts and use strong passwords / MFA.
- “Active” means a heartbeat received within the last five minutes. A browser closing unexpectedly can leave a user marked active until that window expires.
- Login analytics are recorded when the client successfully signs in and calls the database RPC. The database throttles duplicate events for five minutes, but these are product analytics rather than a forensic audit log.
- The existing contact form code has been preserved as supplied, including its current FormSubmit endpoint placeholder. It is separate from account registration.

## Testing checklist
- [ ] SMS arrives for a South African number.
- [ ] SMS arrives for a number in another country.
- [ ] Incorrect and expired OTP codes are rejected.
- [ ] Verified user can log in with phone + password.
- [ ] Verified and email-confirmed user can log in with email + password.
- [ ] Password reset email works.
- [ ] Ordinary user cannot open admin data.
- [ ] Administrator can see users, daily logins, last seen and CSV export.
