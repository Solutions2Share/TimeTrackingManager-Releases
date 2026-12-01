# My Team

**My team** allows you to see at a glance whether the people who report to you are keeping their time up to date, including how much of their target they've captured, who has gaps, and who hasn't booked in a while.

Instead of chasing everyone individually, you'll know exactly who to nudge and for which days.

Let's explore how to open **My team**, read its figures, and drill down into a single person.

# **📋 Prerequisites**

---

**My team** appears under **Analysis** > **My team** in the top navigation of **TimeTracking**, but only if one of the following applies:

- At least one person reports directly to you.
- You're an **Administrator** or a **Time manager**.

Who reports to whom comes from **Kenjo** if your organization has connected it, or from the **Manager** assigned to each person under **Settings** > **Members**.

💡**If you're expecting to see your team but the tab is missing, ask an Administrator to check the Manager column in the [Settings](settings.md).**

# **🔎 Opening My Team**

---

Navigate to **Analysis** > **My team** to get started.

![the My team page under Analysis, showing the toolbar, the Kenjo banner, the four KPI cards and the Capture per person table](assets/team--01-my-team-overview.png)

The toolbar at the top lets you choose what you're looking at:

**1) Previous / Next** - The arrows move back or forward by one week or month.

**2) Team of** - **Administrators** and **Time managers** can pick whose team to view. Choose **My team**, **Whole tenant**, or any manager from the list (the number in brackets shows their direct reports).

**3) Direct / Incl. sub-teams** - Switches between only your direct reports and everyone further down the hierarchy. This toggle isn't shown in the **Whole tenant** view.

**4) Week / Month** - Switches the period.

**5) CSV** - Downloads the current view as a CSV file.

The subtitle under the title shows the calendar week or month, followed by **evaluated up to yesterday**.

**Today never counts against anyone, so a person who hasn't booked yet this morning won't show up as missing.**

Right below the toolbar, a banner tells you where the team structure comes from. If **Kenjo** is connected, you'll see that team, working hours and absences come from **Kenjo**, along with the time of the last sync. Otherwise, the banner tells you that there's no **Kenjo** data and the hierarchy comes from manual assignments only.

# **📊 Team Figures**

---

Four cards summarize the period you've selected, so you can spot problems before you even open the table:

**1) Team capture rate** - The share of the target hours of your team that have actually been captured.

**2) Missing hours** - The hours still missing, along with the number of workdays without any booking.

**3) People with gaps** - How many people are at least one hour below their target.

**4) No booking for 3+ days** - The people who haven't booked anything for three days or more, listed by first name. If everyone is up to date, you'll see **Everyone books regularly**.

# **👥 Capture Per Person**

---

The **Capture per person** table lists everyone in the selected team. By default, the people with the most missing hours appear at the top.

Click on **With gaps** to show only the people who are behind; once you've followed up with them, click on **All** to see your whole team again.

The table contains the following columns:

- **Employee** - The name of the person. You'll also see which manager they report through and their weekly hours if they differ from 40.
- **Target** - The hours they should have captured.
- **Captured** - The hours they've actually booked.
- **Missing** - The difference between the two.
- **Rate** - Their capture rate as a percentage.
- The day column - Labelled with the weekdays in the **Week** period and **Workdays** in the **Month** period, it shows a row of dots, one per day, colored as **Complete**, **Partial**, **No booking**, or **Absent (Kenjo)**. Today is marked separately as **Today, not counted**.
- **Last booking** - When they last booked time, and how many workdays ago that was.

You can sort the table by clicking on the **Employee**, **Missing**, **Rate**, or **Last booking** column headers.

![the Capture per person table with the With gaps filter active and the day dots legend underneath](assets/team--02-capture-table.png)

# **👤 Viewing a Team Member**

---

Click on any person in the table to open their personal report.

At the top, you'll see who they report to and whether that assignment comes from **Kenjo** or was set manually. The period toggle and arrows work just like on the team page.

Four cards show their **Target**, **Captured** hours, **Missing** hours, and **Capture rate** for the period. If **Kenjo** reports absences, the **Target** card tells you how many days they were absent.

![a team member's report with the four cards, the Bookings by day list, and the Distribution by project panel on the side](assets/team--03-member-report.png)

The **Bookings by day** list walks through every day of the period. Each day carries a status, such as **complete**, the hours still missing, **No booking**, or the absence type from **Kenjo** (for instance **Vacation** or **Sick**). Underneath, you'll see each booking with its service type and description.

On the side, **Distribution by project** shows you where their time went. Click on a project to filter the day list down to that project, and click on it again to clear the filter.

**Top service types** lists the kinds of work they've booked most often.

Click on **My team** at the top to return to the team overview.

# **👣 Next Steps**

---

**We recommend starting here:**

- **[Reports](reports.md)**
- **[Settings](settings.md)**
- **[Planning](planning.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
