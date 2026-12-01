# TimeTracking for Windows

**TimeTracking for Windows** allows you to log your hours in a native desktop app, including the **Live Timer**, **Calendar** bookings, and **Book by voice**, with a handy icon in the system tray.

It uses the same **TimeTracking** account as **Microsoft Teams** and the browser, so everything you book on your PC is visible everywhere else straight away.

Let's go through installing and signing in, and then explore the app itself.

# **📋 Prerequisites**

---

- **TimeTracking for Windows requires Windows 11 on an x64 or ARM64 device.**

- You'll need a **Microsoft** work account with access to **TimeTracking** in your organization.

- You don't need admin rights or a separate .NET installation, since the installer brings everything along.

# **⚙️ Installing The App**

---

**TimeTracking for Windows** comes as a signed setup file, with one version for x64 PCs and one for ARM64 PCs.

Here's how you can install it:

1. Navigate to the **Releases** page of the **[TimeTrackingManager-Releases](https://github.com/Solutions2Share/TimeTrackingManager-Releases/releases)** repository on **GitHub**.

2. Open the newest release titled **TimeTracking Windows** followed by the version number.

3. Download **TimeTracking-Setup-<version>-x64.exe**, or the **arm64** file if your PC has an ARM processor.

4. Run the setup file and follow the steps.

5. Tick **Create a desktop shortcut** if you'd like an icon on your desktop.

6. Tick **Automatically start TimeTracking** if the app should start with Windows.

7. Click on **Finish** with **Launch TimeTracking** ticked to open the app.

**The release marked as Latest on that page is the macOS version, so make sure you pick a release titled TimeTracking Windows.**

The app is installed for your user account only, so it doesn't affect anyone else on the same PC.

# **🔐 Signing In**

---

Once the app opens, you'll see the **Sign in** screen.

1. Click on **Sign in with Microsoft**.

2. Choose your work account in the **Windows** account picker. If that picker isn't available, your browser opens instead.

3. Once you've signed in, **TimeTracking** opens on the **Dashboard**.

**TimeTracking** remembers your session, so you won't have to sign in again the next time you start it. You'll also stay signed in if you're temporarily offline.

To sign out, click on the **...** button next to your name at the bottom of the sidebar and select **Sign out**.

**TimeTracking** follows your **Windows** display language and theme. If **Windows** runs in English, the app is in English; otherwise, it's in German.

# **🧭 Finding Your Way Around**

---

The sidebar on the left holds two groups of screens.

**1) Tracking** - **Dashboard**, **Calendar** and **Week**, where you log and check your own hours.

**2) Management** - **Planning**, **Projects**, **Reports**, **My team**, **Billing** and **Service approval**.

You'll only see **My team** if you're allowed to view your team, and **Billing** if you're an **Admin** or a time manager. **Settings** sits at the very bottom of the sidebar.

The top bar contains the **Book** button, a microphone button for **Book by voice**, and a gear button for **Settings**.

A small status dot shows **Live** when your data has loaded from the server, or **Demo** when it couldn't be loaded, for instance while you're offline.

# **🖥️ Using The System Tray**

---

**TimeTracking** keeps an icon in the **Windows** system tray.

Click on the icon to open the app window. Right-click on it to see the hours you've booked today, along with **Open** and **Quit**.

**Closing the window with the X doesn't quit TimeTracking; it simply hides the app in the tray.** If you'd like to end the app completely, right-click on the tray icon and select **Quit**.

# **⏱️ Tracking Time**

---

The **Dashboard** is your home base for the day.

Here's how you can use the **Live Timer**:

1. Click on **Select project** in the timer card and pick a project, then add a **Note** if you'd like.

2. Click on **Start timer**. The card switches to **RUNNING**.

3. Click on **Stop timer** once you're done.

4. Click on the **Book** button that shows the tracked hours, check the details, and confirm.

The **Still open** panel lists meetings from your **Outlook** calendar that aren't booked yet. You can **Book** or **Assign** them, **Change** a suggestion, or **Ignore** a meeting for good.

The other screens work just like in the web app. For instance, the **Calendar** lets you click on a meeting to **Book appointment** or mark it as **Not attended**, and the **Week** gives you your timesheet with **Add row** and **Book time range**.

**TimeTracking only reads your calendar; it never changes your meetings.**

# **✅ Logging Time**

---

Click on **Book** in the top bar to open the **Log time** sheet.

1. Select a suggestion, or fill in the form manually.

2. Choose a **Project** and a **Service type**. **Work Item** and **Task** are optional.

3. Pick the **Date** and enter a **Duration**, or switch to **Time range** and use **From** and **To**. Shortcuts like **+15 min** and **Until now** save you some typing.

4. Add a note and click on **Book**.

When you book a meeting, you can tick **Always assign like this** and enter a **Pattern in meeting title** to have similar meetings assigned automatically.

**If the week has already been submitted, click on Reopen week before you book more time.**

# **🎙️ Booking By Voice**

---

**Book by voice** allows you to say what you worked on and get booking drafts in return.

1. Click on the microphone button in the top bar.

2. Click on **Start recording** and describe your work.

3. Click on **Stop & analyze**. **TimeTracking** creates an editable draft for every item it detects.

4. Check the drafts and click on the **Book** button to save them.

**Voice booking on Windows currently recognizes German speech only, using the speech recognition built into Windows.**

In order for it to work, you'll need the German speech language pack, microphone access for apps, and **Online speech recognition** switched on in the **Windows** privacy settings. If speech recognition isn't available, the app falls back to server transcription only when your organization allows it.

# **⚙️ Adjusting Settings**

---

Click on the gear button in the top bar or on **Settings** in the sidebar.

Most tabs, such as **Permissions**, **Members**, **Service types**, **Connections**, **HR integration** and **Matching rules**, are shared with the web app and covered in the **[Settings](settings.md)** article.

Two tabs only affect your PC:

**1) Voice input** - The **Use server-side AI parsing** toggle decides whether your dictation is analyzed by the server.

**2) Updates** - Shows the **Installed version** and lets you toggle **Check for updates automatically** or click on **Check for updates now**.

# **🔄 Updating The App**

---

**TimeTracking for Windows** checks for new versions once a day.

When an update is available, you'll find it in **Settings** under **Updates**. Click on **Install update** to download and install it, or **Skip version** to ignore it.

The app checks that the update is signed by **Solutions2Share**, installs it in the background, and restarts itself.

If your IT department has turned off in-app updates, the **Updates** tab shows **Updates have been disabled by your organization.**

# **👣 Next Steps**

---

**We recommend starting here:**

- **[The Dashboard](today-dashboard.md)**
- **[Logging Time in the Week View](logging-time-in-the-week-view.md)**
- **[TimeTracking for macOS](timetracking-for-macos.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
