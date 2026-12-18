AMSal SEO deployment package

Deploy all three files at the PUBLIC ROOT of your Netlify site:
- index.html
- sitemap.xml
- robots.txt

Do not put them in a nested folder unless that folder is configured as Netlify's publish directory.
After deploy, test:
https://caturamsal.netlify.app/
https://caturamsal.netlify.app/sitemap.xml
https://caturamsal.netlify.app/robots.txt

Then in Google Search Console:
1. Inspect https://caturamsal.netlify.app/
2. Run Test Live URL
3. If available to Google, click Request Indexing
4. Submit sitemap.xml in the Sitemaps report

The site name and page brand are set to Amsal. Google chooses displayed site names and rankings algorithmically; markup is a preference, not a guarantee.
