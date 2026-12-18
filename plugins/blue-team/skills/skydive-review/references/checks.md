# Choosing the checks

Select only the sections that match the user's scope. Combine shared checks once and name the provider screens that make each account's instructions specific. If a provider is unknown, have Skydive identify it from the authorized account settings first. Distinguish aliases from separate sign-ins.

## Each email account

- Check recent successful sign-ins, changes to sign-in and recovery methods, and active sessions. Compare device, time zone, and available event details. Record the time range the provider actually shows. Distinguish an added passkey from a sign-in with one.
- List MFA methods, passkey storage providers, trusted devices, and backup options without exposing values. Map which account, device or phone can recover which other account. Look for cycles and shared dependencies. A contact address or primary sign-in name alone does not establish a recovery path. Mark practical availability untested unless demonstrated.
- Inspect connected apps, scopes, app passwords and last use where visible. Check global forwarding and individual rules, including rules that hide security alerts, delegates, send-as identities, and POP or IMAP use. A configured client may be legitimate. Identify its purpose before suggesting removal.
- Where password health summaries are authorized, record compromised, reused and weak entries separately. Prioritize active accounts that control recovery, administration or funds. Never display passwords, export a vault or try credentials. A saved entry may be obsolete. Keep external services outside the review unless separately in scope.

## Provider starting points

| Provider | Relevant views |
| --- | --- |
| Google or Google Workspace | Google Account Security Checkup, recent security activity, devices and third-party connections. Gmail settings for Forwarding, Filters, and Accounts or Accounts and Import. Check Password Checkup only within the agreed scope. |
| Microsoft personal | Microsoft account Security, Recent activity and sign-in methods. Compare the event timeline with available passkey details. Outlook web settings for Rules, Forwarding and mail protocols. Devices and application consents cover different kinds of access. |
| Apple | Apple Account Sign-In & Security, trusted devices, numbers, recovery contacts, recovery key status and app-specific passwords. In iCloud Mail, inspect both Mail Forwarding and Rules. Leave an unavailable access inventory unknown. |
| Other or organizational providers | Use their official security, session, application-consent and mailbox settings. Check the applicable administrator policies only with the relevant access. If a control is unavailable, state what could actually be seen. |

## Only for domains and administration in scope

- **Registrar and DNS.** Distinguish registrar, authoritative DNS host and mail provider. Check the exact domain in the authorized portfolio, including filters and existing delegated access. A missing domain leaves the holding account unresolved. Where visible, inspect transfer lock, renewal, account recovery, MFA and privileged roles. Do not infer who owns the registration from nameservers or mail records.
- **Administrative access.** Check member roles, each visible MFA state, enforcement, social sign-in paths, audit events and recovery. For integrations and API tokens, map owner, purpose, access scope, last use and dependent services using metadata only. Separate a member's legitimacy from their need for privileges and the attribution of individual logins.
- **Mail delivery.** Check the effective mail unit's routing, relays, forwarding maps, delegation policy and actual mailbox grants separately. Record MX, SPF, DKIM selector and signing status, and DMARC policy and reporting. Use the configured selector. Avoid guessing missing records.
- **Evidence for policy changes.** If authorized, compare existing recipient-side authentication headers and aggregate DMARC reports across senders and periods. Record message counts, reporting dates, SPF and DKIM results, alignment with the visible From domain and disposition. A published key or enabled switch cannot establish successful signing for every sender. Inventory legitimate sending services and gaps before suggesting stricter enforcement. Do not send test mail in the audit.

If a quota, expiration or billing warning is visible, identify the affected service and what could stop working, especially recovery mail. Keep any actual outage unconfirmed unless observed.
