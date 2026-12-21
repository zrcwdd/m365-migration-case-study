# Moving a company onto Microsoft 365

A short case study of a project I ran as a freelance consultant for a trading and
logistics company. The client's name and technical details are left out on purpose.

## The situation

The company's email had grown up informally around a single provider. It needed
proper accounts for named staff, shared addresses for teams such as operations and
finance, and a setup that would keep working when someone left.

## What I did

- **Tenant and Exchange Online:** set up the tenant, licences and admin roles, and
  connected the company's domain.
- **Shared mailboxes:** gave each person their own account, with shared mailboxes for
  team addresses. Nobody shares a password, and access survives staff changes.
- **Mailbox migration:** moved every mailbox's existing mail across over IMAP, with its history.
- **Email security:** set up SPF, DKIM and DMARC, so other mail systems can check that
  a message really came from the company.
- **Staff manual and templates:** wrote a staff manual for the company's operations
  tracking spreadsheet, and made branded Outlook templates.
- **Support:** answered day-to-day questions and fixed account and access problems
  during the switch.

## How I checked it worked

- Confirmed that the DKIM record was live and that outgoing mail was being signed.
- Checked that migrated mail had arrived with its full history.
- When a mail-flow problem appeared after the switch, worked through the DNS records
  and settings one by one, then took the findings to Microsoft Support, and it was
  resolved.

## What I'd do differently

- **Test mail flow with one pilot mailbox first.** The problem I hit only showed up
  after the switch.
- **Set a cut-off date for the old mailbox.** It stayed in daily use during the move,
  which made it harder to finish cleanly.
- **Give staff a one-page email guide before day one,** so the common questions are
  answered before they come up.

## Screenshots

Client details are covered with black boxes.

![Domain records page in the Microsoft 365 admin center, with the MX, TXT and CNAME records all marked OK](screenshots/dns-records.png)

_The DNS records that route mail, approve senders (SPF) and connect Outlook, all showing OK._

![Shared mailboxes page in the Microsoft 365 admin center, listing three mailboxes](screenshots/shared-mailboxes.png)

_Three shared mailboxes for team addresses, so nobody has to share a password._

![Migration endpoints panel in the Exchange admin center, with one IMAP endpoint](screenshots/imap-endpoint.png)

_The IMAP connection used to bring the old mail across._
