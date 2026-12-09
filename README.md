# NOSA Contact Centre CRM: demo

A clickable demo of a contact centre CRM for NOSA, prepared by Cloud Uko (S.I.C Growth (Pty) Ltd t/a Cloud Uko).

**Everything is simulated.** No real calls, SMS or WhatsApp messages are sent, and all people, numbers, dates and references are sample data.


## What changed in v18 (feedback call, 9 Dec 2026)

- **Agents**: no separate inbox. *My leads* lists customers by most recent activity, with flags (Active, Potential, Pending, Overdue, Cancelled, Invalid) and a note. Open a customer to call, chat, email, schedule a call (reminder 10 minutes before, with a summary of the last conversation) or generate a quote.
- **Quotes**: generated from a standard template per course; the supervisor approves before it goes to the customer. Statuses: pending approval, awaiting payment, paid, cancelled.
- **Commission**: admin sets a percentage or fixed amount per paid booking; agents see their balance; admin marks it paid.
- **Supervisor / admin**: *Agents* page (search, live status colours) opens each agent's calls, recordings, WhatsApp, email, SMS, quotes, requests and commission, filtered by today / week / month / year. *Team chat* is the internal inbox for requests and approvals. *Reports* covers quotes, leads, recordings, chats, emails and commission per agent, with PDF download.
- **Settings**: Phone line (VoIP) connection for any SIP provider (e.g. Afrihost, Vuma) and commission rules.
- *What's next* is now a **User guide** per role.

## Open it

- **Online (main link):** https://nosa-contact-centre.vercel.app/ (Vercel, updates automatically on every push)
- **Backup link:** https://lucianozambuko-gif.github.io/Call-center-crm/ (GitHub Pages)
- **Offline:** download `index.html` and open it in Chrome or Edge. It needs no server or install. Without internet it uses a plainer font.

### Switching on GitHub Pages (one time)
Repository **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save**. The link is live after about a minute.

## What the demo covers

| Area | What you can try |
|---|---|
| Calls | Call in through the IVR (with the POPIA recording notice), smart routing, screen pop, live call with recording, wrap-up and outcome |
| In-call tools | Dialpad for any number, hold, add a teammate, transfer to a person, team or outside number, full customer profile without leaving the call |
| Queue | Waiting now, average wait, % answered within 20 seconds, average wrap-up time |
| Missed calls | Automatic WhatsApp, callback added to the auto-dialer |
| Auto-dialer | Power or predictive mode, automatic retry after 2 hours (max 3 tries) |
| WhatsApp | Menu-driven customer journey, booking a course, hand-over to an agent, STOP / START opt-out |
| Journey builder | Admin edits steps, messages and buttons; "Test on phone" runs it on the demo phone |
| Templates | Meta-style template list with Approved / Pending / Rejected, preview, simulated review |
| Leads | Auto-assignment by skill and language, follow-up reminders, full customer timeline |
| Recordings | Searchable transcripts, supervisor quality scoring |
| Roles | Switch between Agent, Supervisor (listen, whisper, join), Manager and Admin |
| Dashboard and reports | Live agent board, calls, missed calls, sales, conversion per agent |

## Quickest way in

Click **Watch it run** in the demo bar: a one-minute automatic tour of the whole journey, from first call to a paid WhatsApp booking.

## Five-minute demo script

The demo also has a built-in **Guide** (in the demo bar at the bottom) with 7 steps and "Show me" buttons.

1. **Call in as customer** → press **1** on the phone → read the "why this call came to you" reasons → **Answer** → pick an outcome → **End call** → **Save**. A WhatsApp summary arrives on the phone.
2. **Call in again → Decline.** The missed-call WhatsApp arrives. Tap Course enquiry → SAMTRAC → Classroom → Book a date → pick a date.
3. **Auto-dialer → Start dialing.**
4. Switch to **Supervisor** → **Listen in** on an agent → try Whisper. Then score a call in **Calls and recordings**.
5. Switch to **Admin** → **WhatsApp journey** → change a button → **Test on phone**. Then type **STOP** on the phone.

**Reset** (the circular-arrow button at the end of the demo bar) puts everything back to the start.

## Next steps after sign-off

The production build connects real telephony and the WhatsApp Business API (NOSA's own account), stores data in a POPIA-compliant database, and replaces the role switcher with real logins.
