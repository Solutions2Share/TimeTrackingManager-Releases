# Service Approval and Billing

**Service approval** allows you to go through every booking on a **Project** and decide, entry by entry, which hours actually get billed to the client.

Once your bookings are cleaned up, **Billing** pulls all billable work for a week or month into a single overview, complete with **CSV** exports and **Proof of services** PDFs you can hand straight to your clients.

Together, they cover the whole path from logged time to invoice, so you won't have to rebuild your numbers in a spreadsheet.

Let's go through both of them, starting with who gets to see what.

# **🛡️ Accessing Service Approval and Billing**

---

**Service approval** appears as its own tab in the top navigation of **TimeTracking**, but only if you're allowed to release billable hours.

You'll see it if one of the following applies:

- You're an **Administrator** or a **Time manager**, in which case you can work with every **Project**.
- You own at least one **Project**, in which case you'll only see the **Projects** you own.

**Billing** lives under **Analysis** > **Billing** and is only visible to **Administrators** and **Time managers**.

💡**You can assign both roles under Settings > Permissions. Find out more in the [Settings](settings.md) article.**

# **✅ Approving Services**

---

Navigate to the **Service approval** tab to get started.

You can also open it for a single project. Click on **Service approval** in the report of any **Project**, and you'll land on the same page with a breadcrumb leading back to **Projects**.

![the Service approval page with the project picker, period toggle, summary cards and booking table](assets/service-approval-and-billing--01-service-approval.png)

Here's how to review the bookings of a project:

1. Select the project you'd like to review from the **Project** picker. You can search by project name or client, and your favorites appear first.
2. Choose the period. **Whole project** shows every booking, while **Monthly** shows a single month that you can change with the **Previous month** and **Next month** arrows.
3. Check the summary cards at the top: **Total bookings**, **Billable**, **Non-billable**, and **Resulting revenue**.
4. Narrow down the table with the **All**, **Billable**, and **Non-billable** filters, or pick a single person from the **All people** dropdown. The counter next to them shows how many bookings you're currently seeing.
5. Use the switch in the **Billable** column to flip a booking between **billable** and **non-billable**.

The table lists the **Date**, **Time**, **Person**, **Service type**, **Description**, **Hours**, and **Revenue** of each booking.

**Changes to the billable flag take effect immediately on billable hours, revenue and the project report.**

You won't need to click on a save button; the change is applied as soon as you flip the switch.

💡**Internal projects are never billed. On an internal project, you'll see a notice at the top and every switch is locked.**

# **📄 Exporting a Proof of Services**

---

Once you're happy with the bookings, you can turn them into a PDF for your client.

1. Click on **Export PDF** in the top right corner of the **Service approval** page.
2. Check the period shown in the **Proof of services as PDF** panel. It always matches the period you've selected on the page.
3. Tick **Include non-billable services** if your client should also see the hours you aren't charging for.
4. Click on **Create PDF** to download the file.

The PDF includes all people who booked time in the period. It lists the date, time, person, service type, description, and hours of each booking, along with the project, the client, and a total at the bottom.

**The PDF never contains hourly rates or amounts, so it's safe to share with your client as it is.**

Project fields that are marked **In PDF** also appear in the header of the document. You can set those up in **[Settings](settings.md)**.

If there's nothing to export, the panel tells you so with **No billable services in this period.** and the **Create PDF** button stays disabled.

![the Proof of services as PDF panel opened from the Export PDF button, with the Include non-billable services checkbox](assets/service-approval-and-billing--03-export-pdf.png)

# **💶 Using Billing**

---

**Billing** gives **Administrators** and **Time managers** a single view of all billable work across every **Project**, so you can prepare invoices in one go.

Navigate to **Analysis** > **Billing** to get started.

By default, you'll see the previous month, since that's usually the one you're invoicing. Switch to **Week** if you bill weekly, and use the **Previous** and **Next** arrows to move between periods.

The table lists every project with billable work in the selected period:

**1) Project** - The name of the parent project. Billable time on its sub-projects is included.

**2) Client** - The client the project belongs to.

**3) Billable h** - The billable hours in the period.

**4) Amount** - The billable hours multiplied by each person's hourly rate.

**5) People** - How many people booked billable time.

A **Total** row at the bottom adds up all projects.

**Only bookings that are billable on a billable project show up in Billing, so any change you make in Service approval is reflected here straight away.**

If nothing billable was booked, you'll see a short message telling you there's no billable work for that period.

![the Billing page under Analysis in the Month period, with several projects selected and the export buttons at the top](assets/service-approval-and-billing--04-billing-overview.png)

# **📤 Exporting Billing Data**

---

**Billing** offers three kinds of exports, and you can run each of them for all projects or just a selection.

In order to export only certain projects, tick the checkboxes in front of them (or use **Select all**). The button labels change automatically to tell you what you're about to download.

- **CSV (all bookings)** or **CSV (selection)** - Downloads one line per billable booking, including the client, project, sub-project, date, person, service type, start and end time, hours, hourly rate, amount, and note. The file is set up to open directly in **Excel**.
- **All PDFs (ZIP)** or **Selected PDFs (ZIP)** - Downloads a ZIP file with one **Proof of services** PDF per project.
- **PDF** - The button in each row downloads the **Proof of services** for that single project.

Click on **Approval ›** in any row to jump to **Service approval** for that project, already set to the matching month. It's the quickest way to double-check a project before you send the invoice.

💡**We recommend going through Service approval first and exporting from Billing afterwards, so your client only ever sees the hours you've confirmed.**

# **👣 Next Steps**

---

**We recommend starting here:**

- **[Projects](projects.md)**
- **[Reports](reports.md)**
- **[Settings](settings.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
