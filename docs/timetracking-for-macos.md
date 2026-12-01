# TimeTracking for macOS

**TimeTracking for macOS** allows you to log your hours in a native app on your Mac, including the **Live Timer**, **Calendar** bookings, and **Book by voice**.

It connects to the same **TimeTracking** account you use in **Microsoft Teams** and in the browser, so every booking you make on your Mac shows up everywhere else right away.

Let's go through downloading, installing, and signing in, and then explore what the app has to offer.

# **📋 Prerequisites**

---

- **TimeTracking for macOS requires macOS 14 (Sonoma) or later.**

- You'll need a **Microsoft** work account that has access to **TimeTracking** in your organization.

# **⚙️ Installing The App**

---

**TimeTracking for macOS** is distributed as a disk image called **TimeTracking.dmg**.

Here's how you can install it:

1. Navigate to the **Releases** page of the **[TimeTrackingManager-Releases](https://github.com/Solutions2Share/TimeTrackingManager-Releases/releases)** repository on **GitHub**.

2. Open the newest **TimeTracking** release for macOS and download **TimeTracking.dmg**.

3. Open the downloaded file.

4. Drag the **TimeTracking** icon onto the **Applications** folder shortcut in the same window.

5. Launch **TimeTracking** from your **Applications** folder or from **Launchpad**.

The disk image is signed and notarized by Apple, so macOS opens it without any security warnings.

# **🔐 Signing In**

---

Once the app starts, you'll see the **Sign in** screen.

1. Click on **Sign in with Microsoft**.

2. Pick your work account in the **Microsoft** window that opens and complete the sign-in.

3. Once you're signed in, **TimeTracking** opens on the **Dashboard**.

You'll stay signed in between launches, since the app keeps your session in the macOS keychain.

If you'd like to sign out, click on the **...** button next to your name at the bottom of the sidebar and select **Sign out**.

# **🧭 Finding Your Way Around**

---

**TimeTracking for macOS** opens in a regular window with a sidebar on the left. It keeps running when you close the window, so you can reopen it from the **Dock**.

The sidebar is split into two groups.

**1) Tracking** - **Dashboard**, **Calendar** and **Week**, where you log and review your own time.

**2) Management** - **Planning**, **Projects**, **Reports**, **My team**, **Billing** and **Service approval**.

You'll only see **My team** if you're allowed to view your team, and **Billing** if you're an **Admin** or a time manager.

**Settings** sits at the very bottom of the sidebar.

The top bar holds the **Book** button, a microphone button for **Book by voice**, and a gear button for **Settings**. A small status dot shows **Live** when your data has loaded from the server, or **Demo** if it couldn't be loaded.

💡**If the status dot shows Demo, check your network connection, since the app couldn't reach the TimeTracking server.**

# **⏱️ Tracking Time**

---

The **Dashboard** is where you'll spend most of your day.

Here's how you can use the **Live Timer**:

1. Choose a project, service type and work item in the timer card, and add a **Note** if you'd like.

2. Click on **Start timer**. The card switches to **RUNNING**.

3. Click on **Stop timer** once you're done.

4. Click on the **Book** button that appears with the tracked hours, check the details, and confirm.

**The timer only resets once the booking has been saved, so cancelling the booking doesn't lose your time.**

The **Still open** panel lists meetings from your **Outlook** calendar that aren't booked yet. You can **Assign** them to a project, **Change** a suggestion, or **Ignore** a meeting.

The other screens work just like in the web app. For instance, the **Calendar** lets you book meetings with **Book appointment** or mark them as **Not attended**, and the **Week** shows your timesheet grid with **Add row** and **Book time range**.

# **✅ Logging Time**

---

Click on **Book** in the top bar to open the **Log time** sheet.

1. Select a suggestion under **Quick book**, or fill in the form manually.

2. Choose a **Project** and a **Service type**. **Work Item** and **Task** are optional.

3. Pick the **Day** and enter a **Duration**, or switch to **Time range** and enter the start and end.

4. Add a **Note** and click on **Book**.

When you book a meeting, you can tick **Always assign like this** and enter a **Pattern in meeting title**. **TimeTracking** then saves a rule that assigns similar meetings automatically.

**If the week has already been submitted, click on Reopen week before you book more time.**

# **🎙️ Booking By Voice**

---

**Book by voice** allows you to describe what you worked on and turn it into booking drafts.

1. Click on the microphone button in the top bar.

2. Click on **Start recording** and speak.

3. Click on **Stop & analyze**. **TimeTracking** shows the **Transcript** and creates a draft for every item it detects.

4. Edit or **Remove** drafts as needed, then click on the **Book** button to save them.

The first time you do this, macOS asks for access to your microphone and to speech recognition. Allow both; otherwise, voice booking won't work.

**At this time, voice booking on macOS recognizes German speech only.** If you'd rather speak English, you can use the **Log time** sheet instead.

# **⚙️ Adjusting Settings**

---

Click on the gear button in the top bar or on **Settings** in the sidebar.

Most tabs, such as **Permissions**, **Members**, **Service types**, **Connections** and **Matching rules**, are shared with the web app and described in the **[Settings](settings.md)** article.

Two tabs only affect your Mac:

**1) Voice input** - The **Use server-side AI parsing** toggle decides whether your dictation is analyzed by the server. It applies to this Mac only.

**2) Updates** - Shows the **Installed version** and lets you toggle **Check for updates automatically** or click on **Check for updates now**.

# **🔄 Updating The App**

---

**TimeTracking for macOS** checks for new versions shortly after launch and then once a day.

When a new version is available, a dialog titled **Neue Version verfügbar** (new version available) appears. Its buttons are currently only available in German:

**1) Update laden** - Downloads and installs the update, then restarts the app.

**2) Was ist neu** - Shows the release notes for the new version.

**3) Später erinnern** - Reminds you again later.

**4) Version überspringen** - Skips this version.

While the update runs, the **Updates** tab shows **Downloading update** and **Installing update**.

# **👣 Next Steps**

---

**We recommend starting here:**

- **[The Dashboard](today-dashboard.md)**
- **[Logging Time in the Week View](logging-time-in-the-week-view.md)**
- **[TimeTracking for Windows](timetracking-for-windows.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
