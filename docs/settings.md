# Settings

**Settings** allow you to shape **TimeTracking** for your whole organization, including who gets which rights, what each person's hourly rate and weekly hours are, which **Service types** and **Project fields** exist, and which tools are connected.

Everything lives on a single page, split into sections along a left-hand rail. Each section shows a short description under its name, so you'll always know what you'll find inside.

Let's go through every section one by one.

# **⚙️ Opening Settings**

---

Click on the **Settings** gear icon in the header of **TimeTracking** to get started.

What you'll see depends on your role:

- **Administrators** see every section, and the page opens on **Permissions**.
- Everyone else who books time only sees **Matching rules**.
- **AI apps** appears for everyone, but only if your organization has enabled the AI connector.

If none of these apply to you, the gear icon is hidden.

![the Settings page with the left rail of sections, opened from the gear icon in the header](assets/settings--01-settings-rail.png)

# **🌐 General**

---

**General** holds two tenant-wide options:

**1) Automatically create new users as members** - When this is on, every person is created as a member the first time they sign in, using the name from their account. Existing members are left unchanged.

**2) Send booking reminders in Teams** - Reminds people about missing time through **Microsoft Teams** notifications.

Once booking reminders are on, they go out on a fixed schedule:

- Daily at 9 am and 4 pm about missing time (the 4 pm reminder skips Fridays).
- Fridays at 2 pm about open days of the week.
- Mondays at 9 am to managers about their team.

**A day counts as booked once at least 80% of the daily target has been logged.**

# **🛡️ Permissions**

---

**Permissions** allow you to decide who can do what in **TimeTracking**. Roles bundle rights, and a person can hold more than one role.

The roles are split into two groups. **Management** contains **Administrators** (full access to every setting and all teams' time) and **Time managers** (who manage projects and view team time across the organization). **Approvers** contains **Request approvers**, **Organizational approvers**, and **Team owner approvers**.

💡**Time managers are the ones who see Billing and Service approval for every project, so they're a great fit for your controlling team.**

Here's how to assign a role:

1. Click on a role in the **List** view to open its details, including the **Rights of this role** and the **Assigned people**.
2. Click on **Add person** and search for the person you'd like to add.
3. Click on **Save** to apply your changes.

**People only receive their rights after you've saved, and there must always be at least one administrator.**

Switch to **Matrix** for a side-by-side view of every role and every right, marked as **Full access**, **Limited to own teams**, or **No access**.

![the Permissions section in List view with the Time managers role selected and the Add person button visible](assets/settings--02-permissions.png)

# **💶 Members**

---

**Members** allow you to set the figures that drive revenue and personal targets for each person.

The table lists every **Person** with their **Role**, **Billing** status, **Hourly rate**, **Weekly hours**, **Workdays**, and **Manager**. You can search for a specific person or role at the top.

These rates are the basis of the revenue calculation: **Revenue = hourly rate × billable hours** per person. Once saved, changes take effect in all project reports.

**Internal projects are never billed, regardless of the rate.**

Click on a rate, the weekly hours, or the workdays to edit them, then click on **Save** at the top to keep your changes (or **Discard** to throw them away).

Weekly hours and workdays drive each person's daily and weekly target. If **Kenjo** is connected, its values are used until you enter a manual one, and a **Kenjo** or **manual** badge tells you which source applies.

In the **Manager** column, you can pick who each person reports to. This hierarchy powers the **[My Team](team.md)** view.

# **🏷️ Service Types**

---

**Service types** are global categories for all projects, for instance consulting or development. Projects only set a default service type.

Click on **Service type** to add a new one. You can rename an entry, change its order with **Move up** and **Move down**, or **Deactivate** it once it's no longer needed. Deactivated entries can be brought back with **Reactivate**.

# **🧩 Project Fields**

---

**Project fields** allow you to add your own fields to every project, such as a purchase order number or a contract date. They appear in each project's details in the order you set here, and only **Administrators** can change them.

1. Click on **Add field**.
2. Enter a label and pick a type: **Text**, **Multi-line text**, **Number**, **Amount (€)**, **Date**, **Choice**, **Multiple choice**, **Person**, or **Yes/No**.
3. Tick **Required**, **In PDF**, or **In list** as needed.

**In PDF** fields appear in the header of the **Proof of services** PDF, which you can learn about in **[Service Approval and Billing](service-approval-and-billing.md)**.

Drag rows by their handle to reorder them.

**Deleting a field, or changing its type, removes the values that no longer fit from all projects.**

# **🔗 Connections**

---

**Connections** apply to the whole tenant and can only be changed by **Administrators**.

**Azure DevOps** links **TimeTracking** with your work items:

1. Enter your **Organization**, either as a short name (for instance contoso) or as the full URL.
2. Paste a **Personal access token (PAT)**. Once one is stored, you can leave the field empty to keep it, or click on **Remove PAT**.
3. Click on **Save**.

The **Azure DevOps** project itself is linked per project, in the **Edit project** dialog.

Below that, **ClickUp** and **Jira** are marked **Coming soon**. Click on **Notify me** if you'd like to hear when they're available.

# **👥 HR Integration**

---

**HR integration** allows you to import absences (vacation, sickness, training, public holidays) and departments from **Kenjo** and show them in planning.

**TimeTracking itself doesn't record absences, so this is the way to bring them in.**

1. Select **Kenjo** under **HR system**.
2. Choose the **Environment**, either **Production** or **Sandbox**.
3. Paste your **API key**. You can create one in **Kenjo** under **Settings** > **Integrations** > **API**, with read access to employees, organization, and time off.
4. Click on **Save**, then click on **Test connection** to check how many employees were found.

Once connected, turn on **Sync automatically (every 30 minutes)** or click on **Sync now** for an immediate run. You'll see when the last run happened and how many employees were matched.

Employees are matched by email; anyone whose email doesn't match a team member is listed underneath, so you can fix them in **Kenjo**.

Under **Absence type mapping**, you can decide which **TimeTracking** category each **Kenjo** absence type belongs to.

# **🧮 Matching Rules**

---

**Matching rules** allow you to assign calendar events to a project automatically, based on their title. This is the one section every person who books time can see.

You can create rules in three ways:

- Tick **Always assign like this** when booking a calendar event.
- Click on **Rule**, enter a **Pattern** (for instance Jour fixe), pick a **Project**, and click on **Save**.
- Click on **Learn from past bookings** to let **TimeTracking** find patterns for you.

Each rule shows its **Scope** (**Personal** or **Team**), its **Source** (**Manual**, **Confirmed**, or **Learned**), and an **Active** switch.

**Manual and confirmed rules allow one-click booking, while learned rules only suggest the project until you click on Confirm.**

**Only Administrators and Time managers can create or change Team rules.** They can also turn **Learn rules automatically (daily)** on or off for the whole tenant.

💡**If you delete a learned rule, it won't be learned again in the next run.**

# **🤖 AI Apps**

---

**AI apps** allow you to connect **Claude**, **ChatGPT**, or **GitHub Copilot** to **TimeTracking**. The AI can then read your day overview, book and correct time entries, and fetch project reports, always with your own permissions.

1. Click on **Copy** next to the **Connector URL**.
2. Add it as a custom connector in your AI app. The section lists the exact steps for **Claude**, **ChatGPT**, and **VS Code**.
3. Sign in with your Microsoft account when prompted.

Your **Connected apps** are listed below, with when they were connected and last used. Click on **Disconnect** to revoke an app's access at any time.

For a walkthrough with **Claude**, see **[Logging Time with Claude](logging-time-with-claude.md)**.

# **👣 Next Steps**

---

**We recommend starting here:**

- **[My Team](team.md)**
- **[Service Approval and Billing](service-approval-and-billing.md)**
- **[Calendar](calendar.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
