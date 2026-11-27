# Calendar

**English** · [Deutsch](Kalender-de)

The menu item **Calendar** (directly below the dashboard) shows all open deadlines in Infravo together with your own events. Everyone only sees the areas they may read anyway; without read permission on at least one area the page is locked.

## Views

- **Month:** a Monday-to-Sunday grid over six weeks. Each day shows at most three entries, then "+n more"; clicking it opens the list view for that day. Today is highlighted, overdue deadlines are red, and events spanning several days appear on each of their days.
- **List:** six weeks from the selected day, grouped by day, with kind, title, detail (e.g. supplier or device) and time.
- **Controls:** back, forward, "Today", switching between month and list, and a filter by area with a legend. View, date and filter are part of the address, so you can share a view as a link.
- Clicking an entry opens the related record.

## What the calendar shows

| Area | Entries |
| --- | --- |
| Events | Own events (see below) |
| Tasks | Due dates of open tasks |
| Contracts | Notice deadline (active contracts) and contract end (active and terminated) |
| Devices | End of warranty and support (except retired devices) |
| Software | License expiry; KEV deadlines (CISA) of CVEs with open matches |
| Documents | Payment due date and early payment discount for invoices, review date, validity of quotes (open approvals only) |
| Procurement | Needed-by date of open requests; requesters only see their own |
| Expenses | Due date of expected expenses that are not paid yet |
| Directory | Expiry of AD accounts (converted to local time) |

Completed, cancelled, ended or retired items do not appear.

## Own events

Events have a title, a category (Maintenance, Audit, Training, Appointment, Other), a start and optionally an end, optional times (without a time the event is all day), a location, a description and optionally a device.

- **Create:** "Create event" in the header, or click a day in the month view (the date is then prefilled).
- **Edit:** clicking an event opens a window to edit it; "Details" leads to the detail page with the change history.
- **Manage:** "Manage events" shows all events as a table.
- **Permissions:** `ViewAny`, `View`, `Create`, `Update`, `Delete` on `CalendarEvent`. On update, every role with a given permission on tasks gets the same permission on events.

## Subscription in Outlook (ICS)

Under **Subscribe → Create subscription link** you get a personal link that is shown only once. In Outlook, add it under *Add calendar → Subscribe from web* (other calendar apps that support ICS subscriptions work the same way).

- The subscribed calendar contains the same entries you see in the calendar, from 90 days in the past to 365 days in the future. Descriptions of own events are not included.
- The link works without signing in. Treat it like a password. A new link invalidates the old one, and **Revoke subscription link** turns it off. Infravo only stores a hash of the link; creating it is recorded in the audit log.
- The link stops working as soon as the subscription feature is turned off or the user no longer has access to the panel.
- Administrators turn the feature on and off under **Settings → General → Allow calendar subscription for Outlook** (default: on).
- Outlook refreshes subscribed calendars at its own intervals, usually every few hours.
- Entries in the subscription use the user's language.
