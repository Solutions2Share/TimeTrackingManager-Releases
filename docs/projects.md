# Projects

The **Projects** tab allows you to create and organize everything your team books time against, including **Clients**, **Sub-projects**, **Budgets**, and the people who are allowed to work on each **Project**.

Every **Project** also comes with its own **Report** and **Project plan**, so you can follow the hours and the actual work in one place.

Let's go through the list, the project setup, and both of these views together, so you'll know exactly where to look when you need something.

# **🔎 Browsing Your Projects**

---

![the Projects tab with the Favorites strip, projects grouped by client and one project selected in the detail panel on the right](assets/projects--01-project-list.png)

Navigate to **Projects** in the top navigation. You'll see your **Projects** grouped by **Client**, with a detail panel on the right.

You can use the search field (**Search project or client**) or switch between these filters:

**1) All** - Every active **Project** you can see. Your **Favorites** appear in a quick access strip at the top.

**2) Company-wide** - **Projects** that everyone can book against, such as internal work.

**3) My favorites** - **Projects** you've marked with the star.

**4) Archived** - Dormant **Projects** that you can't book against anymore.

Each row shows you the **Project** color, a visibility badge, **billable** or **internal**, the **Cost center**, and a budget bar with the hours used. If you'd like to see a parent's **Sub-projects**, click on the arrow next to it.

The icons on each row let you open the **Project plan**, the **RACI matrix**, and the **Report** directly. If you're an **Owner**, you'll also get a shortcut to **Service approval**, which is covered in our [Service Approval and Billing](service-approval-and-billing.md) article.

Once you click on a row, you'll see its details on the right. Here's what the detail panel holds:

- The **Visibility** (**Company-wide**, **Team**, or **Private**) with a short explanation.

- **Progress** from the **Project plan**, with links to overdue tasks and activities without an owner.

- **Billing**, **Status**, **Cost center**, **Budget**, and **Budget usage**.

- Any **Abbreviations & keywords** and **Additional details** (your custom project fields).

- The **Default service type**, which is pre-filled whenever you or your colleagues book time on this **Project**.

- The **Azure DevOps link** and the **Authorized people**.

# **✅ Creating Projects**

---

![the New project dialog with Project name, Client, Abbreviations & keywords, Parent project, Budget (hours), Visibility, Color and Billable](assets/projects--02-new-project-dialog.png)

**Only Administrators and Time Managers can create and delete Projects.**

1. Click on **New project** in the top right corner.

2. Enter a **Project name** and pick a **Client**. If yours isn't listed yet, simply type a new one, and it'll be created along with your **Project**.

3. Add **Abbreviations & keywords** (up to 10). Calendar events with these words in the title are suggested for this **Project**, which saves you and your team a lot of typing.

4. Choose a **Parent project** if you're creating a **Sub-project**. The **Client** is then taken from the parent.

5. Fill in the **Cost center** and the **Budget (hours)**, if you track one.

6. Set the **Visibility**, choose a **Color**, and toggle **Billable** on if you'll invoice the hours.

7. Optionally, enter the **Project in Azure DevOps** and an **Area path (optional)** so work items are assigned to this **Project** automatically.

8. Fill in any required **Additional details**, then click on **Create**.

**Projects only have one level of nesting; a Sub-project can't have Sub-projects of its own.** You can also click on **Add sub-project** in the detail panel to start with the parent already selected.

💡**Custom project fields, service types, and hourly rates are defined in [Settings](settings.md).**

# **⚙️ Editing and Archiving**

---

If you're an Administrator, a Time Manager, or an **Owner** of the **Project**, you can click on **Edit** in the detail panel to change its settings. You can also pick the **Default service type** right in the panel.

If you'd like to archive a **Project**, click on **Open project** and use **Archive** on the **Overview** tab. **Reactivate** brings it back, and archiving a parent archives its **Sub-projects** too.

**Deleting a Project is permanent, so you'll have to confirm it by checking "Yes, I want to permanently delete this project."** You can't delete a **Project** with **Sub-projects** until you move or delete them.

# **🔐 Authorized People**

---

**Team** and **Private** projects are only visible to the people authorized on them. Each person has one of two roles:

- **Owner** - Can edit the **Project**, change its **Authorized people**, plan its work, and open **Service approval**.

- **Member** - Can see and book on the **Project** and work on its tasks.

As an **Owner**, you'll handle access in the **Authorized people** section of the detail panel:

1. Choose a role and search for a person under **Add member**.

2. Change a person's role or remove them with the controls next to their name.

3. Under **Linked groups & teams**, search for a **Microsoft Teams** team, **M365 group**, or **Security group** and link it. **Group owners become project owners, group members become members.**

4. Click on **Sync now** to pull in recent changes, or **Unlink** a group you don't need anymore.

You won't be able to edit people who only come from a group; their role changes in **Microsoft Entra** or **Microsoft Teams**.

**As an Owner, you can't remove your own Owner role; an Administrator or Time Manager has to do that for you.** Removed people lose access, but their bookings are kept.

On the **Overview** tab of the **Project plan**, Administrators and Time Managers also see each person's **€/h** rate in the **Permissions** card, including any **Project-specific rate**.

# **📊 Project Report**

---

![the project Report with KPI cards, the Hours over time chart, Status & forecast and Hours by person](assets/projects--04-project-report.png)

Click on **Open report** in the detail panel, or on the chart icon in the list. If you can see a **Project**, you can open its **Report**.

The header shows the **Client**, **Cost center**, weeks tracked, and a badge such as **On track**, **Budget at risk**, or **No budget**.

You can switch between **All time** and **Week**, then use the arrows to step through individual weeks.

The cards on top adapt to the **Project**. Billable **Projects** show **Booked hours**, **Budget usage**, **Billability**, and **Revenue so far**, while internal ones show **Contributors** and **Avg. per week** instead.

Below them, you'll find:

- **Hours over time · Actual**, a cumulative line with your budget as a dashed line.

- **Status & forecast**, with the remaining hours and a recommendation once the budget runs low.

- **Hours by service type** and, for billable **Projects**, the **Billability** donut.

- **Hours by person**, including rates and revenue on billable **Projects**. If you're an Administrator, you can click on **Adjust rates** to open the hourly rates in [Settings](settings.md).

Parent **Projects** include their **Sub-projects** in the totals and list them in a **Sub-projects** card.

# **🗺️ Project Plan**

---

The **Project plan** allows you to break a **Project** down into **Areas**, **Activities**, and **Tasks**. Click on **Project plan** or **Open project** in the detail panel to get started.

The header shows you the activities, tasks, overdue items, and booked hours against your budget. You can also click on **Switch project** or jump to the **Report**.

Here's what each tab offers:

**1) Overview** - The **Project** settings, **Additional details**, the **Permissions** card, and a **Needs attention** list.

**2) Areas** - The structure of your plan. Click on **Add area**, then add an **Activity** to it. Clicking an activity opens its details, including **Type**, **Status**, **Due**, **Depends on**, and its **Tasks**.

**3) Tasks** - Every task in a **Structured**, **List**, or **Board** view, with filters for **Status**, **Person**, **Due**, **Priority**, and **Area**. On the **Board**, you can simply drag cards between **Open**, **In progress**, and **Done**.

**4) Notes** - Shared notes about the **Client** or **Project**. Type **@** to mention someone, and they'll get a notification in **Microsoft Teams**.

**5) RACI** - A matrix of activities and people. Click on a cell to assign **Responsible**, **Accountable**, **Accountable + Responsible**, **Consulted**, or **Informed**, then click on **Export** if you'd like a CSV file.

**6) Progress** - **Progress by area**, **Tasks per person**, and **Time & budget**.

**Each activity can only have one Accountable person; assigning a new one replaces the previous one.**

If you're an Administrator, a Time Manager, or an **Owner**, you can edit the structure and the **RACI**. **Members** can also edit tasks, while everyone else gets a view-only plan.

Tasks that aren't done yet also show up under **Open tasks** in [Planning](planning.md), ready for you to schedule. Adding an **Estimate (h)** to them makes the suggested size more accurate.

💡**The Project plan isn't available on phones; opening it on a small screen takes you back to Projects.**

# **👣 Next Steps**

---

Now that your **Projects** are set up, you can start planning work and approving services.

**We recommend starting here:**

- **[Planning](planning.md)**

- **[Service Approval and Billing](service-approval-and-billing.md)**

- **[Settings](settings.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
