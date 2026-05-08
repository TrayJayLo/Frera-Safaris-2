# ⚡ Quick Start - Hostinger + Formtorch (30 minutes)

## Step 1: Formtorch Setup (10 minutes)

### Create Account
1. Go to https://formtorch.io
2. Sign up → Verify email → Log in

### Create Booking Form
1. Dashboard → **New Form**
2. Name: "Frera Safaris Booking"
3. Add these fields (copy exact names):
   - firstName
   - lastName
   - email
   - phone
   - country
   - nationality
   - packageType
   - tourOption
   - startDate
   - duration
   - participants
   - accommodationType
   - dietaryRequirements
   - specialActivities
   - additionalNotes

4. **Copy your Form ID** (looks like: `abc-123-def-456`)

### Create Newsletter Form
1. Dashboard → **New Form**
2. Name: "Frera Newsletter"
3. Add field: `email`
4. **Copy your Form ID**

---

## Step 2: Update Website (2 minutes)

### Update booking.html
Find this line (around line 66):
```html
<form id="bookingForm" method="POST" action="https://formtorch.io/api/v1/form/YOUR_BOOKING_FORM_ID"
```

Replace `YOUR_BOOKING_FORM_ID` with your actual ID from Step 1.

Example:
```html
<form id="bookingForm" method="POST" action="https://formtorch.io/api/v1/form/abc-123-def-456"
```

### Update index.html
Find this line (around line 264):
```html
<form class="newsletter-form" method="POST" action="https://formtorch.io/api/v1/form/YOUR_NEWSLETTER_FORM_ID"
```

Replace `YOUR_NEWSLETTER_FORM_ID` with your actual ID.

Example:
```html
<form class="newsletter-form" method="POST" action="https://formtorch.io/api/v1/form/xyz-789-qwe-321"
```

---

## Step 3: Upload to Hostinger (15 minutes)

### Option A: File Manager (Easiest)
1. Log in to Hostinger hPanel
2. Go to **Files** → **File Manager**
3. Create new folder: `frera-safaris`
4. Upload these files/folders:
   - All `.html` files
   - `css/` folder
   - `js/` folder
   - `images/` folder
   - `assets/` folder

### Option B: FTP
1. In Hostinger: **Files** → **FTP Accounts**
2. Get FTP credentials
3. Use FileZilla or similar
4. Upload to `public_html/frera-safaris`

---

## Step 4: Test (3 minutes)

1. Visit your site: `yourname.hostinger.com/frera-safaris`
2. Test booking form:
   - Fill it out
   - Submit
   - Check Formtorch dashboard for submission
   - Check your email for notification

3. Test newsletter:
   - Enter email
   - Subscribe
   - Check Formtorch dashboard
   - Check your email

4. Test pages:
   - Navigate between pages
   - Check images load
   - Try language switcher
   - Test mobile view

---

## ✅ You're Live!

Your website is now live on the internet! 🎉

### Next Steps (Optional)
- [ ] Set up custom domain (point to Hostinger)
- [ ] Configure email notifications in Formtorch
- [ ] Set up Google Analytics (optional)
- [ ] Test SEO (add meta tags, sitemap)

---

## 🆘 Troubleshooting

**Form not working?**
- Check Form ID matches exactly
- Make sure field names are correct
- Check browser console (F12 → Console tab)

**Not receiving emails?**
- Check email address in Formtorch settings
- Check spam folder
- Verify form submitted in Formtorch dashboard

**Site not loading?**
- Check all files uploaded
- Verify folder structure (css/, js/, images/)
- Check Hostinger status (Settings → Status)

---

## 📖 Full Documentation

For detailed instructions, see: [HOSTINGER_FORMTORCH_SETUP.md](HOSTINGER_FORMTORCH_SETUP.md)

---

**Questions?** Check:
- Formtorch Docs: https://formtorch.io/docs
- Hostinger Support: https://support.hostinger.com
