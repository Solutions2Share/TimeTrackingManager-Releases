# TimeTracking in Microsoft Teams

The **TimeTracking** app for **Microsoft Teams** allows you to book your hours, get booking reminders, and let **Microsoft 365 Copilot** propose bookings, all without leaving **Teams**.

This is the same **TimeTracking** you know from the browser, with the same bookings and the same **Projects**. A few things just work a little differently inside **Teams**.

Let's take a look at everything the **Teams** app brings to your day.

# **🎯 The Dashboard Tab**

---

The app adds a single personal tab called **Dashboard**. Once you open it, you land on the **Dashboard** with your **Daily progress**, your **Still open** events, and everything **Booked today**.

No sign-in is needed; **TimeTracking** uses your **Teams** account automatically.

From there, you can reach every other area through the top navigation, including **Time tracking**, **Planning**, **Projects**, and **Analysis**.

**💡 If the app is new to you, check out our [Getting Started in Teams](getting-started-in-teams.md) article first.**

# **👤 Working Inside Teams**

---

Since **Teams** already shows the app's name and your account, **TimeTracking** leaves a few things out of its header:

**1) No brand block** - The **TimeTracking** logo on the left is omitted, so the navigation starts right at the edge.

**2) No user chip** - Your name and picture are hidden on the right. **Signing out is handled by Teams itself; you won't find Sign out in the app.**

**3) Same buttons** - The microphone for **Book by voice**, the gear icon for **Settings**, and the **Book** button all stay where they are.

When you open the app in the **Teams** mobile client or a narrow window, you get the mobile layout with its bottom tab bar. Since there's no avatar menu there either, **Administrators** get a separate gear button for **Settings**.

# **🔔 Booking Reminders**

---

**Booking reminders** allow you to get a gentle nudge in your **Teams** activity feed whenever your hours fall behind.

An administrator turns them on in **Settings > General** with **Send booking reminders in Teams**. They stay off until then.

Here's what you'll receive, all based on German time (Berlin):

**1) Daily reminder** - At 4 pm on your workdays, except Fridays, if you haven't booked enough for today yet.

**2) Morning reminder** - At 9 am on your workdays, if your last workday is still missing hours.

**3) Weekly reminder** - Fridays at 2 pm, listing the days of this week that are still open.

**4) Team summary** - Mondays at 9 am, managers learn how many of their people didn't fully book the previous week.

A day counts as booked once you've reached 80 % of your daily target. Days off, holidays, and absences don't trigger anything.

**Keep in mind that personal reminders only go to people who've booked time in the last 60 days, and only if the app is installed for them.**

You'll also get a notification when a colleague mentions you with @ in a project's **Notes**.

**💡 The reminder texts are currently sent in German, regardless of your language.**

# **🔗 Jumping Straight In**

---

When you click on a notification, **Teams** opens **TimeTracking** right where you need to be:

**1) Daily and morning reminders** - Open the **Calendar** on the day that's missing hours.

**2) Weekly reminder** - Opens the **Calendar** in **Week** mode, starting at your first open day.

**3) Team summary** - Opens **My team** for the previous week.

**4) Mention in a note** - Opens the project's workspace on the **Notes** tab.

The jump happens once per click. If you then move to another tab, the app won't pull you back.

# **🤖 TimeTracking in Copilot**

---

The **TimeTracking** agent allows you to let **Microsoft 365 Copilot** sum up your working day and propose bookings for it.

It looks at your meetings, the emails and chats you wrote, the files you edited, and your **Azure DevOps** activity. Then it groups everything into work blocks and maps each one to a **Project**.

Here's how to use it:

1. Open **Microsoft 365 Copilot** and select the **TimeTracking** agent.

2. Pick a conversation starter, such as **Summarize my day**, or simply ask about a specific day.

3. Review the proposal table with **Project**, service type, time, comment, and source.

4. Correct anything that's off, for instance "move number 2 to another project".

5. Confirm the proposal, and the agent books it in **TimeTracking**.

**The agent never books anything before you've confirmed it.** After booking, it shows your new totals for the day.

You can also ask it how many hours you've booked this week, or have it change or delete an entry. It always asks first.

**Keep in mind that a submitted week is locked, so the agent can't book into it.**

The agent answers in the language you write in. If mail, chats, or files aren't available, it still proposes bookings from your calendar and **Azure DevOps**, and tells you so.

**💡 Using mail, chats, meetings, and files as sources requires a Microsoft 365 Copilot license. Your administrator also needs to allow the TimeTracking agent in the Microsoft 365 admin center.**

# **👣 Next Steps**

---

**We recommend starting here:**

- **[The Dashboard](today-dashboard.md)**
- **[Calendar](calendar.md)**
- **[My Team](team.md)**
- **[Settings](settings.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
