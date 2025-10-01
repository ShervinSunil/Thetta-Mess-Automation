🍴 Thetta Mess Order Automation

This Google Apps Script project automates order management for Thetta Mess. It sends instant order confirmation emails to users, generates a daily meal summary, and adds the summary to Google Calendar with automatic invites for the mess provider.

✨ Features

✅ Order Confirmation – Sends email confirmations to users with their meal details.

✅ Daily Summary – Counts breakfast, lunch, and dinner orders.

✅ Calendar Integration – Creates a daily event with order summary in Google Calendar.

✅ Automated Notifications – Emails summary to the mess provider.

⚙️ Setup

Open Google Apps Script
.

Create a new project and paste the script from Code.gs.

Replace messprovider@example.com with your provider’s email.

Link the script to your Google Sheet (where form responses are stored).

Deploy as a trigger:

On form submit → run sendConfirmation

Time-driven (daily) → run sendDailySummaryWithCalendar

📂 File Structure
├── Code.gs   # Main script with confirmation + daily summary logic
├── README.md # Documentation

🚀 Usage

Users submit orders via Google Forms.

Script sends confirmation email instantly.

At a set time daily, it emails a summary and adds it to Google Calendar.
