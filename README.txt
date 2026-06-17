SmileOX — deploy to Vercel
==========================

This folder is ready to go live as-is. The booking form is already
connected to your Web3Forms account.

  index.html               ->  your homepage (the PXM page)
  book-a-walkthrough.html  ->  the Practice Growth Scorecard + booking form
                               (Web3Forms key e5281d1e-... is already in it)
  vercel.json              ->  makes your URLs clean (optional, leave it in)

The two pages are already linked: the "Book a walkthrough" button on the
homepage opens the form, and "Back to PXM" returns to the homepage.


------------------------------------------------------------
STEP 1 — Confirm where enquiries land  (1 minute)
------------------------------------------------------------
In Web3Forms, open your "SmileOX" form -> Settings tab, and check the
recipient email is the address you want enquiries sent to, and that the
address is verified on this account. That's the inbox every submission
goes to.

To reach SEVERAL people on the free plan, point that recipient at one
address that forwards to everyone (e.g. a group address, or set
info@agmk.com.au to forward to the team). One form, everyone gets a copy.
(Sending to multiple separate recipients via CC is a Web3Forms Pro feature.)


------------------------------------------------------------
STEP 2 — Put it on Vercel
------------------------------------------------------------
Pick whichever is easier.

OPTION A — No command line (via GitHub):
1. Create a free account at  https://github.com
2. New repository  ->  "uploading an existing file"  ->  drag in ALL the
   files from this folder  ->  Commit.
3. Create a free account at  https://vercel.com  ->  "Add New... -> Project".
4. Import your GitHub repo and click Deploy. Vercel auto-detects a static
   site — no build settings to change.

OPTION B — Command line (fastest, ideal for your developer):
1. Install Node.js, then run:   npm i -g vercel
2. In this folder run:           vercel
   Accept the defaults at each prompt.
3. To publish the live version:  vercel --prod

Either way your site goes live at a  yourname.vercel.app  address.


------------------------------------------------------------
STEP 3 — Test the form
------------------------------------------------------------
Open your live site, complete the scorecard, fill the form and submit.
Check the recipient inbox. The first email may land in the Promotions or
Spam tab (it arrives from notify+...@web3forms.com), so mark it "not spam"
/ drag it to your inbox once and future ones will arrive normally.

IMPORTANT — about the form on a free vercel.app address:
The form works on a custom domain and on localhost. On the free
*.vercel.app URL it usually works too, but Web3Forms sometimes blocks free
platform subdomains to prevent spam. If the form errors ONLY on the
vercel.app URL, add your own domain in Vercel
(Project -> Settings -> Domains) — recommended for a real product anyway —
and it will work. You can also contact Web3Forms to allow your subdomain.


------------------------------------------------------------
Want a different homepage?
------------------------------------------------------------
index.html is just the PXM page renamed. If you'd rather the homepage be
something else, rename your preferred file to index.html and update the
links between pages to match.
