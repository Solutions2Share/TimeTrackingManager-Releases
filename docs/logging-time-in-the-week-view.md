# Logging Time in the Week View

The **Week** view allows you to log a whole week of time in a single timesheet, with one row per project and one column per day.

It's the fastest way to fill in recurring work, add comments to individual bookings, and submit your week once everything's in place.

Let's go through the **Week** view step by step, from finding your way around the grid to submitting the finished week.

![the Week sub-tab under Time tracking showing the toolbar, the timesheet grid with several project rows, the Daily total footer and the Suggestions for today rail](assets/logging-time-in-the-week-view--01-week-grid.png)

# **🧭 Opening the Week View**

---

Navigate to **Time tracking** > **Week** in the top navigation of **TimeTracking**.

**Time tracking** opens the **[Calendar](calendar.md)** by default. Once you've opened the **Week** view, the **Time tracking** tab remembers it and takes you straight back there next time.

If you've bookmarked the old day view from an earlier version, it now opens the **Calendar** instead.

# **🗓️ Navigating Between Weeks**

---

The **toolbar** shows the **calendar week**, its date range and the year. Click on the arrows (**Previous week** and **Next week**) to move, and click on **Today** to jump back to the current week.

On the right side of the **toolbar**, you'll find two meters that keep you on track:

**1) Week** - Your booked hours against your weekly target, with a progress bar.

**2) Billable** - The billable share of your week as a percentage, along with the billable hours beneath it.

# **📋 Reading the Grid**

---

The **grid** has a **Project / Service type** column, one column per day from Monday to Sunday, and a **Total** column on the far right.

Today's column is highlighted, and weekend columns are shaded. If you're absent on a given day, for instance on a public holiday, the absence shows up right under the date.

Each row represents one combination of project, **Service type** and work item. The row label shows:

**1) Project name** - With a coloured stripe in the project's colour.

**2) internal** - A badge for projects that aren't billable.

**3) Billable / Non-billable** - A chip on billable projects that lets you switch the billability of the row's bookings for this week.

**4) Work item** - The linked **Azure DevOps** work item number, if there is one.

**5) Subline** - The **Service type** and the client.

Your favourite projects appear as rows marked with a star, even before you've booked anything on them, so you can type hours straight in.

The **Daily total** row at the bottom shows each day's hours with a small bar against your daily target, and the week's total in the last cell.

# **✏️ Entering Hours**

---

Here's how you can log time directly in the grid:

1. Click on a cell in the row and day you'd like to book.

2. Type the number of hours, for instance **1,5**. The hint below the grid suggests a comma for decimals, but **1.5** works just as well. A single cell holds up to 24 hours.

3. Press **Enter** to save, or **Escape** to cancel. Clicking somewhere else also saves the value.

To change a booking, simply click on the cell and type the new value. Setting a cell to **0** doesn't just empty it; it deletes the booking behind it.

If you'd rather book a specific time window, hover over a cell and click on the small clock icon (**Book time range**). The **Book time** dialog opens with the row's project, **Service type**, work item and day already filled in.

To book a project that doesn't have a row yet, click on **Add row** below the grid. The **Book time** dialog opens for the week you're viewing, and the new booking appears as a row once you've saved it.

💡**Several plan tasks can share one cell. In that case, TimeTracking asks you to edit them one by one from the Dashboard instead of in the grid.**

If the grid is empty, you'll see **No bookings yet this week.**, and you can start with the header **Book** button or **Add row**.

# **💬 Adding Cell Comments**

---

Cell comments allow you to attach a short note to an individual booking, for instance to explain what a meeting was about.

1. Hover over a cell that already has a booking.

2. Click on the speech bubble icon in the corner (**Add comment**, or **Edit comment** if a note exists).

3. Type your note into the **Note for this booking…** field.

4. Click on **Save**, or click on **Cancel** to discard your changes.

Cells with a comment show the icon permanently, so you can spot them at a glance.

**Once the week is submitted, comments become read-only. You can still open them, but you'll only see a Close button.**

![the comment popover open on a Week grid cell with a note typed in and the Cancel and Save buttons](assets/logging-time-in-the-week-view--03-cell-comment.png)

# **✨ Booking Calendar Suggestions**

---

The **Suggestions for today** rail on the right lists up to four of today's calendar events that you haven't booked yet. It always shows today, whichever week you're looking at.

Each card shows the event title, its time and duration, plus one of three states:

**1) Match** - The project was detected with confidence. Click on **Book** to book the event in one click.

**2) Tentative project** - The project name appears with a question mark. Click on **Choose project** to open the **Book time** dialog with that project pre-selected, then confirm it.

**3) No project** - Click on **Choose project** to open the **Book time** dialog with the event's time and title filled in, and pick the project yourself.

Once booked, the hours show up in the grid and in the toolbar meters straight away.

If there's nothing left to book, you'll see **No open calendar events for today.**

💡**To learn how TimeTracking detects projects for your events, check out our [Calendar](calendar.md) article.**

# **📤 Exporting Your Week**

---

Click on **Export** in the **toolbar** and select either **Export as CSV** or **Export as Excel**. You'll see **Download starting** once the file is on its way.

# **✅ Submitting Your Week**

---

Submitting your week tells **TimeTracking** that your timesheet is complete, and it locks every booking in that week.

1. Check your hours in the **Daily total** row and the **Week** meter.

2. Click on **Submit week** in the **toolbar**.

3. A confirmation appears, and the toolbar now shows a **Submitted** badge.

**Once a week is submitted, you can't add, edit or delete bookings in it from anywhere in TimeTracking, including the Dashboard, the Calendar and the Book time dialog.**

The hint under the grid changes to **This week has been submitted and is locked.**, the cells become read-only, and **Add row** is disabled.

If you spot a mistake, click on **Reopen week** next to the **Submitted** badge. The week unlocks straight away, and you can submit it again once you've made your changes.

# **👣 Next Steps**

---

Now that your week is under control, you can book meetings straight from your calendar or keep an eye on your day.

**We recommend starting here:**

- **[Calendar](calendar.md)**

- **[The Dashboard](today-dashboard.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
