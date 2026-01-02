# How to Edit Site Banners

This guide provides step-by-step instructions for content administrators to add, edit, and remove site-wide alert banners using the Config Pages system.

## What are Site Banners?

Site banners are alert messages that appear at the very top of every page on the website (in the header_top region). They're useful for:

- Important announcements
- Service disruptions
- Emergency alerts
- Temporary notices

Banners use the [USWDS Alert component](https://designsystem.digital.gov/components/alert/) and support different styles (info, warning, error, success).

## Quick Start

1. Go to `/admin/content/site-banner`
2. Add or edit an alert paragraph
3. Save the page
4. The banner appears site-wide immediately

## Step-by-Step Instructions

### Adding a New Site Banner

1. **Navigate to the Site Banner configuration page:**
   - Log in to the CMS
   - Go to `/admin/content/site-banner` (or navigate via Content → Site Banner in the admin menu)

2. **Add an Alert paragraph:**
   - Click the **"Add Alert"** button under the Alert section
   - Fill in the following fields:
     - **Display Options**:
       - Check "Slim" for a more compact banner
       - Check "No Icon" to remove the alert icon
     - **Alert Type**: Choose the appropriate style:
       - **Info** (blue) - General information
       - **Warning** (yellow) - Important warnings
       - **Error** (red) - Critical alerts or errors
       - **Success** (green) - Positive confirmations
     - **Title**: The headline for your alert (e.g., "Service Disruption")
     - **Body**: The message content (supports basic HTML formatting)

3. **Save your changes:**
   - Click the **"Save"** button at the bottom of the page
   - The banner will appear immediately on all pages

### Adding Multiple Banners

You can display multiple alert banners simultaneously. Each one will appear as a separate banner stacked vertically.

1. After adding your first alert (see above), click **"Add Alert"** again
2. Fill in the fields for the second banner
3. Continue adding as many banners as needed
4. Save the page

The banners will display in the order they appear on this configuration page. You can drag and drop to reorder them.

### Editing an Existing Banner

1. Go to `/admin/content/site-banner`
2. Find the alert you want to edit
3. Make your changes to any field
4. Click **"Save"**
5. Changes appear immediately site-wide

### Removing a Banner

1. Go to `/admin/content/site-banner`
2. Find the alert you want to remove
3. Click the **"Remove"** button next to that alert paragraph
4. Click **"Save"**
5. The banner disappears from all pages immediately

**Note:** To temporarily hide all banners without deleting them, you can remove all alert paragraphs and then re-add them later from the paragraph reference field.

## English and Spanish Banners

The system automatically manages separate banners for English and Spanish pages:

- **English banners** appear only on English pages (www.usa.gov)
- **Spanish banners** appear only on Spanish pages (www.usa.gov/es)

### Creating Banners in Both Languages

1. **For English banners:**
   - Go to `/admin/content/site-banner`
   - Make sure you're editing the English version (check the language indicator)
   - Create your English banner(s) as described above

2. **For Spanish banners:**
   - Switch to the Spanish language context in the admin interface
   - The system maintains a separate site banner configuration for Spanish
   - Create your Spanish banner(s) independently
   - They can have different text, different alert types, or even a different number of banners

**Important:** English and Spanish banners are completely independent. Changes to one do not affect the other.