# Using TimeTracking on Mobile

**TimeTracking** allows you to log your hours from your phone, including **Calendar** meetings, a **Live Timer**, and spoken bookings through **Book by voice**.

There's no separate app to install. The **TimeTracking** web app and the **TimeTracking** tab in **Microsoft Teams** switch to a dedicated mobile layout on their own once the screen gets narrow enough.

Let's explore the mobile layout screen by screen so you know exactly where everything lives.

# **📱 Switching To Mobile**

---

**TimeTracking** shows its mobile layout whenever the window is narrower than 768 pixels.

That covers almost every phone, and it also applies if you shrink a desktop browser window that far.

You don't need to change any setting. If you rotate your phone or resize the window, the layout switches back and forth on the spot.

💡**The mobile layout focuses on booking and reviewing time; cell editing in the Week View stays on the desktop layout.**

![the TimeTracking web app at phone width on the Dashboard tab, showing the greeting header, the hero card and the bottom tab bar with the raised microphone button](assets/using-timetracking-on-mobile--01-mobile-shell.png)

# **🧭 Navigating The App**

---

The bottom tab bar holds your main destinations, with a raised microphone button in the middle.

**1) Dashboard** - Your start screen with today's progress, the timer and open calendar events.

**2) Calendar** - This week's meetings, ready to be assigned and booked.

**3) Projects** - All projects you can see, with their budgets and reports.

**4) Approval** - The mobile **Service approval** screen. You'll only see this tab if you're allowed to mark bookings as billable.

**5) Microphone button** - Opens **Book by voice** from any tab.

On every screen except the **Dashboard**, the header also gives you a chart icon that opens **Reports** and a **+** button that opens the **Book time** sheet.

Select your avatar to open the account menu, where you'll find **Sign out**. If you're an **Admin**, the same menu also contains **Settings**.

**Inside Microsoft Teams, the avatar and Sign out are hidden since Teams handles your account; Admins get a gear button for Settings instead.**

# **🎯 Using The Dashboard**

---

The **Dashboard** greets you by name and shows how far along you are with today's target.

The hero card displays your booked hours against the daily target, how much is still open, and your billable share. Once you've reached the target, it turns into a **Today complete** card with your **Bookings**, **billable** share and **Balance**.

Select the **This week** strip to open your week, where each weekday shows whether it's **fully booked**, **open** or **off**.

Here's how you can use the **Live Timer**:

1. Select **Start timer** to start tracking.

2. Switch the project with the chips below the timer if you'd like to track something else. Your favorite projects come first.

3. Select **Stop timer** once you're done. The **Book time** sheet opens with the elapsed time already filled in.

4. Check the details and confirm the booking.

**The timer only resets once the booking has been saved, so closing the sheet doesn't lose your time.**

The **From your calendar** section lists today's meetings that aren't booked yet. Select **Book** to book a meeting with a recognized project straight away, or **Book all** to book every recognized meeting at once.

If a meeting shows **Project unclear**, select it to open the **Book time** sheet with the meeting details filled in, or select **Ignore** to dismiss it.

Below that, **Booked today** lists everything you've logged so far, and **Add** opens the **Book time** sheet.

![the mobile Dashboard at phone width with a running Live Timer, the project chips below it and the From your calendar list](assets/using-timetracking-on-mobile--02-dashboard-timer.png)

# **📅 Booking From The Calendar**

---

The **Calendar** tab shows your **Outlook** meetings for the current week, one weekday at a time.

Use the arrows to move between weeks and the day picker to switch days. A dot marks days that still have open events.

The status row tells you how many events are **booked** and how many are still **open**. **TimeTracking** only reads your calendar; it never changes your meetings.

1. Select **Book** on an event that already has a suggested project. You'll see a **Match** label when the project was recognized from the meeting.

2. Select **Assign** on an event without a project. The **Assign project** sheet opens, with the suggested project marked as **Suggestion** and favorites marked with a star.

3. Choose a project, then select **Book** on the event.

4. Select **Book all suggestions** to book every open event of that day that already has a project.

Calendar bookings use the meeting's real start and end times. All-day events are booked from 09:00 to 17:00.

If you skipped a meeting, select **Didn't attend**. It won't be booked and won't count as open, and you can select **Attended** to undo it.

![the mobile Calendar tab at phone width with the Assign project sheet open over a meeting](assets/using-timetracking-on-mobile--03-calendar-assign.png)

# **🗓️ Reviewing Your Week**

---

The **Week** screen opens from the **This week** strip on the **Dashboard**.

It shows your total hours against the weekly target, a bar for each day, and one card per project with its hours across the week.

**The mobile Week screen is read-only.** You'll add or change hours through the **Book time** sheet or **Book by voice**, and you can switch back with **Day**.

# **📂 Viewing Projects**

---

The **Projects** tab lists one card per project with its client, members, budget bar and status.

Sub-projects sit directly beneath their parent project, and projects without a budget simply show the tracked hours.

Select a project to open its report. You'll see the budget usage, **Booked hours**, **Revenue so far**, **Weekly tracking**, the hours by service type, and the team list.

If you manage the project, a **Service approval** button at the bottom takes you to that project's approval screen.

# **✅ Approving Billable Hours**

---

The **Approval** tab allows you to review this week's bookings on a project and decide which ones get billed.

1. Select the project row at the top and pick a project from the **Choose project** sheet.

2. Check the totals for **Total bookings**, **Billable** and **Resulting revenue**.

3. Use the toggle on each booking card to **Mark as billable** or **Mark as non-billable**.

The change is saved right away. Bookings on internal projects can't be marked as billable.

![the mobile Approval tab at phone width with the project picker, the totals and booking cards with billable toggles](assets/using-timetracking-on-mobile--04-approval.png)

# **📊 Checking Reports**

---

Select the chart icon in the header to open **Reports**. On the **Dashboard**, you'll find **Reports** in the account menu instead.

The mobile **Reports** screen shows this month's hours, **Revenue this week**, **Monthly goal forecast** and **Billability**. It also includes the **Month progress** bar, this week against the previous week, a breakdown by project, and **Team billability**.

Select a project in the breakdown to open its report.

# **⏱️ Booking Time Manually**

---

The **Book time** sheet slides up from the bottom whenever you select **+**, **Add**, or book a timer or an unclear meeting.

Here's how you can book time with it:

1. Select a suggestion under **Quick book** if one of today's meetings fits.

2. Choose a **Project** and, if needed, a **Service type**, a **Task** and an **Azure DevOps work item**.

3. Pick the **Day** from Monday to Friday of the current week.

4. Switch between **Duration** and **Time range**. Select a preset such as **1 h** or type your own value, or enter **From** and **To**.

5. Add a **Note** if you'd like, then select the **Book** button at the bottom.

**If the week has already been submitted, you'll need to reopen it before you can book more time.**

![the Book time sheet at phone width with Quick book suggestions, project, day buttons and duration presets](assets/using-timetracking-on-mobile--05-book-sheet.png)

# **🎙️ Booking By Voice**

---

**Book by voice** allows you to describe your day out loud and turn it into bookings.

1. Select the microphone button in the tab bar.

2. Select the large microphone (**Start recording**) and speak. For instance, say "Two hours on the cloud migration, then one hour on the website relaunch".

3. Select **Stop & analyze** once you're done. **TimeTracking** shows the **Transcript** and lists the **Detected bookings**.

4. Switch off any draft you don't want, then select the button at the bottom to book the rest.

Voice bookings are saved for today. The app listens in English or German, matching your app language.

**Voice booking needs microphone access in your browser and works best in Chrome or Edge.** If your browser lacks speech recognition, **TimeTracking** tells you so, unless your organization has enabled server transcription.

# **👣 Next Steps**

---

**We recommend starting here:**

- **[The Dashboard](today-dashboard.md)**
- **[Calendar](calendar.md)**
- **[Service Approval and Billing](service-approval-and-billing.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
