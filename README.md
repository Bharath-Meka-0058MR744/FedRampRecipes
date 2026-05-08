# FedRamp Recipes

This repository contains 9 automation recipes for integrating various business applications and services. Each recipe is designed to streamline workflows and improve productivity through automated processes.

## 📋 Recipe List

### 1. Create Card in Trello for New Message Posted in Slack Containing a Particular Word
Automatically creates a Trello card when a specific keyword is mentioned in Slack messages, helping teams track important discussions and action items.

**Use Case:** Monitor Slack channels for specific keywords (e.g., "bug", "feature request") and automatically create Trello cards for follow-up.

---

### 2. Create Cards in Trello for New Pipedrive Deals
Automatically generates Trello cards whenever new deals are created in Pipedrive, ensuring your project management board stays synchronized with your sales pipeline.

**Use Case:** Keep your team informed about new sales opportunities and manage deal-related tasks in Trello.

---

### 3. Create Folder in Box for New Deals in Pipedrive
Automatically creates a dedicated folder in Box for each new deal in Pipedrive, organizing deal-related documents in a structured manner.

**Use Case:** Maintain organized document storage for each sales deal, making it easy to find and share relevant files.

---

### 4. Create Folder in Dropbox for New Deals in Pipedrive
Similar to the Box integration, this recipe automatically creates a Dropbox folder for each new Pipedrive deal, ensuring consistent file organization.

**Use Case:** Centralize deal documentation in Dropbox with automatic folder creation for better file management.

---

### 5. Create Google Calendar Events from Google Sheets
Automatically creates Google Calendar events based on data entered in Google Sheets, perfect for scheduling and event management.

**Use Case:** Manage event schedules, meetings, or deadlines by maintaining a spreadsheet that automatically syncs to your calendar.

---

### 6. Move Files from One Folder to Another Folder Automatically in Box
Automates file organization in Box by moving files between folders based on predefined rules or triggers.

**Use Case:** Implement automated file workflows, such as moving completed documents to an archive folder or organizing files by project status.

---

### 7. Post Messages in Slack for New Leads in Salesforce
Sends automatic Slack notifications when new leads are created in Salesforce, keeping your sales team instantly informed.

**Use Case:** Enable real-time team collaboration by notifying relevant channels about new lead opportunities.

---

### 8. Post Messages in Slack for New Opportunities in Salesforce
Similar to the leads integration, this recipe posts Slack messages when new opportunities are created in Salesforce.

**Use Case:** Keep your team updated on sales pipeline changes and new business opportunities in real-time.

---

### 9. Send Messages in Slack for New Deals in Pipedrive
Automatically sends Slack notifications when new deals are created in Pipedrive, ensuring team-wide visibility of sales activities.

**Use Case:** Foster team collaboration and celebrate new deals by automatically sharing updates in Slack channels.

---

## 🚀 Getting Started

Each recipe folder contains the exported configuration file that can be imported into your automation platform. Follow these general steps:

1. Navigate to the specific recipe folder
2. Download the export ZIP file
3. Import the file into your automation platform (e.g., Workato, Zapier, Make, etc.)
4. Configure the necessary API connections and credentials
5. Test the automation workflow
6. Activate the recipe

## 📦 Repository Structure

```
FedRampRecipes/
├── Create card in Trello for new message posted in Slack containing a particular word/
├── Create cards in Trello for new Pipedrive deals/
├── Create Folder in Box for new deals in Pipedrive/
├── Create Folder in Dropbox for new deals in Pipedrive/
├── Create Google Calendar Events from Google sheets/
├── Move files from one folder to another folder automatically in Box/
├── Post messages in Slack for new leads in Salesforce/
├── Post messages in Slack for new opportunities in Salesforce/
├── Send messages in Slack for new deals in Pipedrive/
└── README.md
```

## 🔧 Prerequisites

To use these recipes, you'll need:

- Active accounts for the respective services (Slack, Trello, Pipedrive, Box, Dropbox, Google Workspace, Salesforce)
- API access or integration permissions for each service
- An automation platform that supports recipe imports
- Appropriate user permissions to create and manage integrations

## 📝 Notes

- Each recipe is self-contained in its respective folder
- Configuration files are in ZIP format for easy import
- Ensure you have the necessary permissions and API access before implementing
- Test recipes in a development environment before deploying to production

## 🤝 Contributing

Feel free to suggest improvements or report issues by creating an issue in this repository.

## 📄 License

These recipes are provided as-is for automation and integration purposes.

---

**Last Updated:** May 2026