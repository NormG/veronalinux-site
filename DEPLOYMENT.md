# VeronaLinux Static Site - Canner Deployment Guide

## What You Have

A complete static website for VeronaLinux with:
- **index.html** - Main page emphasizing digital sovereignty
- **veronalinux.png** - Main logo (741x427)
- **vlicon.jpg** - Icon (244x214)
- **VeronaLinux_businesscards.png** - Business card design (741x427)
- **veronalinux-site.zip** - Ready-to-upload archive (65KB)

## Site Features

- **Digital Sovereignty** messaging (primary focus)
- **Red, Black & White** color scheme
- **Responsive design** (mobile-friendly)
- **Fast loading** (no JavaScript dependencies)
- **SEO-friendly** HTML structure

## Deploy to Canner.ca

### Option 1: Drag & Drop (Easiest)

1. Go to https://canner.ca
2. Sign up for a free account (no credit card required)
3. Click "New Project"
4. Name your project (e.g., "veronalinux")
5. On the project page, find the "Source" section
6. Drag and drop `veronalinux-site.zip` into the upload area
7. Wait for the build to complete (should be instant for static sites)
8. Your site is live at: `https://veronalinux.canner.app`

### Option 2: CLI (For Automation)

```bash
# Install the Canner CLI
npm install -g @canner-ca/cli

# Login (get API token from Dashboard → Identity → API keys)
canner login

# Initialize the project
canner init

# Deploy
canner deploy --follow
```

### Option 3: GitHub (For Version Control)

1. Push your site to a GitHub repository
2. On Canner, create a new project
3. Choose "Connect GitHub" under Source
4. Install the Canner Deploy app on your repository
5. Every push to your production branch will auto-deploy

## Custom Domain (Optional)

To use your own domain (e.g., `veronalinux.ca`):

1. On Canner, go to your project settings
2. Find the "Custom Domain" section
3. Add your domain
4. Canner will give you DNS records to add to your domain registrar
5. Wait for DNS propagation (usually < 1 hour)
6. Canner automatically provisions SSL/TLS

## Free Plan Limits

- **Unlimited projects**
- **512 MB memory** (plenty for static sites)
- **5 GB storage** (your site is only 65KB)
- **250 GB/month bandwidth**
- **Sleeps after 3 hours idle** (wakes instantly on next request)

## Next Steps

1. **Deploy the site** using one of the methods above
2. **Test it** - visit your `*.canner.app` URL
3. **Customize** - edit `index.html` to add your real contact info, services, etc.
4. **Add more pages** - create additional HTML files and link them in the nav
5. **Set up custom domain** - point `veronalinux.ca` to your Canner project
6. **Monitor** - check Canner dashboard for traffic and performance

## File Structure

```
veronalinux-site-static/
├── index.html          # Main page
├── veronalinux.png     # Main logo
├── vlicon.jpg          # Icon
├── VeronaLinux_businesscards.png  # Business card
└── veronalinux-site.zip          # Deployment archive
```

## Editing the Site

All content is in `index.html`. Key sections:

- **Hero section** - Main headline and tagline
- **Features** - 6 feature cards (edit the text)
- **Sovereignty** - Digital sovereignty messaging
- **Contact** - Call-to-action and email
- **Footer** - Copyright and tagline

To change colors, edit the CSS in the `<style>` tag:
- Primary red: `#c41e3a`
- Dark background: `#1a1a1a`
- Light background: `#f8f8f8`

## Support

- Canner Docs: https://canner.ca/docs
- Canner Support: https://canner.ca (contact form)
- Your site: `https://your-project.canner.app`

---

**Ready to deploy?** Just upload the zip file to Canner and you're live! 🚀
