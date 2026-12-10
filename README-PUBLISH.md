# Satya Madhumita Portfolio — Source Code and How to Publish

## What is in this folder
- index.html — the full portfolio site, with all images and logos inlined. This is the source code.
- robots.txt — allows Google to crawl the site.
- sitemap.xml — tells Google the homepage exists. The URLs inside use https://satya-madhumita.vercel.app/ — if Vercel gives you a different URL, edit that one line in both files to match it.

## How to publish on Vercel (free, about 5 minutes)
1. Go to github.com, create a new public repo called satya-madhumita-portfolio.
2. Upload all 3 files from this folder into that repo, at the root, so index.html is at the top level, not inside a folder.
3. Go to vercel.com, click Add New, Project, Import the repo you just made.
4. Leave the settings as they are, click Deploy. Vercel will give you a URL like https://satya-madhumita-portfolio.vercel.app/ or https://satya-madhumita.vercel.app/
5. Open that URL and check the site loads, the gallery pictures show, and the Get in Touch form shows a success message when you test it.

## Get in Touch form — one activation step
The form sends in the background to dusimadhumita@gmail.com using FormSubmit, subject "From Portfolio". It does not open the visitor's email app.
The first time someone submits the form, FormSubmit sends an activation email to dusimadhumita@gmail.com. Click Activate in that email once. After that, every submission arrives in your inbox.

## How to get it on Google (Search Console)
1. Go to Google Search Console, add a property for your exact Vercel URL.
2. Verify it. Easiest is the HTML tag method: copy the meta tag Google gives you, add it to index.html inside <head>, commit and redeploy, then click Verify. Or use the HTML file method, like DevaDevam.
3. In Search Console, use URL Inspection, paste your homepage URL, click Request Indexing.
4. Wait 2 to 7 days, then check site:your-vercel-url on Google.

## Your photo
The site has a marked photo space "Your picture here". To add your photo, send it to Muse in chat and it will be added to index.html, then redeploy.
