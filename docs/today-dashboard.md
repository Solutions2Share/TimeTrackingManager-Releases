# The Dashboard

The **Dashboard** allows you to see your whole working day in one place, including your **Daily progress**, a **Live timer**, everything you've **Booked today**, and the calendar events that are **Still open**.

It's the first tab in the top navigation of **TimeTracking**, and you can handle most of a normal day without ever leaving it.

Let's walk through each part of the **Dashboard**, followed by the **Book** and **Book by voice** buttons, which you'll find in the header on every page.

![the Dashboard tab with the Live timer and Daily progress cards on top, Hours heatmap and Booked today below, and the right-hand rail showing Distribution today and Still open](assets/today-dashboard--01-overview.png)

# **🗓️ Moving Between Days**

---

The toolbar shows the selected day with its date and calendar week. Click on the arrows (**Previous day** and **Next day**) to move through your days, and click on **Today** to jump back.

**Daily progress**, **Booked today**, **Distribution today** and **Still open** all follow the selected day, so you can catch up on yesterday without switching tabs.

If you leave **TimeTracking** open overnight, the **Dashboard** moves on to the new day by itself, as long as you were looking at today.

# **⏱️ Using the Live Timer**

---

The **Live timer** card allows you to track time while you work and book it once you're done. Here's how it works:

1. Click on the project field below the timer to open the picker.

2. Type into **Search project, client or work item**, or click on one of the **Recently used** chips to reuse a recent combination.

3. Click on a project in the **Projects** column to highlight it, then select a **Service type** on the right. If the project is connected to **Azure DevOps**, its work items appear under **Azure DevOps · Sprint**, and you can select one of those instead.

4. Optionally, type a short note into **Note (optional)**.

5. Click on the round play button (**Start**). The label switches to **Running**.

6. Click on the same button (**Stop**) once you've finished.

7. Click on the **Book** button next to the note, which shows the hours you're about to book (for instance **Book 2 h**). The **Book time** dialog opens with your project, **Service type**, work item, note and elapsed time already filled in.

8. Check the details and click on **Book**.

The elapsed time is rounded to the nearest tenth of an hour, and you'll always book at least a quarter of an hour.

💡**The timer keeps running when you switch to another tab or reload the page in the same browser, and it only resets once the booking is actually saved. If you cancel the dialog, your tracked time stays put.**

![the Live timer card with the picker open, showing Recently used chips, the Projects column and the Service type column](assets/today-dashboard--02-timer-picker.png)

# **🎯 Tracking Your Daily Progress**

---

The **Daily progress** card shows how close you are to your daily target.

The ring fills with one coloured segment per project, and its centre shows your percentage along with booked hours against the target. Next to it, you'll see how many hours are **still to go** (or **Done** once you've hit the target), a short status message, your **billable** share and the number of **projects** you've booked today.

On a day without a target, such as a weekend or a day of absence, the card shows **Day off** or the absence itself instead.

When some of today's calendar events already have a confident project match, a **Take over** button (for instance **Take over 2 events**) appears under the ring. Click on it to book all of them in one go. The line beneath it tells you whether **That completes your day** or how many hours you'll still need afterwards, for instance **Then 1 h still to go**.

# **📋 Reviewing Today's Bookings**

---

The **Booked today** card lists every booking on the selected day, with the total hours and number of bookings in its subtitle. You can switch between two views:

**1) Calendar** - A timeline of the day with one block per booking. The hatched strip at noon marks the **Break**, and a dashed **Book from** slot (for instance **Book from 14:00**) lets you book the next hour straight after your last booking.

**2) List** - One row per booking, showing the **Service type**, client and note. Projects that aren't billable carry an **internal** badge.

Click on any block or row to open **Edit booking**, where you can change the details and click on **Save**, or click on **Delete** to remove the booking.

The **Distribution today** panel in the right rail breaks the same hours down per project, with the biggest project on top.

![the Booked today card in Calendar view with several booking blocks, the hatched Break strip and the dashed Book from slot](assets/today-dashboard--03-booked-today.png)

# **✨ Booking Open Suggestions**

---

The **Still open** panel in the right rail lists today's events from your **Outlook** calendar that you haven't booked yet. Each card shows the time, duration and title, the detected project (or **No project detected**), any linked work item, and up to three bars that show the confidence of the match.

Here's what each action does:

**1) Book** - Appears when the project match is certain. One click books the event.

**2) Assign** - Appears when there's no project or only a tentative one. It opens the **Book time** dialog with the event's time range and title filled in, so you can confirm or pick the project.

**3) Change** - Opens the same dialog without a project, in case the suggestion is wrong.

**4) Ignore** - The small **X** in the corner marks the event as not attended. It won't be booked and no longer counts as open.

When more than one event has a certain match, a button such as **Book 3 sure suggestions** at the top books all of them at once.

💡**Ignoring an event is permanent until you undo it. You can set it back to Attended from the event in the [Calendar](calendar.md).**

The project suggestions come from your **Matching rules** and earlier bookings. You'll find more on how they work in the **[Calendar](calendar.md)** and **[Settings](settings.md)** articles.

# **📊 Reading the Hours Heatmap**

---

The **Hours heatmap** shows your booked hours for the last 13 weeks, Monday to Friday.

Each column is a calendar week, with its week number on top and its total at the bottom. The darker a cell, the more hours you booked that day, from **Less** to **More**. Today's cell is outlined, and hovering over any cell shows its hours, weekday and week.

The subtitle sums up your total hours, how many days you logged, and your best week. The pill in the corner shows your current streak of logged days in a row; hover over it to see your longest one.

The strip below the title adds four key figures:

**1) Ø / day** - Your average hours per day you logged time.

**2) Avg. utilization** - Your logged hours as a share of your target on those days.

**3) Target met** - The number of days you reached your daily target.

**4) Longest streak** - Your longest run of consecutive logged days.

# **➕ Booking Time Manually**

---

The **Book** button in the header allows you to record time manually from any page of **TimeTracking**.

1. Click on **Book** in the header to open the **Book time** dialog.

2. Choose **Manual**, or switch to **Book onto ticket** if you're booking onto an **Azure DevOps** work item.

3. Select a **Project**. Your favourites appear first. The **Service type** is set to the project's default, and you can change it or select **No service type**.

4. If the project has a project plan, you can also select a **Task**.

5. Optionally, select an **Azure DevOps work item**. In **Book onto ticket** mode, this field is required.

6. Pick the **Day** from the weekday chips, or use the date field to choose any other date.

7. Under **Entry**, either click on a **Duration** chip (or type your own value), or switch to **Time range** and enter **From** and **To**.

8. Optionally, add a **Note** about what you worked on and click on **Book**.

**If the week you're booking into has already been submitted, the dialog tells you so and blocks the booking. Click on Reopen week right inside the dialog to unlock it.**

![the Book time dialog opened from the header Book button, showing Manual and Book onto ticket, Project, Service type, Day chips, Duration chips and Note](assets/today-dashboard--04-book-time-dialog.png)

# **🎙️ Booking by Voice**

---

The microphone button next to **Book** allows you to describe your day out loud and turn it into bookings. Hover over it and you'll see **Book by voice**.

1. Click on the microphone button in the header.

2. Click on **Start recording** and say what you worked on, for instance "two hours of implementation on the cloud migration, then one hour of frontend on the website relaunch".

3. Click on **Stop & analyze**. **TimeTracking** detects the project, **Service type** and duration and creates one draft per item.

4. Review each draft. You can change the project, **Service type**, work item, day and duration, or click on **Remove** to drop a draft. Click on **Record again** if you'd like to start over.

5. Click on **Book** (for instance **Book 2**) to save all complete drafts.

If no service type was recognized, the draft uses the project's default, so what you see is exactly what gets booked.

💡**Voice booking needs microphone access and speech recognition in your browser. If either is missing, TimeTracking shows a notice; we recommend Chrome or Edge, or you can simply book manually.**

# **👣 Next Steps**

---

Now that you know your way around the **Dashboard**, you can book whole weeks at once or work straight from your calendar.

**We recommend starting here:**

- **[Calendar](calendar.md)**

- **[Logging Time in the Week View](logging-time-in-the-week-view.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
