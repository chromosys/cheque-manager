# Privacy Policy — Cheque Manager by ChromoSys

Developer: **ChromoSys**
App: **Cheque Manager** (Android)
Contact: chromosys001@gmail.com
Last updated: 27 December 2026

Cheque Manager helps you record and track cheques you issue and
receive. This policy explains what data the app collects, why,
where it is stored, who it is shared with, and how you can
delete your account and data.

## 1. Data we collect

| Data | What it includes | Why |
|---|---|---|
| Account data | Your email address and password, handled by Neon Auth. Email verification and password-reset codes are sent to your email address. | To create and secure your account and let you sign in. |
| Cheque records you enter | Vendor name, amount, cheque number, dates, bank account, cheque type (incoming/outgoing) and status (pending/cleared/bounced/cancelled), cleared date/reference, and any notes you add. | To store, sync and display your cheque records across your sign-ins. |
| Bank accounts you enter | Bank name, account number, label, active/inactive state and currency. | To assign cheques to accounts and show per-account, per-currency totals. |
| Business information you enter | Business name, address, phone number and reminder settings. | To show on reports you generate (for example PDF reports). |
| Support messages | If you use Contact Us, the app opens your own email app with a draft. The message is sent by you, from your email account, to chromosys001@gmail.com. | To answer your support request. |

We do **not** collect your location, address book, call logs,
messages, health data, or device advertising ID. If you choose
a party WhatsApp number with the system contact picker, only
that one number is returned to the app and stored on your
device for that party; the contact name and the rest of your
address book are not read or uploaded. Opening WhatsApp shares
the message and number with WhatsApp at your direction. The
current build of the app contains **no advertising and no
analytics** and includes no third-party advertising or
analytics SDKs. If that ever changes, this policy will be
updated before the changed version is released.

The decision dashboard and cashflow graph are calculated from
the cheque and bank-account records above. They collect no
additional data. The app also checks GitHub for a newer app
version; that check sends no cheque, account or business data.

## 2. Data that stays on your device only

**Cheque photos stay on your device only.** Photos you attach
to a cheque are stored locally on that device, are never
uploaded to Neon or to ChromoSys, and are not available on
other devices. Party WhatsApp numbers, reminder settings,
Contact Us drafts/attachments and the app's local cache are
also stored on the device only. A backup file you export can
contain cheque, business, photo and party-number data, so keep
it somewhere safe. Deleting the app, or clearing its storage,
deletes this on-device data; we cannot recover it.

## 3. Where synced data is stored and how it is protected

- Account, cheque, bank-account and business data are stored
  with **Neon** (PostgreSQL database and Neon Auth) in the
  **Singapore** region.
- Data is sent over **HTTPS** (encrypted in transit).
- Database row-level security (RLS) restricts each account so
  a signed-in user can access only their own records.
- Your password is processed by Neon Auth for sign-in;
  ChromoSys does not receive or store your password in readable
  form. Never send your password to us by email — we will
  never ask for it.

## 4. Sharing

We do not sell your data. We share data only with the service
providers needed to run the app — Neon, for authentication and
database hosting as described above, and the email service used
to send verification and password-reset codes — and only so
they can provide that service. Your cheque and business data
are never provided to advertising networks. We may disclose
data if required by law.

## 5. Retention

- Account, cheque, bank-account and business data are kept
  while your account exists, so the app can sync and display
  them.
- When you delete your account (section 6), your account and
  its synced records are deleted from the live database.
  Limited backup copies held by our hosting provider may remain
  until they are overwritten in the provider's normal backup
  cycle; they are not used for any other purpose.
- Support emails are kept only as long as needed to handle
  your request and keep a record of it.
- On-device photos, reminder settings and cache remain until
  you delete them in the app, clear app storage, or uninstall
  the app.

## 6. Deleting your account and data

You can delete your account in the app: **Settings → Danger
Zone → Delete account**, then enter your password and type
DELETE. You can also request deletion by email at any time:
email chromosys001@gmail.com from the email address on your
account, with the subject "Delete my Cheque Manager account".
After we verify the request comes from the account holder, we
delete the account and its synced cheque, bank-account and
business records. Deletion is permanent and cannot be undone.
Photos and other on-device data are on your device only, so
delete them in the app or uninstall the app to remove them.

Note: "Delete All Data" inside the app deletes cheque records
and pictures but keeps your account and business information;
it is not account deletion.

## 7. Your choices

You can view and edit your cheque and business information in
the app at any time. You may also email
chromosys001@gmail.com to ask what account data we hold about
you, to correct it, or to delete it.

## 8. Children

Cheque Manager is a business finance tool and is not directed
at children.

## 9. Changes to this policy

If we change this policy, we will update this page. Material
changes to what data is collected will be reflected here
before the version that makes the change is released.

## 10. Contact

ChromoSys — chromosys001@gmail.com
