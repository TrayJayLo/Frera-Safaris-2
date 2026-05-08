# 📋 Pre-Deployment Checklist - Hostinger + Formspree

Use this checklist before going live on Hostinger + Formspree.

---

## ✅ Formtorch Configuration

### Booking Form
- [ ] Created "Frera Safaris Booking" form in Formspree
- [ ] Copied Form ID (short code like: xpznwdlq)
- [ ] Form ID updated in `booking.html`

### Newsletter Form
- [ ] Created "Frera Newsletter" form in Formspree
- [ ] Copied Form ID
- [ ] Form ID updated in `index.html`

---

## ✅ Website Files

### HTML Pages
- [ ] `index.html` - Updated with Newsletter Form ID
- [ ] `tours.html` - No changes needed
- [ ] `about.html` - No changes needed
- [ ] `wellness.html` - No changes needed
- [ ] `booking.html` - Updated with Booking Form ID
- [ ] `privacy.html` - No changes needed
- [ ] `terms.html` - No changes needed

### Folders & Assets
- [ ] `css/` folder - Contains style.css and responsive.css
- [ ] `js/` folder - Contains script.js and translations.js
- [ ] `images/` folder - All tour images present
- [ ] `assets/` folder - All assets included
- [ ] No `backend/` folder included
- [ ] No documentation files (*.md) to be uploaded

---

## ✅ Hostinger Setup

### Account & Hosting
- [ ] Hostinger account created
- [ ] Hosting plan activated (any plan works)
- [ ] Can access hPanel (Hostinger control panel)
- [ ] Can access File Manager or FTP

### Domain Setup (Optional but Recommended)
- [ ] Domain purchased or transferred to Hostinger
- [ ] Domain pointing to Hostinger nameservers
- [ ] DNS propagation complete (can take 24-48 hours)
- [ ] HTTPS/SSL certificate enabled (usually automatic)

### File Upload
- [ ] Created folder in Hostinger: `frera-safaris` (or root if preferred)
- [ ] All website files uploaded
- [ ] Folder structure preserved:
  - [ ] HTML files in root
  - [ ] css/ subfolder
  - [ ] js/ subfolder
  - [ ] images/ subfolder
  - [ ] assets/ subfolder (if applicable)

---

## ✅ Testing on Live Site

### Website Loading
- [ ] Website loads at your URL
- [ ] Homepage displays correctly
- [ ] Navigation works
- [ ] All images load
- [ ] CSS styling applied (not broken)
- [ ] No console errors (F12 → Console tab)

### Page Navigation
- [ ] Home page loads
- [ ] Tours page loads
- [ ] About page loads
- [ ] Wellness page loads
- [ ] Booking page loads
- [ ] Privacy page loads
- [ ] Terms page loads
- [ ] All links work

### Forms
- [ ] Booking form visible
- [ ] Booking form accepts input
- [ ] Booking form submits successfully
- [ ] Newsletter form visible
- [ ] Newsletter form accepts input
- [ ] Newsletter form submits successfully

### Form Submissions
After submitting booking form:
- [ ] Form clears (success indication)
- [ ] Submission appears in Formtorch dashboard
- [ ] You receive email notification within 5 minutes

After subscribing to newsletter:
- [ ] Form clears
- [ ] Submission appears in Formtorch dashboard
- [ ] You receive email notification

### Features
- [ ] Language switcher works (select different languages)
- [ ] Mobile view responsive (test on phone or DevTools)
- [ ] Hamburger menu works on mobile
- [ ] All sections visible and readable

### Performance
- [ ] Pages load in reasonable time (< 5 seconds)
- [ ] Images load properly
- [ ] Scrolling is smooth
- [ ] Forms respond quickly

---

## ✅ Final Verification

### Security
- [ ] HTTPS enabled (look for lock icon in browser)
- [ ] No hardcoded credentials in code
- [ ] Formtorch Form IDs are not in version control

### Data Flow
- [ ] Forms submit to correct Formtorch endpoint
- [ ] Email notifications configured
- [ ] You can view submissions in Formtorch dashboard

### Documentation
- [ ] Saved Formtorch Form IDs (in safe place)
- [ ] Documented your Hostinger login credentials
- [ ] Know how to access Formtorch dashboard
- [ ] Know how to access Hostinger File Manager

---

## ✅ Post-Launch (Optional but Recommended)

### Monitoring
- [ ] Set up email forwarding for notifications
- [ ] Test new booking form submission
- [ ] Verify email notifications are working

### Backups
- [ ] Downloaded all website files locally
- [ ] Saved Formtorch data export (if available)
- [ ] Have contact info for Hostinger/Formtorch support

### SEO (Optional)
- [ ] Set up Google Analytics (optional)
- [ ] Submit sitemap to Google Search Console (optional)
- [ ] Add robots.txt (optional)

### Ongoing
- [ ] Check Formtorch dashboard weekly for submissions
- [ ] Respond to booking inquiries promptly
- [ ] Monitor for any website errors

---

## 🎉 Deployment Complete!

When all checkboxes are done, your website is live and operational!

**Next Steps:**
1. Announce your website on social media
2. Share booking link with potential customers
3. Monitor submissions and respond promptly
4. Consider SEO optimization (optional)

---

**Need Help?**
- Hostinger Support: https://support.hostinger.com
- Formspree Documentation: https://help.formspree.io
- Full Setup Guide: [FORMSPREE_SETUP.md](FORMSPREE_SETUP.md)
  - [ ] Team member photos (6 photos)
  - [ ] Stakeholder logos (5 logos)
  - [ ] Sustainability section image
  - [ ] Wellness program images
- [ ] Add hero video to /assets folder (optional)
- [ ] Update company name if different
- [ ] Test all links are working

### 5. Security Setup
- [ ] Change admin credentials
- [ ] Enable HTTPS on production server
- [ ] Configure CORS properly
  - Update CORS origin in backend
  - Test cross-origin requests
- [ ] Set up environment variables
- [ ] Use secure database connection
- [ ] Enable MongoDB authentication
- [ ] Implement rate limiting
- [ ] Add security headers (already in place via helmet)
- [ ] Test authentication flow

### 6. Database Preparation
- [ ] MongoDB server installed and running
- [ ] Database "frera-safaris" created
- [ ] Collections auto-created on first run
- [ ] Backup strategy implemented
- [ ] Test CRUD operations work
- [ ] Verify email notifications sent to database

### 7. Testing
- [ ] Test homepage rendering
- [ ] Test tours page functionality
- [ ] Test about page layout
- [ ] Test wellness page display
- [ ] Test booking form validation
- [ ] Test booking submission to database
- [ ] Test email confirmation sent
- [ ] Test admin login
- [ ] Test admin dashboard loads
- [ ] Test booking view in admin
- [ ] Test booking status update
- [ ] Test newsletter subscription
- [ ] Test subscriber view in admin
- [ ] Test analytics calculations
- [ ] Test responsive design (mobile/tablet/desktop)
- [ ] Test language switching (all 12 languages)
- [ ] Test browser compatibility
  - [ ] Chrome/Edge
  - [ ] Firefox
  - [ ] Safari
  - [ ] Mobile browsers

### 8. Performance Optimization
- [ ] Minify CSS files
- [ ] Minify JavaScript files
- [ ] Compress images
- [ ] Enable caching headers
- [ ] Test page load times
- [ ] Test on slow 3G connection
- [ ] Enable gzip compression
- [ ] Optimize database queries

### 9. Backup & Recovery
- [ ] Set up database backups
- [ ] Test backup restoration
- [ ] Document recovery procedures
- [ ] Create backup schedule

### 10. Documentation
- [x] README.md completed
- [x] ADMIN_GUIDE.md completed
- [x] UPDATES.md completed
- [x] ARCHITECTURE.md completed
- [x] COMPLETION_SUMMARY.md completed
- [ ] Print and store documentation
- [ ] Share credentials securely with team
- [ ] Create deployment guide for team

## Deployment Steps

### Step 1: Frontend Deployment

**Option A: Static Hosting (Netlify, Vercel, GitHub Pages)**
```
1. Create account on hosting platform
2. Connect GitHub repository (or upload files)
3. Set build command: none (static site)
4. Set publish directory: ./ (root)
5. Deploy
```

**Option B: Traditional Web Server**
```
1. Copy all files to web server
   - *.html files to root
   - /css folder with contents
   - /js folder with contents
   - /images folder with contents
   - /assets folder with contents
2. Ensure web server configured for:
   - HTML, CSS, JS file types
   - Gzip compression
   - Caching headers
```

### Step 2: Backend Deployment

**Option A: Heroku (Easiest)**
```
1. Create Heroku account
2. Install Heroku CLI
3. Login: heroku login
4. Create app: heroku create app-name
5. Set config vars:
   heroku config:set MONGODB_URI=your_uri
   heroku config:set EMAIL_USER=your_email
   heroku config:set EMAIL_PASSWORD=your_password
   heroku config:set ADMIN_EMAIL=admin@example.com
6. Deploy: git push heroku main
7. Scale dyno: heroku ps:scale web=1
```

**Option B: DigitalOcean/AWS/Azure**
```
1. Create server/droplet
2. Install Node.js and npm
3. Install MongoDB
4. Clone/upload repository
5. Install dependencies: npm install
6. Create .env file with configuration
7. Start server: npm start
8. Set up reverse proxy (nginx)
9. Enable SSL/HTTPS
10. Configure firewall rules
```

**Option C: VPS or Dedicated Server**
```
1. SSH into server
2. Install Node.js: sudo apt install nodejs npm
3. Install MongoDB: follow MongoDB installation guide
4. Upload project files
5. Install dependencies: npm install
6. Set up systemd service for auto-restart
7. Configure reverse proxy (nginx)
8. Enable SSL certificates (Let's Encrypt)
9. Set environment variables
10. Test all endpoints
```

### Step 3: Domain Configuration
```
1. Update DNS records to point to your server
2. Configure SSL/TLS certificate
3. Test HTTPS connection
4. Update API URLs in frontend if different domain
```

### Step 4: Environment Variables (.env)
```
Create backend/.env with:

MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/frera-safaris
PORT=5000
NODE_ENV=production
EMAIL_USER=your-gmail@gmail.com
EMAIL_PASSWORD=your-app-password
ADMIN_EMAIL=admin@frerasafaris.com
FRONTEND_URL=https://yourwebsite.com
```

## Post-Deployment Testing

### Functional Testing
- [ ] Homepage loads correctly
- [ ] All pages accessible
- [ ] Booking form submits successfully
- [ ] Email confirmations received
- [ ] Admin dashboard loads with data
- [ ] All filters and searches work
- [ ] Newsletter signup works
- [ ] Admin can update bookings
- [ ] Admin can delete bookings

### Performance Testing
- [ ] Page load time < 3 seconds
- [ ] Mobile performance score > 80
- [ ] Desktop performance score > 90
- [ ] No console errors
- [ ] No network errors

### Security Testing
- [ ] HTTPS working correctly
- [ ] Login redirects to dashboard
- [ ] Logout clears session
- [ ] Invalid credentials rejected
- [ ] SQL injection attempts blocked
- [ ] CORS properly configured
- [ ] No sensitive data in console

### Browser Testing
- [ ] Chrome: ✅
- [ ] Firefox: ✅
- [ ] Safari: ✅
- [ ] Edge: ✅
- [ ] Mobile Chrome: ✅
- [ ] Mobile Safari: ✅

## Monitoring & Maintenance

### Daily Tasks
- [ ] Check error logs
- [ ] Monitor server performance
- [ ] Verify backups completed
- [ ] Check disk space

### Weekly Tasks
- [ ] Review booking analytics
- [ ] Check newsletter subscriber growth
- [ ] Test critical functionality
- [ ] Review error logs

### Monthly Tasks
- [ ] Full backup verification
- [ ] Security audit
- [ ] Performance analysis
- [ ] Update dependencies (npm)
- [ ] Review and update content

### Quarterly Tasks
- [ ] Security penetration testing
- [ ] Database optimization
- [ ] Server capacity planning
- [ ] Feature planning and updates

## Rollback Plan

If deployment fails:
1. Revert to previous version
2. Check error logs
3. Fix issues locally
4. Test thoroughly
5. Re-deploy

## Support & Contact

**Technical Issues**:
- Email: admin@frerasafaris.com
- Check server logs: `/var/log/` (Linux) or Event Viewer (Windows)
- Check application logs: `backend/logs/`
- Test API endpoints with Postman

**Common Issues**:

**Issue**: "Cannot connect to MongoDB"
**Solution**: 
- Verify MongoDB is running
- Check MONGODB_URI in .env
- Verify database exists
- Check firewall/security groups

**Issue**: "Email not sending"
**Solution**:
- Verify EMAIL_USER and EMAIL_PASSWORD
- Check Gmail app password (not regular password)
- Enable "Less secure app access" (if using Gmail)
- Check email logs in backend

**Issue**: "Admin page shows no data"
**Solution**:
- Verify backend is running
- Check API endpoints responding
- Verify CORS configuration
- Check browser console for errors

**Issue**: "Product Sans font not loading"
**Solution**:
- Verify Google Fonts import in CSS
- Check network tab in browser DevTools
- Ensure fallback fonts working
- Check Content Security Policy headers

## Final Checklist Before Go-Live

- [ ] All functionality tested
- [ ] All content updated
- [ ] All images added
- [ ] All credentials changed
- [ ] SSL certificate installed
- [ ] Backups configured
- [ ] Monitoring set up
- [ ] Support process documented
- [ ] Team trained on admin interface
- [ ] Go-live notification prepared

---

**Deployment Readiness**: ✅ READY  
**Last Updated**: February 24, 2026  
**By**: GitHub Copilot Assistant

**Approval Sign-off**:
- Technical Lead: _________________ Date: _______
- Product Owner: _________________ Date: _______
- DevOps Lead: _________________ Date: _______
