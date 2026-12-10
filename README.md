# local-seo-checklist
For established US local-service businesses that are stuck on pages two or three, paying heavily for every lead, or losing visitors on an underperforming website.
Local SEO Checklist for Developers
A contact form can pass a visual review and still lose every quote request. A service page can load in your browser while a leftover noindex directive tells Google to leave it out of search. Run this checklist before launching or redesigning a local service website.

Pick one service, one city the business serves, and one URL customers should land on. Use the production URL when testing a live site.
1. Check the production URL
- [ ] Open the preferred HTTPS URL and confirm it returns HTTP 200.
- [ ] Check the old URL, if one exists, and confirm its redirect lands on the intended replacement page.
- [ ] Inspect the page’s canonical URL and check for noindex in the HTML and the X-Robots-Tag response header.
- [ ] Use the Search Console URL Inspection tool to review Google’s indexed version and test the live page.
For a redesign, use this local SEO checklist for developers alongside your redirect map. Test an old service URL, a city URL, and a page customers bookmark.
Check headers with curl
Replace the example URL with your service page. This command follows redirects, prints the response headers, and discards the page body.
curl -sS -L -D - -o /dev/null 'https://example.com/services/dryer-repair/'
Read the final response as well as the redirect responses. Check the HTML separately for canonical tags and robots meta tags. A local SEO checklist for developers should cover both the server response and what the page tells search engines.
2. Review the page as a customer
- [ ] Use a descriptive page title and one clear H1 that identifies the service.
- [ ] Explain what the business does, which areas it covers, and what happens after an inquiry.
- [ ] Link from relevant guides or nearby service pages using descriptive anchor text.
- [ ] If you publish structured data, match it to visible business details and validate it with the Rich Results Test.
For a practical example, OpaUno’s work on local service websites shows how service pages, pricing information, and a visible call button can help a customer decide whether to get in touch.
3. Test the booking path end to end
A local SEO checklist for developers should include a real phone or quote form test. Ask a teammate to open the page on a phone and find the fastest way to request help.
Record what happened
- [ ] Tap the call button and confirm it opens the dialer with the right number.
- [ ] Send a labeled test inquiry and verify it reaches the inbox or CRM.
- [ ] Check that the confirmation tells the customer what happens next.
- [ ] Record the tested URL, device, result, and person responsible for the fix.
Frequently asked questions
Does a 200 status code mean Google indexed the page?
No. It shows the server returned a successful response. Check the indexed version in Search Console to see what Google reports for that URL. A live test can help diagnose a recent change.
Which pages should I audit first?
Start with a service page that already receives search traffic or handles a job the business wants more of. Then apply this local SEO checklist for developers to other pages using the same template.
Should I create a separate page for each nearby city?
Create one when you can give customers useful information specific to that area, such as ZIP codes served or booking restrictions. A single coverage page can work for neighboring towns that share the same details.
Fix the first thing that blocks a booking
Run this local SEO checklist for developers on one page. Fix the first issue that keeps customers from finding the service, confirming coverage, or requesting help. Retest that issue before rolling the fix out across the site.
