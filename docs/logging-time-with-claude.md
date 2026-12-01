# Logging Time with Claude

The **TimeTracking** connector for **Claude** allows you to check your day, book time, and fix bookings just by writing a sentence in a chat. You set it up once, and from then on **Claude** can work with your **TimeTracking** data.

**Claude** uses the same data and the same rights as you do in the app. It only sees and books what you are allowed to see and book yourself.

Let's go through the setup and a typical day with **Claude**.

# **📋 Prerequisites**

---

Before you start, you'll need the following:

- A **TimeTracking** account.
- A **Claude** plan that lets you add custom connectors.
- Access to **AI apps** in your **Settings**. If it is missing, contact support.

# **🔗 Connecting Claude**

---

Connecting takes only a few minutes, and you'll do it only once.

1. Open **Settings** in **TimeTracking** and go to **AI apps**.
2. Click on **Copy** next to the **Connector URL**. The URL is `https://timetracking.solutions2share.cloud/mcp`.
3. In **Claude**, open **Settings**, go to **Connectors**, and click on **Add custom connector**.
4. Paste the URL and confirm.
5. Sign in with your Microsoft account when prompted.
6. On the **Connect TimeManager** page, click on **Allow**.

**💡 You can disconnect Claude at any time. Click on Disconnect next to the app under Connected apps in Settings > AI apps.**

# **🔒 Missing Administrator Consent**

---

If you see the following message, your organization hasn't approved the connector in **Microsoft Entra** yet:

> TimeManager is missing administrator consent. An administrator of your organization must grant the app its permissions (openid, offline_access) in Microsoft Entra. Then restart the connection from your AI app.

You can't fix this yourself. Contact your own IT administrators and tell them about the message. Once they have granted the permissions, start the connection again in **Claude**.

# **🔎 Your Day at a Glance**

---

Start your morning by asking **Claude** how your day looks. It shows your target hours, the hours already booked, and the hours still open. It also lists the entries you have booked and the calendar events you haven't booked yet, each with a suggested project where there is one (`get_day_overview`).

For example, you could write: "What does my day look like today?"

# **🕒 Booking Time as You Go**

---

Whenever you've finished something, tell **Claude** what you did, and it books the time for you (`book_time`).

Each entry needs a project and either a number of hours or a start and end time on the same day. You can also add a **Service type**, a comment, and an **Azure DevOps** work item. If you leave out the **Service type**, the project's default is used.

**Bookings, changes, and deletions in a week that has already been submitted are rejected, so click on Reopen week in the week view of the app first.**

You can book up to 20 entries in one message. They are saved all together or not at all, so a mistake in one entry never leaves you with half a day booked.

**1) Booking a calendar event** - Ask **Claude** to book one of your calendar events (`book_calendar_event`). By default, it uses the times of the event, the suggested project if **TimeTracking** is sure about it (otherwise, name the project yourself), and the event title as the note. All-day events are booked from 09:00 to 17:00, and **Teams** meetings get "Meeting" added to the title and note.

**2) Finding the right project** - If you don't know the exact name, let **Claude** look it up (`list_projects`, `list_work_items`, `list_service_types`). Only active projects are listed, so archived projects can't be booked.

# **✅ Checking and Fixing Your Day**

---

In the evening, ask **Claude** for the overview of your day or your week to spot gaps (`get_day_overview`, `get_week_overview`). Then you can correct an entry (`update_entry`) or remove it (`delete_entry`).

You can only change your own entries. The same lock for submitted weeks applies here (see the note about submitted weeks under **Booking Time as You Go**).

**Claude** normally asks you to approve the action before it deletes an entry. If you described the entry only by its time, **Claude** first checks the project, the note, and the times with you.

# **🧮 Suggestions from Azure DevOps**

---

If your administrator has connected **Azure DevOps** and your projects are linked to it, **Claude** can suggest bookings based on your work there on a given day (`get_ado_activity`). It looks at one day at a time, today by default.

**Without an Azure DevOps connection, the suggestions and the list of work items stay empty.**

# **💡 Good to Know**

---

**1) Time zone** - **Claude** uses the time zone reported by your own **TimeTracking** app. If there is none, the company default is used. To work in a different time zone, say so in your sentence, for example "9 to 10 am New York time".

**2) Archived projects** - They can't be booked, so they don't show up in the project list.

**3) Rights** - **Claude** never gets more rights than you have in the app.

**4) Microsoft 365 Copilot** - If you use **Microsoft 365 Copilot**, you can also use the **TimeTracking** agent. See the Copilot section in [TimeTracking in Microsoft Teams](timetracking-in-microsoft-teams.md).

# **💬 Example Prompts**

---

Here are a few sentences to get you started:

- "What does my day look like today?"
- "Book 2 hours on Project Atlas for the customer workshop."
- "Book my 2 pm calendar event on Project Atlas."
- "Change yesterday's entry from 1 hour to 1.5 hours."
- "Which days this week are still missing hours?"
- "Book 3 hours on Project Atlas as Entwicklung, with the note: API review."
- "Suggest bookings from my Azure DevOps work today."

# **👣 Next Steps**

---

**We recommend starting here:**

- **[Settings](settings.md)**
- **[Calendar](calendar.md)**
- **[Logging Time in the Week View](logging-time-in-the-week-view.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
