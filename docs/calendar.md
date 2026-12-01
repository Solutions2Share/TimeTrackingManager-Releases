# Calendar

The **Calendar** allows you to turn the meetings in your **Outlook** calendar into bookings, often with a single click, since **TimeTracking** suggests the right project for each event.

It's the default view under **Time tracking**, and it's where most of your day's bookings will come from if you spend a good part of it in meetings.

**TimeTracking** only reads your calendar. Your events are never changed, moved or deleted.

Let's take a look at how the **Calendar** is laid out and how you can book events from it.

![the Calendar sub-tab under Time tracking in Day mode, showing the Events · Outlook column with matched and unmatched events, the Booked column, and the Day booking panel on the right](assets/calendar--01-day-view.png)

# **🧭 Finding Your Way Around**

---

Navigate to **Time tracking** in the top navigation of **TimeTracking**. The **Calendar** opens by default; if you've last used the **Week** sub-tab, click on **Calendar** to switch back.

The toolbar allows you to:

**1) Move through time** - Click on the arrows (**Back** and **Forward**), or click on **Today** to jump back.

**2) Switch modes** - Choose between **Day** and **Week**.

**3) Show the weekend** - In **Week** mode, click on **Weekend** to add Saturday and Sunday. Your browser remembers this choice.

**4) Filter events** - In **Week** mode, choose between **All**, **To book** and **Booked**. Each filter shows its count.

**5) Book everything at once** - Click on **Book all suggestions** to book every matched event in the visible range.

Under the date, you'll also see how many events the selected range holds.

# **📅 Day and Week Modes**

---

**Day** mode splits the day into two columns side by side:

**1) Events · Outlook** - Your calendar events, with the number still **open** in the header. Booked events stay visible as an outline with a green check mark.

**2) Booked** - Your actual bookings for the day, with the total hours in the header.

A line marks the current time when you're looking at today, and days of absence are shaded.

**Week** mode shows the whole week as a grid. Click on any event to assign it to a project in the panel on the right and book it.

![the Calendar in Week mode with the All, To book and Booked filters, the Weekend toggle and the Book all suggestions button](assets/calendar--02-week-view.png)

# **🔎 Understanding Event Suggestions**

---

Each open event shows what **TimeTracking** has worked out about it:

**1) Match** - A green badge next to the project. The match is certain, and the **Book** button books the event in one click.

**2) Tentative project** - The project name with a question mark and a dashed border. The suggestion is uncertain, so you'll need to open it and confirm.

**3) Choose project** - No project was detected. Click on **Assign** to pick one.

These suggestions come from the event title. **TimeTracking** compares it with your **Matching rules**, project abbreviations, project names and acronyms, client names, and the way you've booked events with the same title before.

**A suggestion only ever points to a project you're allowed to book, and never to an archived one.**

When you open an event, a chip under the **Project** field tells you why a project was suggested, for instance **Suggestion · rule** or **Suggestion · earlier bookings**.

If several projects fit, they appear as **Matching projects** chips above the field, and you can click on the right one.

# **✅ Booking Events**

---

Here's how you can book an event from the **Calendar**:

1. Click on the event in the timeline or grid. The **Book event** panel opens on the right, showing the title, time, duration and number of attendees.

2. Check the **Project**, or select another one. Your favourites appear first.

3. Adjust **From** and **To** if the meeting started late or ran over. The chip next to the fields shows the resulting duration, or **Invalid** if the end is before the start.

4. Use **Adjust end** for quick fixes: **+15 min**, **+30 min** or **Until now**. **Until now** works on the event's own day once the event has started.

5. Optionally, add a **Comment**, for instance what was discussed.

6. Click on the **Book** button at the bottom of the panel, which also shows the duration you're about to book.

For a quicker route, click on **Book** directly on a matched event. Clicking on **Assign** on an unmatched or tentative event opens the same booking form in a dialog, with a tentative project already pre-selected for you to confirm.

If an event is linked to an **Azure DevOps** work item, the panel shows **Linked with** and the work item number, and the booking carries that link.

Click on **Skip** to close the panel without booking anything.

💡**If the week has already been submitted, TimeTracking won't book the event and tells you the week is locked. Reopen it from the [Week](logging-time-in-the-week-view.md) view first.**

# **🔗 Teaching the Calendar With Rules**

---

**Matching rules** allow you to tell **TimeTracking** that events with a certain title always belong to a certain project.

The easiest way to create one is while you book:

1. Open an event and select the right **Project**.

2. Tick **Always assign like this**.

3. Check the text in **Events whose title contains this text**. **TimeTracking** fills it in from the event title, and you can shorten it to the part that matters, for instance a project abbreviation. It needs at least 2 characters.

4. Book the event as usual.

Once the booking is saved, a personal rule is created, and future events whose title contains that text are assigned to the project automatically.

**Always assign like this** doesn't appear when a rule already produced the current suggestion, since there's nothing new to learn.

You can review, confirm, edit and delete all of your rules under **Settings** > **Matching rules**. For a full walkthrough, including team rules and rules learned from past bookings, check out our **[Settings](settings.md)** article.

# **🙅 Marking Events as Not Attended**

---

Not every invitation turns into work. If you skipped a meeting, open it and click on **Didn't attend**.

The event is greyed out with a **not attended** badge. It won't be booked, and it no longer counts as open on the **Calendar** or the **[Dashboard](today-dashboard.md)**.

Changed your mind? Open the event again and click on **Attended** to make it open again.

# **⏱️ Booking Time Without an Event**

---

Not all work happens in meetings. In **Day** mode, click on an empty spot in either column to open the **Book time** dialog for that day.

In **Week** mode, click on an empty spot in a day's column to do the same.

The dialog works exactly like the header **Book** button, which we cover in **[The Dashboard](today-dashboard.md)** article.

# **✏️ Changing Your Bookings**

---

In **Day** mode, the **Booked** column allows you to adjust bookings right where you see them.

**1) Edit** - Click on a booking to open **Edit booking**, where you can change the details or delete it.

**2) Move** - Drag a booking up or down to change its time. This works for bookings that have a start and end time. The booking snaps to 15-minute steps, and its duration stays the same.

**If a booking sits in a submitted week, it can't be moved or changed until you reopen that week.**

# **📊 Using the Day Booking Panel**

---

When no event is selected, the panel on the right shows **Day booking**, a quick summary of the visible range:

**1) Captured events** - Booked events against all events.

**2) Booked duration** - The hours you've booked from events so far.

**3) With suggestion** - How many matched events are ready to book.

In **Day** mode, it also lists **Short events**, meetings too short to fit a **Book** button on the timeline, each with its own **Book** or **Assign** button.

# **👣 Next Steps**

---

Now that your meetings are booked, you can review the rest of your week or fine-tune your rules.

**We recommend starting here:**

- **[Logging Time in the Week View](logging-time-in-the-week-view.md)**

- **[Settings](settings.md)**

# **⛑️ Need more help?**

---

Get further assistance with TimeTracking through our support chat widget within the app, or reach out to us at [support@solutions2share.com](mailto:support@solutions2share.com)
