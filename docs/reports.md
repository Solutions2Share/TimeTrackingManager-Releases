# Reports

**Reports** allow you to see at a glance how your week and month are going, including your **Monthly Goal**, your **Billability**, the gaps in your bookings, and how your hours split across **Projects**.

Instead of adding up entries by hand, you'll get a single dashboard that tells you where you stand and what's still missing.

You'll find **Reports** under **Analysis** > **Reports** in the top navigation of **TimeTracking**.

Let's explore each part of the dashboard so you know exactly what you're looking at.

![the full Reports dashboard in the Week period, opened from Analysis > Reports in the top navigation](assets/reports--01-reports-dashboard.png)

# **📅 Choosing the Period**

---

The toolbar at the top of **Reports** controls which data you're looking at.

**1) Previous week / Next week** - The two arrow buttons move the dashboard back or forward by one week. The subtitle under the **Reports** title shows the calendar week and its date range.

**2) Week / Month** - This toggle switches the period. **Week** shows the selected week, while **Month** shows the month that the selected week belongs to.

**3) Today** - Jumps straight back to the current week.

**4) CSV / Excel** - Opens the export menu, see **Exporting Your Week** below.

💡**Even in the Month period, the arrows still move week by week, so you'll reach the previous month by stepping back through its weeks.**

# **🎯 My Monthly Goal**

---

The **My monthly goal** card sits at the top of the dashboard and shows how your logged hours compare to the goal for the month.

The goal comes from your working-time model, so it's your daily target multiplied by the workdays in the month. The footer of the card tells you how many workdays are left and which daily target it's based on.

You'll see a badge reading either **On track** or **At risk**, depending on whether your forecast reaches the goal.

The progress bar marks where you should be today (**Due today**), and the card also breaks the numbers down into:

- **Goal** - The total hours you're aiming for this month.
- **Vs. plan** - How far ahead of or behind the expected progress you currently are.
- **Still needed** - The hours you still need per remaining workday, or **Reached** once you've hit the goal.
- **Forecast** - The hours you'll end the month with at your current pace.

Right next to it, the **Insights this week** card sums up your week in a few short sentences. It covers your **Billability** compared to the previous week, your largest project, the monthly goal forecast and, if today isn't complete yet, how many hours are still missing. When today is short, you can click on **Add entry** to book the missing time directly.

# **📊 Key Figures**

---

Below the hero row, three compact cards give you the headline numbers:

**1) Logged this week** - Your recorded hours, with the change compared to the previous week. In the **Month** period, this card switches to **Logged in** followed by the month name, along with the percentage of the monthly goal you've reached.

**2) Billability** - The share of your hours that are billable, along with how many points you're above or below the target.

**3) Revenue this week** - The revenue your billable hours generated, compared to the previous week.

# **⏱️ Hours Per Day and Heatmap**

---

In the **Week** period, the **Hours logged per day** chart shows one bar per workday, plus any day off where you still booked time.

Each bar shows the hours you've logged against your daily target, colored as **Complete**, **Logged**, or **Missing**. A small tick on the right of each bar shows what you logged on the same day of the previous week.

The header of the chart tells you how many hours are missing and on how many days, or simply shows **All days complete**.

**Days in the future don't count as missing, so you'll only see gaps for today and earlier.**

Click on **Add entry** under any day with a gap to open the booking dialog with that day already filled in.

![the Hours logged per day chart in the Week period, with one day showing a Missing gap and the Add entry link underneath](assets/reports--02-week-gaps.png)

Once you switch to the **Month** period, the chart is replaced by the **Hours heatmap · last 4 weeks**. Each row is a calendar week and each cell is a workday, shaded darker the more hours you've logged on it.

# **🍩 Billability and Team Challenge**

---

The **Billability** card shows a donut chart of your billable and internal hours for the selected week.

A status badge tells you how you're doing against the target:

- **Very good** - You're at least 5 points above the target.
- **On target** - You've reached the target.
- **Below target** - You're under the target.

Underneath, you'll see your **Billable** and **Internal** hours and the **Goal** percentage, with the difference in points.

Next to it, the **Team challenge** card turns timely booking into a friendly competition. The goal is for 95% of all workdays to be fully booked on the same day they happened.

The card shows the team's current percentage against that goal, the days left in the month, and the **Longest streak of complete days** for the top four people. If you're not among them, your own rank appears at the bottom.

💡**Full-day absences such as vacation or sickness don't count against anyone, and only people who've booked at least once in the month take part.**

![the Billability donut card next to the Team challenge card with the streak leaderboard](assets/reports--03-billability-challenge.png)

# **📁 Projects Table**

---

The **Projects · budget & revenue** table lists every project you've booked time on in the selected week, with the following columns:

**1) Project** - The project name. If a project has sub-projects, click on the arrow next to it to show or hide them.

**2) Client** - The client the project belongs to.

**3) Billing** - The hourly rate for billable projects, or **internal** for internal ones.

**4) Budget** - A bar showing how much of the project budget has been used. It turns from green to the accent color at 60% and to a warning color at 85%. Projects without one simply show **no budget**.

**5) Hours** - The hours you've booked on the project this week.

**6) Revenue** - The revenue those hours generated.

**7) Share** - The project's share of your week.

A **Total** row at the bottom adds everything up.

Click on the chart icon (**Open project report**) in a row to jump to the full report of that project. You'll find more on that in the **[Projects](projects.md)** article.

![the Projects · budget & revenue table with one row expanded to show the drilldown panel](assets/reports--04-project-table.png)

# **🔎 Drilling Into a Project**

---

Click on any row in the table to open a drilldown panel underneath it. It's split into three columns:

- **Daily distribution** - How the project's hours spread across the workdays of the week.
- **Tasks** - The tasks you've booked on, with bars showing their relative size.
- **Work items (Azure DevOps)** - The linked **Azure DevOps** work items, or **No linked work items.** if there aren't any. The bottom of this column shows the **Remaining budget** for the project.

Click on the row again to close the panel.

# **📤 Exporting Your Week**

---

In order to work with your bookings outside of **TimeTracking**, click on **CSV / Excel** and choose either **Export as CSV** or **Export as Excel**.

The file contains all of your bookings for the selected week and is named after the calendar week, for instance **zeiterfassung-KW22-2026.xlsx**.

**The export always covers the selected week, even if you've switched to the Month period.**

# **👣 Next Steps**

---

**We recommend starting here:**

- **[Logging Time in the Week View](logging-time-in-the-week-view.md)**
- **[My Team](team.md)**
- **[Service Approval and Billing](service-approval-and-billing.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
