# EMP Wiki – FAQ & Troubleshooting

## Introduction
This page provides answers to frequently asked questions and guidance on troubleshooting common issues while using EMP.

---

## 1️⃣ Frequently Asked Questions (FAQ)

### **Q1: How do I reset my password?**
- Click **“Reset Password”** on the login page.
- Enter your registered email to receive a reset link.
- Follow the email instructions to create a new password.

### **Q2: How do I submit a leave request?**
- Go to **Leave & Attendance** on your dashboard.
- Fill in dates, type, and reason for leave.
- Submit for manager approval and check notifications for updates.

### **Q3: How can I track my tasks?**
- Open the **Tasks** section.
- Tasks are marked as **Pending**, **In Progress**, or **Completed**.
- Update status and attach comments or files as needed.

### **Q4: Why didn’t I receive a reminder?**
- The task may not have a deadline set. Without a deadline, the system cannot trigger a reminder.
- Reminder policy may be disabled for this task or project. Check your notification settings or task configuration.

### **Q5: Why can’t I see a report?**
- Your role may not have permission to access the report.
- The report may be restricted based on project or department-level settings.

### **Q6: Why is a task stuck?**
- Ownership may be missing. If no one is assigned, the task cannot progress.
- Approval step may not be completed. Some workflows require approval before tasks can move forward.
- There may be dependency issues — ensure that all prerequisite tasks are completed.

### **Q7: Can I customize alerts and notifications?**
- Yes, go to **Settings → Notifications**.
- Configure alerts for deadlines, approvals, or updates.

### **Q8: Can EMP integrate with other systems?**
- Yes, via **REST** or **GraphQL APIs** for payroll, HR, and other integrations.
- Some setups require admin configuration.

### **Q9: What is the difference between EMP Open Source and EMP Cloud?**
- **Open Source:** Self-hosted, single-tenant, customizable, free.
- **Cloud:** Managed, multi-tenant, subscription-based, advanced features.
- For full comparison, refer to **Open Source vs EMP Cloud**.

### **Q10: How is performance measured?**
- Performance is measured by outcomes and task completion, not by activity or time spent.
- Key factors include:
  - Task completion
  - Quality of work
  - Contribution to goals
  - Consistency

### **Q11: What if something feels unclear?**
- If a process or task seems unclear, the system — not the user — should improve.
- Report unclear instructions so workflows and guidelines can be updated.

---

## 2️⃣ Troubleshooting Common Issues

### **Login Issues**
- **Problem:** Cannot log in or forgot password.
- **Solution:**
  - Use **Reset Password**.
  - Check Caps Lock.
  - Verify internet connection.

### **Task Updates Not Reflecting**
- **Problem:** Status or comments not saved.
- **Solution:**
  - Refresh the dashboard.
  - Re-login.
  - Contact admin if the issue persists.

### **Leave Request Delays**
- **Problem:** Leave pending or not processed.
- **Solution:**
  - Verify submission.
  - Notify manager if needed.

### **Page Not Loading / “Unable to load”**
- Ensure the wiki page exists with the correct name.
- Check sidebar or internal links for correct Markdown format.
- Clear browser cache or try a different browser.

### **Notifications Not Received**
- Verify notification settings in user profile.
- Check spam or junk folder for emails.
- Ensure backend notification service is running (for self-hosted setup).

### **Error During Login**
- Confirm username/email and password.
- Check the account is active and not locked.
- Reset password if necessary.

### **Reporting Errors**
- Verify data input is correct and complete.
- Ensure reporting engine service is running.
- Contact Admin if the problem persists.

### **Performance / Dashboard Errors**
- **Problem:** Charts or KPIs not displaying.
- **Solution:**
  - Clear browser cache.
  - Use a supported browser.
  - Check internet connection.

### **Data Synchronization Problems**
- **Problem:** Attendance, payroll, or tasks not updating.
- **Solution:**
  - Ensure integrations are active.
  - Admin may check API connections or sync logs.

### **Mobile App Issues**
- **Problem:** App crashes or features not loading.
- **Solution:**
  - Update to the latest version.
  - Reinstall the app.
  - Ensure device OS is compatible.

---

## 3️⃣ Quick Troubleshooting Tips
- **Check permissions first:** Ensure your role allows access to the feature.
- **Verify system status:** Confirm APIs, database, and notifications are running; review logs if self-hosted.
- **Keep tools updated:** Use the latest browser or mobile app version.
- **Consult resources:** Refer to this Wiki or SOPs before reporting issues.
- **Contact support:** Reach out to Admin or IT if the problem persists.
