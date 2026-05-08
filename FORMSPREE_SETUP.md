# ⚡ Formspree Setup (5 Minutes)

Formspree is much simpler than Formtorch! Here's how to set it up:

---

## Step 1: Create Formspree Account (2 min)

1. Go to **https://formspree.io** (correct URL!)
2. Click **"Get Started"**
3. Sign up with your email
4. Verify your email (check inbox)

---

## Step 2: Create Booking Form (2 min)

1. In Formspree dashboard, click **"New Form"**
2. Name it: **"Frera Safaris Booking"**
3. **Copy your Form ID** (looks like: `xpznwdlq` - short code)
4. **That's it!** No need to add fields - Formspree auto-detects them

---

## Step 3: Create Newsletter Form (1 min)

1. Click **"New Form"** again
2. Name it: **"Frera Newsletter"**
3. **Copy your Form ID** (another short code)

---

## Step 4: Update Website Files (2 min)

### Update booking.html
Find this line (around line 66):
```html
<form id="bookingForm" method="POST" action="https://formspree.io/f/YOUR_FORMSPREE_ID"
```

Replace `YOUR_FORMSPREE_ID` with your actual ID.

Example:
```html
<form id="bookingForm" method="POST" action="https://formspree.io/f/xpznwdlq"
```

### Update index.html
Find this line (around line 264):
```html
<form class="newsletter-form" method="POST" action="https://formspree.io/f/YOUR_NEWSLETTER_FORMSPREE_ID"
```

Replace `YOUR_NEWSLETTER_FORMSPREE_ID` with your actual ID.

---

## Step 5: Test (1 min)

1. Open your website locally
2. Fill out booking form
3. Submit
4. Check your email - Formspree sends you the submission!

---

## ✅ Done! That's all!

**No complex setup, no field configuration, no API keys!**

Formspree automatically:
- ✅ Detects all form fields
- ✅ Sends you email notifications
- ✅ Stores submissions in dashboard
- ✅ Handles spam protection

---

## 📧 Email Notifications

Formspree sends submissions to your email automatically. You can also:
- View submissions in Formspree dashboard
- Export data as CSV
- Set up multiple email recipients

---

## 💰 Pricing

- **Free**: 50 submissions/month
- **$10/month**: 1,000 submissions
- **$25/month**: 10,000 submissions

Perfect for small tourism businesses!

---

## 🔗 Links

- Formspree: https://formspree.io
- Dashboard: https://app.formspree.io
- Docs: https://help.formspree.io

---

**Ready to deploy to Hostinger!** 🚀
