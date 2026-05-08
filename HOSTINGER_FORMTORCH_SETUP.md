# 🚀 Hostinger + Formtorch Setup Guide

Complete guide to deploy Frera Safaris on Hostinger with Formtorch form management.

---

## 📋 Prerequisites

- Hostinger account (shared hosting plan or better)
- Formtorch account (free tier available)
- All website files ready (HTML, CSS, JS, images)
- FTP/File Manager access to Hostinger

---

## Part 1: Formtorch Setup (15 minutes)

### Step 1: Create Formtorch Account
1. Go to [formtorch.io](https://formtorch.io)
2. Sign up for a free account
3. Verify your email
4. Log in to dashboard

### Step 2: Create Booking Form
1. Click **"Create New Form"**
2. Name it: **"Frera Safaris Booking Form"**
3. Add fields (matching your booking.html form):
   - `firstName` - Text input (required)
   - `lastName` - Text input (required)
   - `email` - Email input (required)
   - `phone` - Text input (required)
   - `country` - Text input
   - `nationality` - Text input
   - `packageType` - Select dropdown
   - `tourOption` - Text input
   - `startDate` - Date input
   - `duration` - Number input
   - `participants` - Number input
   - `accommodationType` - Select dropdown
   - `dietaryRequirements` - Text area
   - `specialActivities` - Text area
   - `additionalNotes` - Text area

4. **Important**: Configure these settings:
   - **Success message**: "Thank you! We'll contact you soon."
   - **Success page**: Leave blank (stays on form page)
   - **Email notifications**: 
     - ✅ Send notification email
     - To: your@email.com
     - Subject: "New Booking Submission"
   - **Redirect on success**: Leave blank

5. Copy your **Form ID** (format: `xxx-xxx-xxx-xxx`)
   - You'll find it in Settings or after form creation

### Step 3: Create Newsletter Form
1. Click **"Create New Form"** again
2. Name it: **"Frera Safaris Newsletter"**
3. Add fields:
   - `email` - Email input (required)

4. Configure settings:
   - **Success message**: "Thank you for subscribing!"
   - **Email notifications**:
     - ✅ Send notification email
     - To: your@email.com
     - Subject: "New Newsletter Subscriber"

5. Copy your **Form ID**

### Step 4: Configure Email Notifications
1. In Formtorch dashboard, go to **Settings**
2. Add your email address to receive submissions
3. Test by sending a form submission

---

## Part 2: Update Website Files (5 minutes)

### Step 1: Update Booking Form
Open `booking.html` and find this line:
```html
<form id="bookingForm" method="POST" action="https://formtorch.io/api/v1/form/YOUR_BOOKING_FORM_ID" name="booking">
```

Replace `YOUR_BOOKING_FORM_ID` with your actual Formtorch booking form ID. Example:
```html
<form id="bookingForm" method="POST" action="https://formtorch.io/api/v1/form/abc-123-def-456" name="booking">
```

### Step 2: Update Newsletter Form
Open `index.html` and find this line:
```html
<form class="newsletter-form" method="POST" action="https://formtorch.io/api/v1/form/YOUR_NEWSLETTER_FORM_ID" name="newsletter">
```

Replace `YOUR_NEWSLETTER_FORM_ID` with your actual Formtorch newsletter form ID. Example:
```html
<form class="newsletter-form" method="POST" action="https://formtorch.io/api/v1/form/xyz-789-qwe-321" name="newsletter">
```

### Step 3: Verify Forms Locally (Optional)
1. Open `booking.html` in browser
2. Fill out and submit the booking form
3. Check Formtorch dashboard - submission should appear
4. Check your email - you should receive notification

---

## Part 3: Deploy to Hostinger (20 minutes)

### Step 1: Prepare Your Files
1. Create a folder called `frera-safaris`
2. Copy ALL files into it:
   - `index.html`
   - `tours.html`
   - `about.html`
   - `wellness.html`
   - `booking.html`
   - `privacy.html`
   - `terms.html`
   - `css/` folder (with style.css and responsive.css)
   - `js/` folder (with script.js and translations.js)
   - `images/` folder (all tour images)
   - `assets/` folder (if applicable)

3. **DO NOT include:**
   - Documentation files (*.md)
   - Backend folder
   - Any temporary files

### Step 2: Upload to Hostinger
**Via File Manager (Easiest):**
1. Log in to Hostinger hPanel
2. Go to **Files** > **File Manager**
3. Navigate to `public_html` folder
4. Create a new folder: `frera-safaris`
5. Upload your website files
   - Drag and drop or use upload button
   - Upload folder structure as-is

**Via FTP (Alternative):**
1. In Hostinger, go to **Files** > **FTP Accounts**
2. Use FTP credentials in FileZilla or similar
3. Connect to Hostinger FTP
4. Navigate to `public_html`
5. Upload your website folder

### Step 3: Set Up Domain (Optional)
1. If you have a domain:
   - In Hostinger, go to **Domains**
   - Point domain to `public_html/frera-safaris` (or root if preferred)
   - Wait for DNS propagation (24-48 hours)

2. Or access via Hostinger's subdomain:
   - `yourname.hostinger.com/frera-safaris`

### Step 4: Test Live Website
1. Visit your live URL
2. Test all pages load correctly
3. Fill out booking form:
   - Check Formtorch receives submission
   - Check you get email notification
4. Subscribe to newsletter:
   - Check Formtorch receives email
   - Check you get notification email
5. Test language switching
6. Test responsive design on mobile

---

## Part 4: Ongoing Management

### View Submissions
1. Log in to Formtorch dashboard
2. Click on your form
3. View all submissions in real-time
4. Export data as CSV if needed

### Update Form Fields
1. In Formtorch: Edit form fields
2. Changes apply immediately
3. Update HTML only if field names change

### Change Email Notifications
1. Formtorch dashboard > Settings
2. Update email address
3. Test with new email

### Troubleshooting Forms

**Form not submitting?**
- Check Form ID is correct (compare in code vs Formtorch)
- Verify required fields are filled
- Check browser console for errors
- Ensure email validation is correct

**Not receiving emails?**
- Check email is correct in Formtorch settings
- Check spam/junk folder
- Verify email is enabled in form settings
- Test with Formtorch test submission

**Data not showing in Formtorch?**
- Check form action URL is correct
- Verify Form ID in HTML matches Formtorch
- Check Formtorch account is active

---

## 📊 Architecture Overview

```
┌─────────────────────────────────────────┐
│         Hostinger Shared Hosting        │
│   (Serves static HTML/CSS/JS files)     │
└────────────────────┬────────────────────┘
                     │
                     ├─→ index.html
                     ├─→ tours.html
                     ├─→ booking.html
                     ├─→ css/
                     ├─→ js/
                     └─→ images/

         Browser Form Submission
                     │
                     ↓
         ┌───────────────────────┐
         │   Formtorch Service   │
         │  (Form Processing)    │
         └───────────┬───────────┘
                     │
         ┌───────────┴───────────┐
         ↓                       ↓
    Your Email          Formtorch Dashboard
    (Notifications)     (View Submissions)
```

---

## 💡 Tips & Best Practices

✅ **Do:**
- Keep Formtorch Form IDs in a safe place
- Test forms after any updates
- Monitor Formtorch dashboard for submissions
- Set up multiple email notifications for team
- Export submissions regularly as backup

❌ **Don't:**
- Share Form IDs publicly
- Delete Formtorch forms without backing up data
- Change HTML form field names without updating Formtorch
- Ignore spam submissions (report as spam in Formtorch)

---

## 🔗 Useful Links

- **Hostinger Help**: https://support.hostinger.com
- **Formtorch Docs**: https://formtorch.io/docs
- **Formtorch API**: https://formtorch.io/api

---

## 📞 Support Contacts

**Hostinger Issues**: Use Hostinger support chat in hPanel  
**Formtorch Issues**: Contact Formtorch support at support@formtorch.io  
**Website Issues**: Check browser console for errors

---

## ✅ Deployment Checklist

Before considering your site live:

- [ ] All files uploaded to Hostinger
- [ ] Booking form Form ID updated in booking.html
- [ ] Newsletter form Form ID updated in index.html
- [ ] Domain configured (or using Hostinger subdomain)
- [ ] Tested booking form submission
- [ ] Tested newsletter signup
- [ ] Received test email from Formtorch
- [ ] All pages loading correctly
- [ ] Mobile responsiveness verified
- [ ] Language switcher working
- [ ] Images loading properly
- [ ] Site indexed by Google (optional)

**Congratulations! Your site is live!** 🎉
